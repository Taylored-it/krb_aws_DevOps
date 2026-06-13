# 44 - Auto-Remediation Patterns

## 1. Overview

Auto-remediation automatically fixes non-compliant or degraded infrastructure without human intervention. For DOP-C02, understand how to chain AWS services to detect, decide, and remediate — covering the full spectrum from simple resource fixes to complex multi-step recovery workflows.

**The Detect → Decide → Remediate pattern:**
```
Detect:    CloudWatch, Config, GuardDuty, Inspector, Macie, Health
Decide:    Lambda, Step Functions, EventBridge rules
Remediate: SSM Automation, Lambda, CodeDeploy, EC2 API, IAM API
```

---

## 2. Deep Dive

### Auto-Remediation Architecture Patterns

**Pattern 1: Simple Event → SSM Direct**
```
AWS Config NON_COMPLIANT → SSM Automation (direct target)
GuardDuty finding → EventBridge → SSM Automation (direct target)
CloudWatch Alarm → SSM Automation (alarm action)

Use when: Single-step remediation with pre-built SSM docs
```

**Pattern 2: Event → Lambda → Remediation**
```
EventBridge → Lambda → EC2/IAM/S3 API calls

Use when: Complex logic, multiple API calls, conditional remediation
```

**Pattern 3: Event → Step Functions → Multi-Service**
```
EventBridge → Step Functions → parallel remediation steps:
  ├── Lambda: isolate instance
  ├── SSM: capture diagnostics
  ├── SNS: notify team
  └── SSM: create OpsItem

Use when: Complex workflows with error handling, retries, human approval
```

**Pattern 4: Config → SSM Automatic Remediation**
```
Config rule evaluates → NON_COMPLIANT → SSM Automation
(This is Config's built-in remediation, no EventBridge needed)

Advantages: Retry logic built-in, automatic re-evaluation
Use when: Simple resource-level compliance fixes
```

### Idempotency in Remediation

```python
# Always make remediation idempotent
def enable_s3_encryption(bucket_name):
    s3 = boto3.client('s3')
    
    # Check current state first
    try:
        current = s3.get_bucket_encryption(Bucket=bucket_name)
        # Already encrypted - nothing to do
        return {'status': 'already_compliant', 'bucket': bucket_name}
    except s3.exceptions.ClientError as e:
        if e.response['Error']['Code'] == 'ServerSideEncryptionConfigurationNotFoundError':
            pass  # Not encrypted, proceed
        else:
            raise
    
    # Apply encryption
    s3.put_bucket_encryption(
        Bucket=bucket_name,
        ServerSideEncryptionConfiguration={
            'Rules': [{
                'ApplyServerSideEncryptionByDefault': {
                    'SSEAlgorithm': 'aws:kms',
                    'KMSMasterKeyID': 'aws/s3'
                }
            }]
        }
    )
    return {'status': 'remediated', 'bucket': bucket_name}
```

### Step Functions for Complex Remediation

```json
{
  "Comment": "Compromised Instance Response Workflow",
  "StartAt": "CheckSeverity",
  "States": {
    "CheckSeverity": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.severity",
          "NumericGreaterThanEquals": 7.0,
          "Next": "ImmediateIsolation"
        }
      ],
      "Default": "NotifyAndWait"
    },
    "ImmediateIsolation": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "QuarantineInstance",
          "States": {
            "QuarantineInstance": {
              "Type": "Task",
              "Resource": "arn:aws:states:::lambda:invoke",
              "Parameters": {
                "FunctionName": "isolate-instance",
                "Payload.$": "$"
              },
              "End": true
            }
          }
        },
        {
          "StartAt": "CreateForensicSnapshot",
          "States": {
            "CreateForensicSnapshot": {
              "Type": "Task",
              "Resource": "arn:aws:states:::ssm:startAutomationExecution.sync",
              "Parameters": {
                "DocumentName": "ForensicSnapshot",
                "Parameters": {
                  "InstanceId.$": ["$.instanceId"]
                }
              },
              "End": true
            }
          }
        },
        {
          "StartAt": "NotifySecurityTeam",
          "States": {
            "NotifySecurityTeam": {
              "Type": "Task",
              "Resource": "arn:aws:states:::sns:publish",
              "Parameters": {
                "TopicArn": "arn:aws:sns:us-east-1:123456789012:security-critical",
                "Message.$": "States.Format('CRITICAL: Instance {} compromised', $.instanceId)"
              },
              "End": true
            }
          }
        }
      ],
      "Next": "WaitForTeamResponse"
    },
    "WaitForTeamResponse": {
      "Type": "Wait",
      "Seconds": 3600,
      "End": true
    },
    "NotifyAndWait": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:123456789012:security-medium",
        "Message.$": "States.Format('Medium severity finding: {}', $.title)"
      },
      "End": true
    }
  }
}
```

---

## 3. Configuration & Code Examples

### Comprehensive Remediation Lambda

```python
import boto3
import json
from enum import Enum

class RemediationAction(Enum):
    BLOCK_S3_PUBLIC = "block_s3_public"
    ENABLE_S3_ENCRYPTION = "enable_s3_encryption"
    QUARANTINE_EC2 = "quarantine_ec2"
    REVOKE_IAM_KEYS = "revoke_iam_keys"
    ENABLE_CLOUDTRAIL = "enable_cloudtrail"

def handler(event, context):
    """Route remediation actions based on event source and type."""
    
    source = event.get('source', '')
    detail_type = event.get('detail-type', '')
    detail = event.get('detail', {})
    
    actions = determine_remediation_actions(source, detail_type, detail)
    results = []
    
    for action in actions:
        try:
            result = execute_remediation(action, detail)
            results.append({'action': action.value, 'status': 'SUCCESS', 'result': result})
        except Exception as e:
            results.append({'action': action.value, 'status': 'FAILED', 'error': str(e)})
            # Continue with other remediation actions even if one fails
    
    return {'remediationResults': results}

def determine_remediation_actions(source, detail_type, detail):
    """Determine what remediation actions to take based on the event."""
    actions = []
    
    if source == 'aws.config':
        rule_name = detail.get('configRuleName', '')
        if 's3-bucket-public' in rule_name:
            actions.append(RemediationAction.BLOCK_S3_PUBLIC)
        elif 's3-bucket-encryption' in rule_name:
            actions.append(RemediationAction.ENABLE_S3_ENCRYPTION)
    
    elif source == 'aws.guardduty':
        finding_type = detail.get('type', '')
        severity = detail.get('severity', 0)
        
        if 'InstanceCredentialExfiltration' in finding_type and severity >= 7:
            actions.append(RemediationAction.QUARANTINE_EC2)
        if 'UnauthorizedAccess:IAMUser' in finding_type:
            actions.append(RemediationAction.REVOKE_IAM_KEYS)
    
    elif source == 'aws.cloudtrail':
        event_name = detail.get('detail', {}).get('eventName', '')
        if event_name == 'StopLogging':
            actions.append(RemediationAction.ENABLE_CLOUDTRAIL)
    
    return actions

def execute_remediation(action, detail):
    """Execute a specific remediation action."""
    
    if action == RemediationAction.BLOCK_S3_PUBLIC:
        bucket_name = detail.get('resourceId')
        return block_s3_public_access(bucket_name)
    
    elif action == RemediationAction.QUARANTINE_EC2:
        resource = detail.get('resource', {})
        instance_id = resource.get('instanceDetails', {}).get('instanceId')
        return quarantine_ec2_instance(instance_id)
    
    elif action == RemediationAction.REVOKE_IAM_KEYS:
        resource = detail.get('resource', {})
        user_name = resource.get('accessKeyDetails', {}).get('userName')
        return revoke_iam_access_keys(user_name)
    
    elif action == RemediationAction.ENABLE_CLOUDTRAIL:
        trail_arn = detail.get('detail', {}).get('requestParameters', {}).get('name')
        return re_enable_cloudtrail(trail_arn)

def block_s3_public_access(bucket_name):
    s3 = boto3.client('s3')
    s3.put_public_access_block(
        Bucket=bucket_name,
        PublicAccessBlockConfiguration={
            'BlockPublicAcls': True, 'IgnorePublicAcls': True,
            'BlockPublicPolicy': True, 'RestrictPublicBuckets': True
        }
    )
    return f'Blocked public access on {bucket_name}'

def quarantine_ec2_instance(instance_id):
    ec2 = boto3.client('ec2')
    ec2.modify_instance_attribute(
        InstanceId=instance_id,
        Groups=['sg-quarantine000000']
    )
    return f'Quarantined instance {instance_id}'

def revoke_iam_access_keys(user_name):
    iam = boto3.client('iam')
    keys = iam.list_access_keys(UserName=user_name)['AccessKeyMetadata']
    for key in keys:
        iam.update_access_key(
            UserName=user_name, AccessKeyId=key['AccessKeyId'], Status='Inactive'
        )
    return f'Revoked {len(keys)} keys for {user_name}'

def re_enable_cloudtrail(trail_arn):
    ct = boto3.client('cloudtrail')
    ct.start_logging(Name=trail_arn)
    return f'Re-enabled CloudTrail logging: {trail_arn}'
```

### EventBridge Rules for Auto-Remediation

```yaml
RemediationFunction:
  Type: AWS::Lambda::Function
  Properties:
    FunctionName: auto-remediation
    Runtime: python3.12
    Handler: index.handler
    Code:
      ZipFile: |
        # (Lambda code as above)

# Multiple event sources → single remediation Lambda
S3ComplianceRule:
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
          - prefix: s3-
    Targets:
      - Id: RemediationFunction
        Arn: !GetAtt RemediationFunction.Arn

SecurityFindingRule:
  Type: AWS::Events::Rule
  Properties:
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
    Targets:
      - Id: RemediationFunction
        Arn: !GetAtt RemediationFunction.Arn

CloudTrailDisabledRule:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.cloudtrail
      detail-type:
        - AWS API Call via CloudTrail
      detail:
        eventName:
          - StopLogging
          - DeleteTrail
    Targets:
      - Id: RemediationFunction
        Arn: !GetAtt RemediationFunction.Arn
```

---

## 4. DevOps Use Cases

### Use Case: Defense-in-Depth Automation Stack

```
Detection layer → Remediation layer:

GuardDuty (threat detection)
  HIGH finding → immediate isolation (< 2 min)
  MEDIUM finding → notify + ticket

Config (compliance detection)
  NON_COMPLIANT → auto-fix or ticket based on rule

Inspector (vulnerability detection)
  CRITICAL CVE → block deployment, notify team
  HIGH CVE → schedule patching within 7 days

Macie (data detection)
  Credentials in S3 → immediate key revocation
  PII in wrong bucket → quarantine + DPO notification

CloudTrail (activity detection)
  CloudTrail disabled → re-enable immediately
  Root login → page security team immediately

All remediations:
  → Logged in DynamoDB
  → Metrics in CloudWatch (by action type, success/failure)
  → Monthly report: N incidents auto-resolved vs. manual
```

---

## 5. Integration Points

| Service | Role |
|---------|------|
| **EventBridge** | Routes detection events to remediation functions |
| **Lambda** | Custom remediation logic |
| **SSM Automation** | Pre-built and custom remediation documents |
| **Step Functions** | Complex multi-step workflows |
| **Config** | Built-in auto-remediation with SSM docs |
| **CloudWatch** | Metrics on remediation success/failure |
| **DynamoDB** | Audit log of remediation actions |

---

## 6. Exam Traps & Tips

### Trap 1: Config Remediation vs. EventBridge Remediation
- Config auto-remediation: built-in, triggered by Config evaluation, uses SSM
- EventBridge remediation: more flexible, supports any event source, uses Lambda/SSM/Step Functions
- Use Config remediation for simple AWS resource compliance (S3, EC2)
- Use EventBridge for security findings (GuardDuty, Macie) and custom logic

### Trap 2: Remediation Must Be Idempotent
- Multiple identical events may trigger remediation multiple times
- Design functions to check current state before acting
- Use conditional API calls: check if already compliant before fixing

### Trap 3: Remediation IAM Permissions
- Lambda/SSM execution role must have permissions for remediation actions
- Principle of least privilege: grant only what each remediation needs
- Config remediation role: `ssm.amazonaws.com` trust + specific resource permissions

---

## 7. Practice Questions

**Q1.** CloudTrail logging is disabled in a production account. The security policy requires CloudTrail to be re-enabled within 5 minutes. What architecture achieves this?

A) AWS Config rule with 1-hour periodic evaluation and auto-remediation  
B) EventBridge rule matching CloudTrail `StopLogging`/`DeleteTrail` API calls (via CloudTrail itself), triggering a Lambda that re-enables logging and alerts security  
C) GuardDuty detects CloudTrail changes and triggers remediation  
D) CloudWatch Alarm on CloudTrail metrics triggers SNS notification

**Answer: B**  
*Explanation:* CloudTrail events for `StopLogging` and `DeleteTrail` appear on EventBridge as AWS API call events within minutes. An EventBridge rule matches these events and triggers a Lambda function that calls `cloudtrail:StartLogging` to re-enable it. Config periodic evaluation (option A) would take up to 24 hours — far too slow for the 5-minute requirement.

---

**Q2.** A company wants to automatically disable any IAM access key that is older than 90 days. This must happen daily. What is the most appropriate architecture?

A) EventBridge Scheduler → Lambda → scan IAM access keys, deactivate keys older than 90 days  
B) Config rule `IAM_ACCESS_KEY_ROTATED` with auto-remediation  
C) GuardDuty finding → Lambda for old key cleanup  
D) CloudTrail metric filter for access key creation → alarm → Lambda

**Answer: A**  
*Explanation:* EventBridge Scheduler can run a Lambda daily (e.g., `rate(1 day)`). The Lambda calls `iam:ListAccessKeys` and `iam:GetAccessKeyLastUsed` to find keys older than 90 days, then `iam:UpdateAccessKey` to deactivate them. Option B (`IAM_ACCESS_KEY_ROTATED`) checks if keys haven't been rotated but doesn't automatically deactivate them — it creates compliance findings. Scheduled Lambda is the most direct approach.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **Detect → Decide → Remediate** is the core pattern
- Config auto-remediation: direct SSM Automation integration, no EventBridge needed
- EventBridge + Lambda: most flexible, handles any event source
- Step Functions: complex workflows with parallel steps, error handling, waits
- **Idempotency**: always check current state before applying remediation
- Remediation IAM roles: trust the invoking service (ssm.amazonaws.com, lambda.amazonaws.com)

### Remediation Source → Target Reference

| Detection Source | Target Service | Pattern |
|-----------------|----------------|---------|
| Config NON_COMPLIANT | SSM Automation | Config built-in |
| GuardDuty finding | Lambda / SSM | EventBridge |
| CloudTrail API call | Lambda | EventBridge |
| CloudWatch Alarm | SSM / Lambda | Alarm action |
| Macie finding | Lambda | EventBridge |
| Health event | SSM / Lambda | EventBridge |
