# 19 - Configuration Drift Detection and Remediation

## 1. Overview

**Configuration drift** occurs when the actual state of infrastructure diverges from its intended (defined) state. This happens when:
- Manual changes are made outside of IaC tools
- Instance bootstrapping runs inconsistently
- Security configurations are modified manually
- Software is installed/removed outside automation

**Why drift matters for DevOps:**
- Security vulnerabilities from untracked changes
- Unreproducible environments
- Failed deployments due to environment inconsistencies
- Compliance violations

**AWS services for drift detection and remediation:**
1. **CloudFormation Drift Detection** — IaC state vs. actual
2. **AWS Config** — Continuous compliance evaluation and remediation
3. **SSM State Manager** — Configuration compliance enforcement
4. **SSM Inventory** — What's actually installed/running

---

## 2. Deep Dive

### CloudFormation Drift Detection

Detects differences between CloudFormation template (desired state) and actual AWS resources (current state).

**Drift detection workflow:**
```
CloudFormation Template (desired)
        |
        | detect-stack-drift
        v
CloudFormation compares with actual resource configs
        |
        v
Drift Report:
  ├── IN_SYNC: matches template
  ├── MODIFIED: differs from template
  ├── DELETED: resource deleted manually
  └── NOT_CHECKED: resource type doesn't support drift
```

```bash
# Start drift detection
aws cloudformation detect-stack-drift \
  --stack-name MyProductionStack

# Check detection status
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id <detection-id>

# List drifted resources
aws cloudformation describe-stack-resource-drifts \
  --stack-name MyProductionStack \
  --stack-resource-drift-status-filters MODIFIED DELETED

# Example output for drifted resource:
{
  "LogicalResourceId": "MySecurityGroup",
  "ResourceType": "AWS::EC2::SecurityGroup",
  "StackResourceDriftStatus": "MODIFIED",
  "ExpectedProperties": "{\"GroupDescription\":\"Allow HTTPS\",\"SecurityGroupIngress\":[{\"IpProtocol\":\"tcp\",\"FromPort\":443,\"ToPort\":443,\"CidrIp\":\"0.0.0.0/0\"}]}",
  "ActualProperties": "{\"GroupDescription\":\"Allow HTTPS\",\"SecurityGroupIngress\":[{\"IpProtocol\":\"tcp\",\"FromPort\":443,\"ToPort\":443,\"CidrIp\":\"0.0.0.0/0\"},{\"IpProtocol\":\"tcp\",\"FromPort\":22,\"ToPort\":22,\"CidrIp\":\"0.0.0.0/0\"}]}"
}
```

**Automation: Scheduled drift detection:**
```yaml
# EventBridge rule to run drift detection weekly
WeeklyDriftDetection:
  Type: AWS::Events::Rule
  Properties:
    ScheduleExpression: cron(0 8 ? * MON *)
    State: ENABLED
    Targets:
      - Id: DriftDetectionLambda
        Arn: !GetAtt DriftDetectionFunction.Arn
```

```python
# Lambda: Run drift detection and notify on drift found
def handler(event, context):
    cfn = boto3.client('cloudformation')
    sns = boto3.client('sns')
    
    stacks = cfn.describe_stacks()['Stacks']
    drifted_stacks = []
    
    for stack in stacks:
        stack_name = stack['StackName']
        detection = cfn.detect_stack_drift(StackName=stack_name)
        
        # Poll until complete
        import time
        while True:
            status = cfn.describe_stack_drift_detection_status(
                StackDriftDetectionId=detection['StackDriftDetectionId']
            )
            if status['DetectionStatus'] != 'DETECTION_IN_PROGRESS':
                break
            time.sleep(5)
        
        if status['StackDriftStatus'] == 'DRIFTED':
            drifted_stacks.append(stack_name)
    
    if drifted_stacks:
        sns.publish(
            TopicArn=os.environ['NOTIFICATION_TOPIC'],
            Subject='CloudFormation Drift Detected',
            Message=f'Stacks with drift: {", ".join(drifted_stacks)}'
        )
```

### AWS Config for Continuous Compliance

AWS Config continuously monitors resource configurations and evaluates them against rules.

**Config components:**
- **Configuration Recorder** — Captures config changes for resources
- **Configuration Items** — Snapshot of resource config at a point in time
- **Config Rules** — Compliance checks (managed or custom)
- **Conformance Packs** — Collection of rules for compliance frameworks
- **Remediation Actions** — Automatic fixes when rules fail

**AWS-Managed Config Rules (exam-critical):**

| Rule | Checks |
|------|--------|
| `ec2-instance-no-public-ip` | EC2 instances not in public subnet with public IP |
| `s3-bucket-public-read-prohibited` | S3 buckets not publicly readable |
| `s3-bucket-versioning-enabled` | S3 versioning is on |
| `rds-multi-az-support` | RDS instances have Multi-AZ enabled |
| `encrypted-volumes` | EBS volumes are encrypted |
| `root-account-mfa-enabled` | Root account has MFA |
| `iam-password-policy` | IAM account password policy |
| `cloudtrail-enabled` | CloudTrail is enabled in the account |
| `vpc-sg-open-only-to-authorized-ports` | SGs don't have 0.0.0.0/0 on ports |
| `required-tags` | Resources have required tags |
| `ecs-task-definition-user-for-host-mode-check` | ECS task definitions with host networking aren't root |
| `lambda-function-settings-check` | Lambda settings (runtime, timeout, etc.) |
| `cloudformation-stack-drift-detection-check` | Checks for CFN stack drift |

**Custom Config Rules:**
```python
# Custom Config rule: check that all S3 buckets have lifecycle policies
def evaluate_compliance(configuration_item, rule_parameters):
    bucket_config = json.loads(configuration_item['configuration'])
    bucket_name = bucket_config['bucketName']
    
    try:
        lifecycle = s3.get_bucket_lifecycle_configuration(Bucket=bucket_name)
        if lifecycle.get('Rules'):
            return 'COMPLIANT'
        else:
            return 'NON_COMPLIANT'
    except ClientError as e:
        if e.response['Error']['Code'] == 'NoSuchLifecycleConfiguration':
            return 'NON_COMPLIANT'
        raise
```

**Config Remediation:**

AWS Config can automatically remediate non-compliant resources using SSM Automation documents:

```yaml
# CloudFormation: Config rule with auto-remediation
S3VersioningRule:
  Type: AWS::Config::ConfigRule
  Properties:
    ConfigRuleName: s3-versioning-enabled
    Source:
      Owner: AWS
      SourceIdentifier: S3_BUCKET_VERSIONING_ENABLED

S3VersioningRemediation:
  Type: AWS::Config::RemediationConfiguration
  Properties:
    ConfigRuleName: !Ref S3VersioningRule
    TargetType: SSM_DOCUMENT
    TargetId: AWS-ConfigureS3BucketVersioning  # SSM Automation document
    Parameters:
      AutomationAssumeRole:
        StaticValue:
          Values:
            - !GetAtt RemediationRole.Arn
      BucketName:
        ResourceValue:
          Value: RESOURCE_ID  # Pass the non-compliant bucket name
      VersioningState:
        StaticValue:
          Values:
            - Enabled
    Automatic: true              # Auto-remediate without manual trigger
    MaximumAutomaticAttempts: 3  # Max retry attempts
    RetryAttemptSeconds: 60      # Wait between retries
```

**Automatic vs. Manual Remediation:**
- `Automatic: true` — Remediation runs automatically when non-compliance detected
- `Automatic: false` — Must manually trigger from Config console or API

### AWS Config Conformance Packs

Pre-packaged collections of Config rules for compliance frameworks:

```yaml
# Example: PCI DSS conformance pack
aws configservice put-conformance-pack \
  --conformance-pack-name PCI-DSS-Compliance \
  --template-s3-uri s3://aws-config-rules/pci-dss-conformance-pack.yaml
```

**AWS-provided conformance packs:**
- PCI-DSS
- HIPAA Security Rule
- CIS AWS Foundations Benchmark
- NIST SP 800-53 Rev 5
- AWS Security Best Practices

### SSM State Manager for Drift Prevention

State Manager takes a **proactive approach**: instead of detecting drift, it continuously prevents it:

```yaml
# Association: ensure CloudWatch agent is always installed and running
EnsureCloudWatchAgent:
  Type: AWS::SSM::Association
  Properties:
    Name: AWS-ConfigureAWSPackage
    Targets:
      - Key: tag:ManagedBySSM
        Values:
          - 'true'
    Parameters:
      action:
        - Install
      name:
        - AmazonCloudWatchAgent
    ScheduleExpression: rate(1 hour)  # Check every hour
    ComplianceSeverity: CRITICAL
```

**Approach comparison:**

| Approach | When it catches drift | How it responds |
|----------|-----------------------|----------------|
| CFN Drift Detection | On-demand (scheduled) | Reports only |
| AWS Config Rules | Near real-time | Reports + optional auto-remediation |
| SSM State Manager | On schedule (proactive) | Enforces desired state |

---

## 3. Configuration & Code Examples

### Complete Drift Detection Pipeline

```yaml
# Scheduled Lambda triggers CFN drift detection → notifies on drift
DriftDetectionLambdaRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
    Policies:
      - PolicyName: DriftDetection
        PolicyDocument:
          Statement:
            - Effect: Allow
              Action:
                - cloudformation:DetectStackDrift
                - cloudformation:DescribeStackDriftDetectionStatus
                - cloudformation:DescribeStackResourceDrifts
                - cloudformation:DescribeStacks
              Resource: '*'
            - Effect: Allow
              Action: sns:Publish
              Resource: !Ref AlertTopic

WeeklyDriftCheck:
  Type: AWS::Events::Rule
  Properties:
    ScheduleExpression: cron(0 8 ? * MON *)
    Targets:
      - Id: DriftLambda
        Arn: !GetAtt DriftDetectionFunction.Arn
```

### Config Rule with SSM Auto-Remediation Pattern

```
Non-Compliant Resource Detected by Config
        |
        v
Config Rule Evaluation → NON_COMPLIANT
        |
        | (Automatic remediation)
        v
SSM Automation Document Triggered
        |
        v
Resource Remediated (e.g., encryption enabled, port closed)
        |
        v
Config Re-evaluates → COMPLIANT
```

### AWS Config with Notification on Non-Compliance

```yaml
# EventBridge rule: notify when Config finds non-compliance
ConfigComplianceAlert:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.config
      detail-type:
        - Config Rules Compliance Change
      detail:
        messageType:
          - ComplianceChangeNotification
        newEvaluationResult:
          complianceType:
            - NON_COMPLIANT
        configRuleName:
          - s3-bucket-versioning-enabled
          - encrypted-volumes
          - root-account-mfa-enabled
    Targets:
      - Arn: !Ref SecurityAlertTopic
        Id: SecurityTeamNotification
```

---

## 4. DevOps Use Cases

### Use Case 1: Security Group Drift Detection
```
Problem: Developer manually opens port 22 on production security group
Detection: 
  - AWS Config rule: vpc-sg-open-only-to-authorized-ports → NON_COMPLIANT
  - Alert sent to security team via SNS
  - Auto-remediation: SSM Automation closes port 22
  - CloudTrail captures who made the change
Timeline: Detection + remediation within ~2 minutes
```

### Use Case 2: Weekly Infrastructure Audit
```
Every Monday 8 AM:
  EventBridge → Lambda:
    1. Run CloudFormation drift detection on all stacks
    2. Scan AWS Config compliance dashboard
    3. Check SSM compliance dashboard
    4. Generate report: drifted resources, non-compliant resources
    5. Email to DevOps lead
    6. Create Jira tickets for HIGH severity issues
```

### Use Case 3: Compliance-Driven Pipeline Gate
```
Before promoting to production:
  1. CodeBuild: cfn-nag scan on CloudFormation template
  2. AWS Config Conformance Pack check: all rules compliant?
  3. If any rules FAIL: block pipeline promotion
  4. Only allow production deployment when Config shows COMPLIANT
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CloudFormation** | Drift detection for stack resources |
| **AWS Config** | Continuous compliance evaluation |
| **SSM Automation** | Remediation executor |
| **EventBridge** | Trigger Lambda/SNS on Config non-compliance |
| **CloudTrail** | Who made the drifting change? |
| **SNS** | Notifications for drift/non-compliance |
| **Lambda** | Custom remediation logic |
| **Security Hub** | Config findings aggregated in Security Hub |
| **S3** | Config delivery channel for configuration history |

---

## 6. Exam Traps & Tips

### Trap 1: CFN Drift Detection is Read-Only
- Drift detection does NOT fix drift — it only reports it
- To remediate, you must: re-apply the CloudFormation template, or import the resource
- Use AWS Config with remediation for automated fixing

### Trap 2: Config Rules Are Evaluated, Not Enforced
- Config rules detect non-compliance but don't prevent it
- To prevent: use SCPs, IAM policies, or config remediation
- To fix automatically: Config + SSM Automation remediation (Automatic: true)

### Trap 3: Config Recorder Must Be Running
- AWS Config only tracks changes AFTER the recorder is enabled
- Historical drift before Config was enabled is not captured
- Cost: Config charges per configuration item recorded ($0.003 per item in most regions)

### Trap 4: Conformance Pack vs. Single Rule
- Single Config rule = check one thing
- Conformance pack = bundle of rules for a compliance framework
- Use conformance packs for regulatory compliance (PCI, HIPAA, CIS)

### Trap 5: Auto-Remediation Retries
- `MaximumAutomaticAttempts` and `RetryAttemptSeconds` control retry behavior
- If max attempts reached, non-compliance remains with a note
- Need to investigate why remediation keeps failing

### Tip: Config + CloudTrail = Who+What
- Config tells you WHAT changed (old value → new value)
- CloudTrail tells you WHO changed it (API call, user/role, timestamp)
- Together they provide complete audit capability

---

## 7. Practice Questions

**Q1.** A security team discovers that a production EC2 security group was manually modified to allow port 22 from `0.0.0.0/0`. They want this detected automatically within minutes and the port automatically closed. What is the correct architecture?

A) Schedule weekly CloudFormation drift detection + SNS notification  
B) AWS Config rule (`vpc-sg-open-only-to-authorized-ports`) with automatic remediation using SSM Automation to remove the unauthorized rule  
C) CloudWatch Events monitoring security group changes + manual review  
D) GuardDuty detecting unauthorized SSH access attempts

**Answer: B**  
*Explanation:* AWS Config with the `vpc-sg-open-only-to-authorized-ports` rule evaluates security groups continuously (near real-time on change). Configuring automatic remediation with `Automatic: true` and an SSM Automation document that removes unauthorized ingress rules provides automated detection and remediation within minutes of the unauthorized change.

---

**Q2.** A DevOps team wants to detect when any developer has manually changed an S3 bucket's public access settings via the console, bypassing their CloudFormation template. What provides the MOST AUTOMATED detection?

A) AWS CloudFormation drift detection scheduled weekly  
B) AWS Config continuous compliance evaluation (config changes trigger rule evaluation)  
C) Manual S3 bucket audits in the AWS console  
D) CloudWatch Logs monitoring S3 API calls

**Answer: B**  
*Explanation:* AWS Config records every configuration change to S3 buckets and immediately evaluates applicable rules (like `s3-bucket-public-read-prohibited`). When the public access setting changes, Config detects the change within minutes and marks the resource as non-compliant. CloudFormation drift detection (A) only runs when triggered and is weekly, missing the change for up to a week.

---

**Q3.** A company runs a PCI DSS-compliant environment on AWS. They want to continuously verify that their AWS infrastructure meets PCI DSS requirements. What is the most efficient approach?

A) Hire an auditor to manually review AWS console settings monthly  
B) Write 50 custom Lambda functions to check each PCI DSS requirement  
C) Deploy the AWS Config PCI DSS Conformance Pack, which includes pre-built rules for PCI DSS controls  
D) Use CloudFormation drift detection to compare templates with current state

**Answer: C**  
*Explanation:* AWS Config provides pre-built Conformance Packs for major compliance frameworks including PCI DSS. These packs contain collections of Config rules that map to specific compliance controls. Deploying the PCI DSS Conformance Pack enables continuous automated evaluation against PCI requirements without writing custom code.

---

**Q4.** A CloudFormation drift detection run shows that an RDS instance in the production stack has been modified (the `MultiAZ` property changed from `true` to `false`). What action should the DevOps engineer take to fix the drift?

A) Run `aws cloudformation fix-drift --stack-name prod-stack`  
B) Update the CloudFormation template to set `MultiAZ: false` to match the actual state  
C) Re-execute the CloudFormation update with the original template to revert the change to `MultiAZ: true`  
D) Drift detection is informational only; the RDS change is now permanent

**Answer: C**  
*Explanation:* CloudFormation drift detection is read-only — it doesn't fix drift. To remediate drift (bring actual state back to desired state), run a CloudFormation stack update with the original template (which has `MultiAZ: true`). CloudFormation will update the RDS instance to re-enable Multi-AZ. Option D is wrong — drift CAN be remediated, it just requires manual action.

---

**Q5.** SSM State Manager is configured to run every 30 minutes on all production instances to ensure the CloudWatch agent is installed. AWS Config also has a rule checking that CloudWatch is installed. How do these two services complement each other?

A) They are redundant — only one is needed  
B) SSM State Manager proactively enforces the state; AWS Config evaluates and reports compliance — both provide value (enforcement vs. continuous audit trail)  
C) SSM State Manager replaces the need for AWS Config  
D) AWS Config triggers SSM State Manager to run when non-compliance is detected

**Answer: B**  
*Explanation:* These services have complementary roles. SSM State Manager PROACTIVELY enforces the desired state (installs CloudWatch agent if missing, every 30 minutes). AWS Config EVALUATES and RECORDS compliance status over time, providing an audit trail and dashboard. Config can also show when State Manager was unable to enforce compliance. Together: State Manager prevents drift, Config reports it if it occurs anyway.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts

**CloudFormation Drift Detection:**
- Detect-only (no remediation)
- Point-in-time (must be triggered, not continuous)
- Drift states: IN_SYNC, MODIFIED, DELETED, NOT_CHECKED
- Use EventBridge to schedule weekly drift detection

**AWS Config:**
- Continuous compliance evaluation
- Near real-time response to config changes
- Automatic remediation via SSM Automation (`Automatic: true`)
- Conformance Packs for compliance frameworks (PCI, HIPAA, CIS)
- Config = WHAT changed; CloudTrail = WHO changed it

**SSM State Manager:**
- PROACTIVE enforcement (not reactive)
- Runs on schedule to enforce desired state
- Compliance reporting for state manager associations

### Drift Remediation Architecture

```
Detect → Report → Remediate → Verify

CloudFormation drift → SNS alert → Manual CFN update
AWS Config non-compliance → Auto SSM remediation → Config re-evaluates
SSM State Manager → Enforces state every N minutes → Compliance dashboard
```

### Decision: Which Tool for Which Scenario?

| Scenario | Tool |
|----------|------|
| Security group has unauthorized rule → fix in minutes | AWS Config + SSM auto-remediation |
| Weekly infrastructure audit report | Scheduled Lambda + CFN drift detection |
| Ensure package always installed | SSM State Manager association |
| PCI/HIPAA compliance checking | AWS Config Conformance Pack |
| Who opened port 22? | CloudTrail |
| What changed on S3 bucket? | AWS Config history |
| Prevent drift proactively | SSM State Manager |
| Detect drift after it happens | AWS Config or CFN drift detection |
