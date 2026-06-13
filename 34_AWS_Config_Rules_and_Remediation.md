# 34 - AWS Config Rules and Remediation

## 1. Overview

AWS Config is a continuous monitoring service that evaluates your AWS resource configurations against desired compliance rules and can automatically remediate non-compliant resources. For DOP-C02, Config is the primary service for configuration compliance, drift detection, and automated remediation at scale.

**Core capabilities:**
- Continuous recording of resource configuration changes
- Managed and custom rules for compliance evaluation
- Automatic remediation via SSM Automation documents
- Conformance packs for industry standards (PCI, HIPAA, CIS)
- Multi-account / multi-region aggregation via Aggregators
- Configuration timeline and relationships

---

## 2. Deep Dive

### How AWS Config Works

```
Resource change occurs (or scheduled evaluation)
  ↓
Config recorder captures configuration snapshot
  ↓
Configuration item stored in Config S3 delivery bucket
  ↓
Rule evaluation triggered:
  - Change triggered: evaluate on every configuration change
  - Periodic: evaluate on schedule (1, 3, 6, 12, or 24 hours)
  ↓
Rule result: COMPLIANT | NON_COMPLIANT | NOT_APPLICABLE
  ↓
If NON_COMPLIANT AND remediation configured:
  → SSM Automation document runs automatically
  ↓
EventBridge event: compliance change notification
```

### Managed vs. Custom Rules

**Managed rules** (AWS-provided):
```
ec2-instance-no-public-ip           — No public IP on EC2
s3-bucket-public-read-prohibited    — No public S3 buckets
iam-user-mfa-enabled               — All IAM users have MFA
encrypted-volumes                   — EBS volumes must be encrypted
rds-storage-encrypted              — RDS instances must be encrypted
cloudtrail-enabled                 — CloudTrail must be active
root-account-mfa-enabled           — Root account has MFA
vpc-sg-open-only-to-authorized-ports — Restrict security group ports
required-tags                      — Resources must have specified tags
s3-bucket-versioning-enabled       — S3 versioning enabled
approved-amis-by-id                — EC2 must use approved AMIs
iam-policy-no-statements-with-admin-access — No wildcard admin IAM policies
```

**Custom rules** (Lambda-backed):
```
You write the logic in Lambda
  → Config invokes Lambda with configuration item
  → Lambda evaluates and returns COMPLIANT/NON_COMPLIANT
  → Used for business-specific compliance requirements
```

```python
# Custom Config rule: enforce naming convention
import boto3
import json

config_client = boto3.client('config')

def handler(event, context):
    invoking_event = json.loads(event['invokingEvent'])
    configuration_item = invoking_event['configurationItem']
    
    resource_type = configuration_item['resourceType']
    resource_id = configuration_item['resourceId']
    resource_name = configuration_item.get('resourceName', '')
    
    # Check naming convention: must start with "prod-", "staging-", or "dev-"
    valid_prefixes = ('prod-', 'staging-', 'dev-')
    is_compliant = any(resource_name.startswith(p) for p in valid_prefixes)
    
    annotation = 'Naming convention compliant' if is_compliant else \
        f'Resource name must start with prod-, staging-, or dev-. Got: {resource_name}'
    
    config_client.put_evaluations(
        Evaluations=[
            {
                'ComplianceResourceType': resource_type,
                'ComplianceResourceId': resource_id,
                'ComplianceType': 'COMPLIANT' if is_compliant else 'NON_COMPLIANT',
                'Annotation': annotation,
                'OrderingTimestamp': configuration_item['configurationItemCaptureTime']
            }
        ],
        ResultToken=event['resultToken']
    )
```

### Remediation Actions

**Manual vs. Automatic remediation:**

```yaml
# Automatic remediation: runs without human intervention
RemediationConfig:
  Type: AWS::Config::RemediationConfiguration
  Properties:
    ConfigRuleName: !Ref S3PublicAccessRule
    TargetType: SSM_DOCUMENT
    TargetId: AWS-DisableS3BucketPublicReadWrite
    Automatic: true
    MaximumAutomaticAttempts: 3
    RetryAttemptSeconds: 60
    Parameters:
      BucketName:
        ResourceValue:
          Value: RESOURCE_ID    # Passes the non-compliant resource ID
      AutomationAssumeRole:
        StaticValue:
          Values:
            - !GetAtt ConfigRemediationRole.Arn

# Manual remediation: creates button in console for human to click
ManualRemediation:
  Type: AWS::Config::RemediationConfiguration
  Properties:
    ConfigRuleName: !Ref UnencryptedVolumeRule
    TargetType: SSM_DOCUMENT
    TargetId: AWS-EncryptEBSVolume
    Automatic: false    # Human must trigger
    Parameters:
      VolumeId:
        ResourceValue:
          Value: RESOURCE_ID
```

**Common SSM documents for remediation:**
```
AWS-DisableS3BucketPublicReadWrite     — Block S3 public access
AWS-EnableS3BucketEncryption           — Enable S3 default encryption
AWS-EncryptEBSVolume                   — Encrypt unencrypted EBS volume
AWS-TerminateEC2Instance               — Terminate non-compliant instance
AWS-AttachIAMToInstance                — Attach IAM role to EC2 instance
AWSSupport-EnableVPCFlowLogs           — Enable VPC Flow Logs
AWS-DeleteAccessKey                    — Delete IAM access key
AWS-RevokeSecurityGroupIngress         — Remove security group rule
```

### Config Aggregator (Multi-Account)

```yaml
# Aggregate Config data from multiple accounts/regions
OrgConfigAggregator:
  Type: AWS::Config::ConfigurationAggregator
  Properties:
    ConfigurationAggregatorName: organization-aggregator
    OrganizationAggregationSource:
      RoleArn: !GetAtt AggregatorRole.Arn
      AllAwsRegions: true         # Aggregate from all regions
      # OR:
      # AwsRegions: [us-east-1, eu-west-1]

# Query aggregated data with Config Advanced Queries (SQL)
# SELECT resourceId, resourceType, accountId, awsRegion
# WHERE resourceType = 'AWS::EC2::Instance'
# AND configuration.state.name = 'running'
# AND accountId = '123456789012'
```

### Conformance Packs

Pre-packaged sets of Config rules + remediation for industry standards:

```yaml
PCIConformancePack:
  Type: AWS::Config::ConformancePack
  Properties:
    ConformancePackName: pci-dss-conformance-pack
    TemplateS3Uri: s3://aws-config-rules-packages-us-east-1/aws-pci-dss.yaml
    DeliveryS3Bucket: !Ref ConfigBucket
    ConformancePackInputParameters:
      - ParameterName: MFARequiredForConsoleAccess
        ParameterValue: 'true'
```

**Available conformance packs:**
- `AWS-PCI-DSS-v321` — PCI DSS compliance
- `AWS-CIS-Level-1` / `AWS-CIS-Level-2` — CIS Benchmarks
- `AWS-HIPAA-Security` — HIPAA security controls
- `AWS-NIST-800-53` — NIST 800-53 controls
- `Operational-Best-Practices-for-*` — AWS service-specific best practices

---

## 3. Configuration & Code Examples

### Complete Config Setup with Remediation

```yaml
# CloudFormation: Config recorder + rules + auto-remediation
ConfigRecorder:
  Type: AWS::Config::ConfigurationRecorder
  Properties:
    RoleARN: !GetAtt ConfigRole.Arn
    RecordingGroup:
      AllSupported: true
      IncludeGlobalResourceTypes: true    # IAM resources

ConfigDeliveryChannel:
  Type: AWS::Config::DeliveryChannel
  Properties:
    S3BucketName: !Ref ConfigBucket
    ConfigSnapshotDeliveryProperties:
      DeliveryFrequency: TwentyFour_Hours  # Snapshot every 24h
    SnsTopicARN: !Ref ConfigTopic

# Rule: S3 buckets must have public access blocked
S3PublicAccessRule:
  Type: AWS::Config::ConfigRule
  DependsOn: ConfigRecorder
  Properties:
    ConfigRuleName: s3-bucket-public-access-blocked
    Source:
      Owner: AWS
      SourceIdentifier: S3_BUCKET_LEVEL_PUBLIC_ACCESS_PROHIBITED
    Scope:
      ComplianceResourceTypes:
        - AWS::S3::Bucket

# Automatic remediation for non-compliant S3 buckets
S3RemediationConfig:
  Type: AWS::Config::RemediationConfiguration
  Properties:
    ConfigRuleName: !Ref S3PublicAccessRule
    TargetType: SSM_DOCUMENT
    TargetId: AWS-DisableS3BucketPublicReadWrite
    Automatic: true
    MaximumAutomaticAttempts: 5
    RetryAttemptSeconds: 120
    Parameters:
      BucketName:
        ResourceValue:
          Value: RESOURCE_ID
      AutomationAssumeRole:
        StaticValue:
          Values:
            - !GetAtt RemediationRole.Arn

# Rule: EC2 instances must have required tags
RequiredTagsRule:
  Type: AWS::Config::ConfigRule
  DependsOn: ConfigRecorder
  Properties:
    ConfigRuleName: required-tags-ec2
    Source:
      Owner: AWS
      SourceIdentifier: REQUIRED_TAGS
    InputParameters:
      tag1Key: Environment
      tag2Key: Owner
      tag3Key: CostCenter
    Scope:
      ComplianceResourceTypes:
        - AWS::EC2::Instance

# Rule: MFA must be enabled for IAM users
IAMMFARule:
  Type: AWS::Config::ConfigRule
  DependsOn: ConfigRecorder
  Properties:
    ConfigRuleName: iam-user-mfa-enabled
    Source:
      Owner: AWS
      SourceIdentifier: IAM_USER_MFA_ENABLED
    MaximumExecutionFrequency: TwentyFour_Hours   # Periodic, not change-triggered

RemediationRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: ssm.amazonaws.com
          Action: sts:AssumeRole
    ManagedPolicyArns:
      - arn:aws:iam::aws:policy/AdministratorAccess  # Scope down for production!
```

### EventBridge Integration for Non-Compliance

```yaml
# Alert on any Config non-compliance
ConfigNonComplianceRule:
  Type: AWS::Events::Rule
  Properties:
    Name: config-non-compliance-alert
    State: ENABLED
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
    Targets:
      - Id: SecurityAlert
        Arn: !Ref SecurityAlertTopic
        InputTransformer:
          InputPathsMap:
            resourceId: "$.detail.resourceId"
            resourceType: "$.detail.resourceType"
            rule: "$.detail.configRuleName"
            account: "$.account"
          InputTemplate: |
            "NON_COMPLIANT: <resourceType> <resourceId> violates rule <rule> in account <account>"
```

### Config Advanced Queries

```sql
-- Find all unencrypted EBS volumes
SELECT
  resourceId,
  accountId,
  awsRegion,
  configuration.encrypted,
  configuration.size
WHERE
  resourceType = 'AWS::EC2::Volume'
  AND configuration.encrypted = false

-- Find EC2 instances without required tags
SELECT
  resourceId,
  accountId,
  awsRegion,
  tags
WHERE
  resourceType = 'AWS::EC2::Instance'
  AND NOT tags.key = 'Environment'

-- Find IAM users without MFA
SELECT
  resourceId,
  accountId,
  configuration.mfaActive
WHERE
  resourceType = 'AWS::IAM::User'
  AND configuration.mfaActive = false
```

---

## 4. DevOps Use Cases

### Use Case 1: Continuous Security Compliance

```
AWS Config continuously monitors:
  - S3 buckets: public access blocked
  - EC2 instances: no direct public IP
  - Security groups: no 0.0.0.0/0 on port 22
  - IAM users: MFA enabled
  - CloudTrail: logging enabled

Any violation:
  → Config marks resource NON_COMPLIANT
  → EventBridge fires
  → SNS alert to security team
  → Auto-remediation via SSM runs
  → Resource returns to compliant state

Result: Violations are fixed within minutes automatically
```

### Use Case 2: Tagging Governance

```
Required tags for cost attribution:
  - Environment: prod/staging/dev
  - Owner: team email
  - CostCenter: cost code

Config rule: REQUIRED_TAGS for all EC2, RDS, ECS

Non-compliant resources:
  → Alert to owner via SNS (extracted from instance metadata or creator CloudTrail event)
  → If no action within 24h: auto-stop the instance (SSM automation)
  → Finance reports on compliant vs non-compliant spend
```

### Use Case 3: CIS Benchmark Compliance

```
Security team requirement: maintain CIS Level 2 compliance

AWS::Config::ConformancePack: AWS-CIS-Level-2
  → Evaluates 50+ CIS controls
  → Score: 85% compliant

Non-compliant rules:
  1. Root MFA not enabled → manual task: alert executives
  2. CloudTrail log encryption not enabled → auto-remediate: enable KMS
  3. VPC Flow Logs not enabled → auto-remediate: enable flow logs

Monthly report: conformance pack compliance score sent to CISO
```

---

## 5. Integration Points

| Service | Config Integration |
|---------|------------------|
| **S3** | Delivery channel for configuration snapshots and history |
| **SSM** | Automation documents for automatic remediation |
| **EventBridge** | Compliance change events trigger automation |
| **SNS** | Notifications for non-compliance events |
| **CloudTrail** | Config history correlates with CloudTrail API calls |
| **Organizations** | Aggregator collects compliance data across all accounts |
| **Security Hub** | Config findings sent to Security Hub as controls |
| **Lambda** | Custom rules evaluate complex compliance requirements |
| **Athena** | Query Config history stored in S3 |

---

## 6. Exam Traps & Tips

### Trap 1: Config Records Changes, Doesn't Prevent Them
- Config evaluates compliance AFTER resources are created/changed
- Config does NOT prevent non-compliant resources from being created
- To PREVENT: use IAM SCPs or IAM permission boundaries
- Config detects + remediate vs. IAM prevents

### Trap 2: Change-Triggered vs. Periodic Rules
- Change-triggered = evaluates when resource configuration changes
- Periodic = evaluates on a schedule (1, 3, 6, 12, 24 hours)
- IAM rules (MFA, access keys) must be periodic (IAM doesn't emit Config events for all changes)
- Most infrastructure rules can be change-triggered

### Trap 3: Remediation Requires SSM Automation
- Auto-remediation uses SSM Automation documents
- `Automatic: true` + `MaximumAutomaticAttempts` controls retry behavior
- The SSM execution role must have permissions to remediate the resource
- Without proper IAM role: remediation fails silently

### Trap 4: Config Aggregator ≠ Central Control
- Aggregator collects compliance data centrally for reporting
- Aggregator does NOT deploy rules to member accounts
- To deploy rules across accounts: use CloudFormation StackSets or Organizations
- Aggregated view = read-only compliance dashboard

### Trap 5: Global Resources
- `IncludeGlobalResourceTypes: true` records IAM users, roles, policies
- Global resources recorded only in us-east-1 by default
- Multi-region Config needs this enabled in each region's recorder

### Trap 6: Config vs. CloudFormation Drift
- **Config**: continuous monitoring, can auto-remediate, broad coverage
- **CloudFormation drift**: detects changes from stack's expected state only
- Config works on all resources regardless of how they were created
- Use Config for ongoing compliance; CloudFormation drift for stack-specific checks

---

## 7. Practice Questions

**Q1.** A security team wants to automatically block public access on any S3 bucket that is made public. They need this to happen within 5 minutes of the change. What is the most operationally efficient approach?

A) CloudWatch Events rule monitoring S3 API calls → Lambda to block access  
B) AWS Config rule `S3_BUCKET_LEVEL_PUBLIC_ACCESS_PROHIBITED` with automatic remediation using `AWS-DisableS3BucketPublicReadWrite` SSM document  
C) S3 bucket policies with explicit Deny for public access on all buckets  
D) AWS Trusted Advisor alert for public S3 buckets

**Answer: B**  
*Explanation:* AWS Config change-triggered rules evaluate within minutes of configuration changes. Combined with automatic remediation pointing to the SSM automation document, non-compliant buckets are automatically fixed. Option A would also work but requires more custom code. Option C is preventive but doesn't handle buckets that were misconfigured before the policy was applied.

---

**Q2.** A compliance audit requires evidence that all EC2 instances in the organization have been continuously monitored for encryption compliance for the past 12 months. Which service provides this historical evidence?

A) CloudTrail Lake with 12-month retention  
B) AWS Config with configuration history and compliance timeline, aggregated via Config Aggregator  
C) GuardDuty findings history  
D) AWS Trusted Advisor reports

**Answer: B**  
*Explanation:* AWS Config maintains a continuous configuration and compliance history for all evaluated resources. The configuration timeline shows resource configuration at any point in time, and compliance history shows when rules were compliant or non-compliant. A Config Aggregator can aggregate this data across all organization accounts for a centralized compliance view required by auditors.

---

**Q3.** An organization deploys AWS Config with automatic remediation for non-compliant security groups. A developer reports that their security group keeps reverting changes. What is the cause and how should it be addressed?

A) This is normal behavior; developers should not change security group rules  
B) Config's automatic remediation is reverting the changes; exempt the developer's security group using Config rule scope/exceptions  
C) The Config recorder should be disabled for development accounts  
D) The SSM automation is misconfigured

**Answer: B**  
*Explanation:* AWS Config automatic remediation will undo changes that violate rules, even if they were intentional. For development environments or specific resources that need exceptions, Config rules support scope configuration to exclude specific resources by tag or resource ID. The appropriate fix is to scope the rule or mark the resource as an exception, not disable Config.

---

**Q4.** A company wants to enforce a rule that all IAM users must have MFA enabled. They create a Config rule but notice it's evaluating every 24 hours, not immediately when a new user is created. Why is this the case and is it correct?

A) The Config recorder is not configured for IAM resources  
B) The Config rule is configured as periodic because IAM MFA status changes may not trigger configuration change events; periodic evaluation ensures all users are checked regularly  
C) Config rules cannot evaluate IAM resources  
D) The 24-hour evaluation is a bug; it should be change-triggered

**Answer: B**  
*Explanation:* Some IAM compliance attributes (like MFA device association) don't always trigger Config change notifications. Periodic evaluation (every 1-24 hours) ensures all users are evaluated even if Config didn't receive a change event. For IAM compliance rules like `IAM_USER_MFA_ENABLED`, periodic is the correct and recommended trigger type. This is expected behavior, not a bug.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Config **detects and remediates** (reactive); IAM/SCPs **prevent** (proactive)
- Automatic remediation uses **SSM Automation** documents
- Change-triggered rules = near real-time; Periodic rules = 1-24 hour delay
- IAM rules should be **periodic** (MFA, password policy, access keys)
- Config Aggregator = centralized compliance view (read-only, doesn't deploy rules)
- Conformance packs = pre-packaged rule sets for PCI, HIPAA, CIS, NIST
- `IncludeGlobalResourceTypes: true` needed for IAM monitoring

### Remediation Path

```
Config rule → NON_COMPLIANT
  → (if Automatic: true)
  → SSM Automation document runs
  → Resource brought to compliant state
  → Config re-evaluates → COMPLIANT
  → EventBridge: compliance restored notification
```
