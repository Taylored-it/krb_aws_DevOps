# 33 - EventBridge Rules and Automation

## 1. Overview

Amazon EventBridge is the core event routing service for automating operational workflows in AWS. While covered briefly in the messaging module (file 25), this file focuses on **operational automation patterns** — the primary DOP-C02 use case: detecting AWS service events and automatically triggering remediation, notification, and workflow actions.

**EventBridge operational automation = "If AWS service does X, automatically do Y"**

---

## 2. Deep Dive

### EventBridge vs. CloudWatch Events

```
CloudWatch Events = Legacy name for EventBridge default bus
EventBridge = New name + additional features:
  - Custom event buses
  - Partner event buses (SaaS integrations)
  - EventBridge Pipes
  - EventBridge Scheduler
  - Schema Registry
  - Input transformation

Same underlying service — CloudWatch Events and EventBridge default bus
are the same thing, just renamed.
```

### Event Structure

Every AWS service event follows this structure:

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "source": "aws.ec2",
  "account": "123456789012",
  "time": "2024-01-15T14:30:00Z",
  "region": "us-east-1",
  "resources": ["arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0"],
  "detail-type": "EC2 Instance State-change Notification",
  "detail": {
    "instance-id": "i-1234567890abcdef0",
    "state": "terminated"
  }
}
```

### Comprehensive Event Pattern Examples

```json
// EC2 instance terminated
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["terminated"] }
}

// CodePipeline failed
{
  "source": ["aws.codepipeline"],
  "detail-type": ["CodePipeline Pipeline Execution State Change"],
  "detail": { "state": ["FAILED"] }
}

// CodeDeploy deployment completed (success or failure)
{
  "source": ["aws.codedeploy"],
  "detail-type": ["CodeDeploy Deployment State-change Notification"],
  "detail": { "state": ["SUCCESS", "FAILURE"] }
}

// Scheduled event (cron)
{
  "source": ["aws.events"],
  "detail-type": ["Scheduled Event"]
}

// Auto Scaling launch or terminate
{
  "source": ["aws.autoscaling"],
  "detail-type": ["EC2 Instance Launch Successful", "EC2 Instance Terminate Successful"]
}

// GuardDuty HIGH severity finding
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{ "numeric": [">=", 7.0] }]
  }
}

// S3 bucket policy change (via CloudTrail)
{
  "source": ["aws.s3"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": ["PutBucketPolicy", "DeleteBucketPolicy", "PutBucketAcl"]
  }
}

// CloudFormation stack drift detected
{
  "source": ["aws.cloudformation"],
  "detail-type": ["CloudFormation Drift Detection Status Change"],
  "detail": { "status-details": { "stack-drift-status": ["DRIFTED"] } }
}

// ECR image push
{
  "source": ["aws.ecr"],
  "detail-type": ["ECR Image Action"],
  "detail": {
    "action-type": ["PUSH"],
    "repository-name": ["my-app"]
  }
}

// AWS Health event affecting your account
{
  "source": ["aws.health"],
  "detail-type": ["AWS Health Event"],
  "detail": {
    "service": ["EC2"],
    "eventTypeCategory": ["issue"]
  }
}
```

### Input Transformation

Transform events before sending to targets — extract fields, reshape JSON:

```json
// Input transformer: extract specific fields
{
  "InputPathsMap": {
    "instance": "$.detail.instance-id",
    "state": "$.detail.state",
    "region": "$.region",
    "time": "$.time"
  },
  "InputTemplate": "{\"Message\": \"Instance <instance> changed to state <state> in <region> at <time>\"}"
}

// Extract to send cleaner payload to Lambda
{
  "InputPathsMap": {
    "pipelineName": "$.detail.pipeline",
    "state": "$.detail.state",
    "executionId": "$.detail.execution-id"
  },
  "InputTemplate": "{\"pipeline\": \"<pipelineName>\", \"status\": \"<state>\", \"executionId\": \"<executionId>\"}"
}
```

### EventBridge Targets

```
Direct targets (no Lambda needed):
  - API Gateway
  - SQS (standard and FIFO)
  - SNS
  - Kinesis Data Streams
  - Kinesis Firehose
  - Step Functions
  - ECS task (run new task)
  - CodeBuild (start build)
  - CodePipeline (start pipeline)
  - SSM Run Command
  - SSM Automation
  - Batch job submission
  - Lambda
  - EventBridge bus (cross-account)
  - AppSync (mutations)

→ Prefer direct targets over Lambda intermediary when possible
```

### Dead Letter Queue for EventBridge

```yaml
MyRule:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source: ["aws.codepipeline"]
    Targets:
      - Id: ProcessorFunction
        Arn: !GetAtt ProcessorFunction.Arn
        DeadLetterConfig:
          Arn: !GetAtt DLQ.Arn   # Events that failed delivery go here
        RetryPolicy:
          MaximumRetryAttempts: 3
          MaximumEventAgeInSeconds: 600  # 10 minutes
```

---

## 3. Configuration & Code Examples

### Operational Automation Examples

```yaml
# Auto-tag new EC2 instances on launch
AutoTagRule:
  Type: AWS::Events::Rule
  Properties:
    Name: auto-tag-ec2-on-launch
    State: ENABLED
    EventPattern:
      source:
        - aws.ec2
      detail-type:
        - AWS API Call via CloudTrail
      detail:
        eventName:
          - RunInstances
    Targets:
      - Id: AutoTagLambda
        Arn: !GetAtt AutoTagFunction.Arn

# Trigger CodePipeline when ECR image is pushed
ECRToPipelineRule:
  Type: AWS::Events::Rule
  Properties:
    Name: ecr-push-trigger-pipeline
    State: ENABLED
    EventPattern:
      source:
        - aws.ecr
      detail-type:
        - ECR Image Action
      detail:
        action-type:
          - PUSH
        repository-name:
          - my-app
        image-tag:
          - latest
    Targets:
      - Id: TriggerPipeline
        Arn: !Sub 'arn:aws:codepipeline:${AWS::Region}:${AWS::AccountId}:my-deploy-pipeline'
        RoleArn: !GetAtt EventBridgePipelineRole.Arn

# Notify on CodePipeline stage failure
PipelineFailureRule:
  Type: AWS::Events::Rule
  Properties:
    Name: pipeline-failure-notification
    State: ENABLED
    EventPattern:
      source:
        - aws.codepipeline
      detail-type:
        - CodePipeline Stage Execution State Change
      detail:
        state:
          - FAILED
    Targets:
      - Id: AlertTopic
        Arn: !Ref PipelineAlertTopic
        InputTransformer:
          InputPathsMap:
            pipeline: "$.detail.pipeline"
            stage: "$.detail.stage"
            time: "$.time"
          InputTemplate: |
            "Pipeline <pipeline> failed at stage <stage> on <time>"

# Auto-start CodeBuild security scan when code is pushed
CodeCommitToScanRule:
  Type: AWS::Events::Rule
  Properties:
    Name: codecommit-trigger-security-scan
    State: ENABLED
    EventPattern:
      source:
        - aws.codecommit
      detail-type:
        - CodeCommit Repository State Change
      detail:
        event:
          - referenceUpdated
        referenceName:
          - main
          - master
    Targets:
      - Id: SecurityScanBuild
        Arn: !Sub 'arn:aws:codebuild:${AWS::Region}:${AWS::AccountId}:project/security-scan'
        RoleArn: !GetAtt EventBridgeCodeBuildRole.Arn

# Scheduled: Daily backup verification
DailyBackupCheck:
  Type: AWS::Events::Rule
  Properties:
    Name: daily-backup-verification
    State: ENABLED
    ScheduleExpression: cron(0 6 * * ? *)   # 6 AM UTC daily
    Targets:
      - Id: BackupVerificationFunction
        Arn: !GetAtt BackupVerificationFunction.Arn
        Input: '{"verificationMode": "full", "notifyOnSuccess": false}'
```

### Complex Automation: Instance Non-Compliance Response

```python
def handler(event, context):
    """
    Triggered by EventBridge when EC2 instance state changes.
    Checks if instance is compliant; if not, quarantine it.
    """
    detail = event['detail']
    instance_id = detail['instance-id']
    state = detail['state']
    
    if state != 'running':
        return
    
    ec2 = boto3.client('ec2')
    ssm = boto3.client('ssm')
    
    # Check if instance has required tags
    response = ec2.describe_tags(
        Filters=[
            {'Name': 'resource-id', 'Values': [instance_id]},
            {'Name': 'key', 'Values': ['Environment', 'Owner', 'CostCenter']}
        ]
    )
    
    required_tags = {'Environment', 'Owner', 'CostCenter'}
    found_tags = {tag['Key'] for tag in response['Tags']}
    missing_tags = required_tags - found_tags
    
    if missing_tags:
        # Non-compliant: quarantine the instance
        print(f"Instance {instance_id} missing tags: {missing_tags}")
        
        # Isolate: add to quarantine security group
        ec2.modify_instance_attribute(
            InstanceId=instance_id,
            Groups=['sg-quarantine-id']  # Pre-created quarantine SG with no outbound
        )
        
        # Stop the instance
        ec2.stop_instances(InstanceIds=[instance_id])
        
        # Create SSM OpsItem for investigation
        ssm.create_ops_item(
            Title=f'Non-Compliant EC2 Instance: {instance_id}',
            Source='compliance-automation',
            Severity='3',
            Category='Cost',
            Description=f'Instance {instance_id} launched without required tags: {missing_tags}. Instance quarantined.',
            OperationalData={
                'InstanceId': {'Value': instance_id, 'Type': 'SearchableString'},
                'MissingTags': {'Value': str(missing_tags), 'Type': 'String'}
            }
        )
```

### EventBridge Rule with SSM Automation Target

```yaml
# Directly trigger SSM Automation without Lambda intermediary
GuardDutyRemediationRule:
  Type: AWS::Events::Rule
  Properties:
    Name: guardduty-high-severity-remediation
    State: ENABLED
    EventPattern:
      source:
        - aws.guardduty
      detail-type:
        - GuardDuty Finding
      detail:
        severity:
          - numeric:
              - ">="
              - 7.0
        type:
          - prefix: UnauthorizedAccess
    Targets:
      - Id: SSMIsolateInstance
        Arn: !Sub 'arn:aws:ssm:${AWS::Region}:${AWS::AccountId}:automation-definition/AWS-IsolateEC2Instance'
        RoleArn: !GetAtt EventBridgeSSMRole.Arn
        InputTransformer:
          InputPathsMap:
            instanceId: "$.detail.resource.instanceDetails.instanceId"
          InputTemplate: |
            {"InstanceId": ["<instanceId>"]}
```

---

## 4. DevOps Use Cases

### Use Case 1: Full CI/CD Event Chain

```
Developer pushes to main branch
  → CodeCommit event → EventBridge
  → EventBridge rule: start CodePipeline
  → CodePipeline executes: Build → Test → Deploy
  → CodePipeline stage FAILED event → EventBridge
  → EventBridge rule: notify team via SNS
  → CodePipeline SUCCESS event → EventBridge
  → EventBridge rule: trigger integration test suite (CodeBuild)
  → CodeBuild SUCCEEDED → EventBridge
  → EventBridge rule: update deployment record in DynamoDB
```

### Use Case 2: Proactive Security Response

```
GuardDuty: HIGH severity finding (malicious IP detected)
  → EventBridge rule: severity >= 7
  → Target 1: SNS → security team alert
  → Target 2: SSM Automation → isolate EC2 instance
  → Target 3: Step Functions → run full incident playbook
    - Snapshot instance for forensics
    - Revoke IAM credentials
    - Notify compliance team
    - Create ticket in JIRA via Lambda
```

### Use Case 3: Scheduled Operational Hygiene

```
Every Sunday 2 AM:
  EventBridge Scheduler → Lambda → scan for:
    - Unattached EBS volumes (cost waste)
    - Snapshots older than 90 days
    - EC2 instances stopped for > 30 days
    - Security groups with 0.0.0.0/0 ingress
  → Report to S3 → SNS notification to ops team
```

---

## 5. Integration Points

| Service | EventBridge Pattern |
|---------|-------------------|
| **CodePipeline** | Start execution / failure notifications |
| **CodeBuild** | Start build / scan on commit events |
| **CodeDeploy** | Deployment state change notifications |
| **CodeCommit** | Repository state changes → pipeline triggers |
| **ECR** | Image push → pipeline triggers |
| **GuardDuty** | Security findings → automated remediation |
| **SSM** | Direct target for Run Command and Automation |
| **Step Functions** | Complex incident response orchestration |
| **Lambda** | Custom logic when no direct target fits |
| **SNS** | Fan-out notifications to multiple subscribers |
| **SQS** | Queue events for reliable async processing |

---

## 6. Exam Traps & Tips

### Trap 1: EventBridge ≠ SNS for AWS Service Events
- SNS cannot directly receive native AWS service events
- EventBridge is the correct service for AWS-native event routing
- EventBridge → SNS is valid (EventBridge routes to SNS as a target)
- But SNS alone cannot match patterns on AWS service events

### Trap 2: IAM Role for EventBridge → CodePipeline/CodeBuild
- EventBridge needs an IAM role to invoke CodePipeline/CodeBuild
- The role must have: `codepipeline:StartPipelineExecution` or `codebuild:StartBuild`
- Lambda targets use Lambda resource-based policies (AddPermission), not IAM roles

### Trap 3: CloudTrail Events on Default Bus
- Management API call events from CloudTrail appear on EventBridge default bus
- Pattern: `detail-type: "AWS API Call via CloudTrail"`
- Must have CloudTrail enabled; events appear with delay (~15 min)
- For near-real-time: use CloudWatch Logs metric filters instead

### Trap 4: Schedule vs. Rate Expressions
- `rate(5 minutes)` = every 5 minutes from creation time
- `cron(0 6 * * ? *)` = specific time (6 AM UTC every day)
- `?` in cron = "no specific value" for day-of-month OR day-of-week (must use ? in one of them)
- AWS cron is 6-field: minute hour day-of-month month day-of-week year

### Trap 5: EventBridge Delivery Guarantees
- EventBridge is "at-least-once" delivery
- Add DLQ on targets for failed deliveries
- For strict exactly-once: use SQS as target with idempotent consumer

---

## 7. Practice Questions

**Q1.** A company wants to automatically start a CodePipeline whenever a new Docker image is pushed to ECR with the tag `latest`. Which EventBridge configuration achieves this?

A) Configure an S3 notification on the ECR artifact bucket  
B) EventBridge rule: source `aws.ecr`, detail-type `ECR Image Action`, detail: action-type `PUSH` and image-tag `latest`, target: CodePipeline StartPipelineExecution  
C) Configure a CloudWatch Alarm on ECR metrics to trigger CodePipeline  
D) Use Lambda polling ECR API every minute to check for new images

**Answer: B**  
*Explanation:* ECR emits native EventBridge events for image pushes. An EventBridge rule matching `source: aws.ecr`, `detail-type: ECR Image Action`, `action-type: PUSH`, and `image-tag: latest` captures these events. CodePipeline is a supported EventBridge target (with an IAM role granting `codepipeline:StartPipelineExecution`). This is event-driven and immediate.

---

**Q2.** A DevOps team receives too many alerts when their CodePipeline has a stage failure. They want to receive ONE notification per pipeline execution failure (not one per stage failure). What EventBridge configuration achieves this?

A) Use `detail-type: CodePipeline Pipeline Execution State Change` instead of Stage Execution  
B) Create a filter on the SNS topic to deduplicate notifications  
C) Configure a Lambda function to aggregate stage failures into a single notification  
D) Use `detail-type: CodePipeline Action Execution State Change`

**Answer: A**  
*Explanation:* CodePipeline emits three event detail-types: Pipeline Execution State Change, Stage Execution State Change, and Action Execution State Change. Using "Pipeline Execution State Change" with `state: FAILED` fires once when the entire pipeline execution fails, not once per stage. This is exactly the right granularity for a single notification per failure.

---

**Q3.** An EventBridge rule successfully matches events but the target Lambda function is not being invoked. The team confirmed the rule matches by testing it in the console. What is the most likely cause?

A) Lambda has a deployment package that's too large  
B) The Lambda function's resource-based policy does not allow `events.amazonaws.com` to invoke it  
C) EventBridge cannot target Lambda functions directly  
D) The Lambda function is in a different region than the EventBridge rule

**Answer: B**  
*Explanation:* For EventBridge to invoke a Lambda function, the Lambda function must have a resource-based policy (created via `AddPermission`) granting `events.amazonaws.com` permission to invoke it. Without this permission, EventBridge has no access and silently fails to invoke the Lambda. CloudFormation handles this automatically with `AWS::Lambda::Permission` when associating Lambda with EventBridge rules.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- EventBridge = default bus (same as CloudWatch Events) + custom buses + Pipes + Scheduler
- CloudTrail API events appear on EventBridge with ~15 min delay
- Lambda targets need `lambda:InvokeFunction` resource-based policy from `events.amazonaws.com`
- CodePipeline/CodeBuild targets need IAM role on the EventBridge rule
- **Prefer direct EventBridge targets over Lambda intermediary** when possible (SSM, CodePipeline, etc.)
- EventBridge is "at-least-once" — use DLQ for delivery failure handling
- AWS cron: 6 fields including year, use `?` for either day-of-month OR day-of-week

### Most Common Automation Patterns

| Trigger | Typical Target |
|---------|---------------|
| ECR image push | CodePipeline |
| CodeCommit push | CodeBuild / CodePipeline |
| Pipeline failure | SNS notification |
| GuardDuty finding | SSM Automation / Lambda |
| EC2 launch | Lambda (auto-tag) |
| Scheduled cron | Lambda / SSM Run Command |
| CFN drift detected | Lambda / SNS alert |
