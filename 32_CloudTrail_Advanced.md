# 32 - CloudTrail Advanced

## 1. Overview

AWS CloudTrail records API calls made to AWS services, providing an audit trail of who did what, when, and from where. For DOP-C02, CloudTrail is critical for security auditing, compliance, incident investigation, and triggering automated responses to API-level events.

**Core capabilities:**
- Records all management API calls (control plane)
- Optional: data events (S3 object-level, Lambda invocations, DynamoDB item-level)
- Multi-region and multi-account trails
- CloudTrail Lake for SQL-based analysis
- Integration with CloudWatch Logs for real-time alerting
- Integrity validation for tamper detection

---

## 2. Deep Dive

### Event Types

```
Management Events (default, always on):
  - Control plane operations: CreateBucket, RunInstances, CreateUser, etc.
  - Read-only: ListBuckets, DescribeInstances (enabled by default)
  - Write-only: CreateBucket, DeleteBucket
  - Free for first trail per region

Data Events (opt-in, additional cost):
  - S3: GetObject, PutObject, DeleteObject (per-object level)
  - Lambda: InvokeFunction
  - DynamoDB: GetItem, PutItem, DeleteItem
  - High volume! Use selectors to filter specific buckets/functions

Insights Events (opt-in):
  - Detects unusual API call rates or error rates
  - Example: sudden spike in TerminateInstances calls
  - Writes to trail like other events
```

### Trail Configuration

```
Single-region trail:
  - Captures events in one region only
  - Use case: compliance requirement for specific region

Multi-region trail (recommended):
  - Captures events from ALL regions
  - Required for complete audit coverage
  - Delivers to single S3 bucket

Organization trail:
  - Applies to ALL accounts in AWS Organization
  - Management account creates; member accounts read-only
  - Cannot be modified or deleted by member accounts
```

### CloudTrail Log File Structure

```json
{
  "Records": [
    {
      "eventVersion": "1.08",
      "userIdentity": {
        "type": "IAMUser",
        "principalId": "AIDIODR4TAW7CSEXAMPLE",
        "arn": "arn:aws:iam::123456789012:user/Alice",
        "accountId": "123456789012",
        "userName": "Alice"
      },
      "eventTime": "2024-01-15T22:12:43Z",
      "eventSource": "ec2.amazonaws.com",
      "eventName": "RunInstances",
      "awsRegion": "us-east-1",
      "sourceIPAddress": "203.0.113.1",
      "userAgent": "aws-cli/2.0.0",
      "requestParameters": {
        "instanceType": "t3.medium",
        "imageId": "ami-12345678"
      },
      "responseElements": {
        "instancesSet": {
          "items": [{"instanceId": "i-1234567890abcdef0"}]
        }
      },
      "errorCode": null,
      "errorMessage": null,
      "readOnly": false,
      "eventType": "AwsApiCall",
      "managementEvent": true,
      "recipientAccountId": "123456789012"
    }
  ]
}
```

**Key fields for security analysis:**
- `userIdentity.type` — IAMUser, AssumedRole, Root, AWSService, AWSAccount
- `errorCode` — `AccessDenied`, `UnauthorizedAccess` = security alerts
- `sourceIPAddress` — Unusual IP = potential compromise
- `userAgent` — `signin.amazonaws.com` = console; `aws-cli` = CLI; unusual = potential automation

### CloudTrail + CloudWatch Logs for Real-Time Alerting

```
Flow:
CloudTrail Trail → CloudWatch Logs Log Group
                     → Metric Filters
                       → CloudWatch Alarms
                         → SNS → Alert/Automated Response

Common metric filters:
1. Root login:         { $.userIdentity.type = "Root" && $.eventName = "ConsoleLogin" }
2. Unauthorized:       { $.errorCode = "UnauthorizedAccess" || $.errorCode = "AccessDenied" }
3. Delete MFA:         { $.eventName = "DeleteVirtualMFADevice" }
4. Disable CloudTrail: { $.eventName = "StopLogging" }
5. Security group:     { $.eventName = "AuthorizeSecurityGroupIngress" }
6. Large EC2 launch:   { $.eventName = "RunInstances" && $.requestParameters.instanceType = "p4d.*" }
7. IAM policy change:  { $.eventSource = "iam.amazonaws.com" && ($.eventName = "PutUserPolicy" || $.eventName = "AttachUserPolicy") }
```

### CloudTrail Insights

```
CloudTrail Insights monitors:
  - Unusual API call volume (write management events)
  - Unusual error rates for API calls

When anomaly detected:
  - Insights event written to trail
  - Visible in CloudTrail console
  - Can trigger EventBridge rules

Example anomaly: Normally 5 TerminateInstances/hour,
  suddenly 50 in 10 minutes → Insights event fires
```

### CloudTrail Lake

```
CloudTrail Lake = Managed data lake for CloudTrail events:
  - SQL-based queries using AWS Athena-compatible engine
  - No S3 setup required (managed internally)
  - Retention: 7 years configurable
  - Query across accounts and regions
  - Faster than querying S3 + Athena

Example query:
  SELECT eventTime, userIdentity.userName, eventName, awsRegion
  FROM $EDS_ID
  WHERE eventName = 'DeleteBucket'
  AND eventTime > '2024-01-01 00:00:00'
  ORDER BY eventTime DESC
  LIMIT 100
```

### Log File Integrity Validation

```
CloudTrail creates digest files hourly:
  - SHA-256 hash of each log file delivered in that hour
  - Digest file signed with RSA private key (AWS managed)
  - Digest files chain together (each references previous digest hash)

Validation:
  aws cloudtrail validate-logs \
    --trail-arn arn:aws:cloudtrail:us-east-1:123456789012:trail/my-trail \
    --start-time 2024-01-01T00:00:00Z \
    --end-time 2024-01-02T00:00:00Z

Detects:
  - Modified log files
  - Deleted log files
  - Forged log files
```

---

## 3. Configuration & Code Examples

### CloudFormation: Organization Trail with S3 and CloudWatch Logs

```yaml
# S3 bucket for CloudTrail logs
CloudTrailBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: !Sub 'org-cloudtrail-logs-${AWS::AccountId}'
    BucketEncryption:
      ServerSideEncryptionConfiguration:
        - ServerSideEncryptionByDefault:
            SSEAlgorithm: aws:kms
            KMSMasterKeyID: !Ref CloudTrailKMSKey
    VersioningConfiguration:
      Status: Enabled
    LifecycleConfiguration:
      Rules:
        - Id: TransitionToGlacier
          Status: Enabled
          Transitions:
            - TransitionInDays: 90
              StorageClass: GLACIER
          ExpirationInDays: 365

CloudTrailBucketPolicy:
  Type: AWS::S3::BucketPolicy
  Properties:
    Bucket: !Ref CloudTrailBucket
    PolicyDocument:
      Statement:
        - Sid: AWSCloudTrailAclCheck
          Effect: Allow
          Principal:
            Service: cloudtrail.amazonaws.com
          Action: s3:GetBucketAcl
          Resource: !GetAtt CloudTrailBucket.Arn
        - Sid: AWSCloudTrailWrite
          Effect: Allow
          Principal:
            Service: cloudtrail.amazonaws.com
          Action: s3:PutObject
          Resource: !Sub '${CloudTrailBucket.Arn}/AWSLogs/*'
          Condition:
            StringEquals:
              s3:x-amz-acl: bucket-owner-full-control

# CloudWatch Logs group for real-time analysis
CloudTrailLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: /aws/cloudtrail/organization
    RetentionInDays: 90

CloudTrailLogsRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: cloudtrail.amazonaws.com
          Action: sts:AssumeRole
    Policies:
      - PolicyName: CloudTrailLogsPolicy
        PolicyDocument:
          Statement:
            - Effect: Allow
              Action:
                - logs:CreateLogStream
                - logs:PutLogEvents
              Resource: !GetAtt CloudTrailLogGroup.Arn

# Organization Trail
OrganizationTrail:
  Type: AWS::CloudTrail::Trail
  DependsOn: CloudTrailBucketPolicy
  Properties:
    TrailName: organization-trail
    S3BucketName: !Ref CloudTrailBucket
    IsLogging: true
    IsMultiRegionTrail: true
    IncludeGlobalServiceEvents: true  # IAM, STS events from us-east-1
    IsOrganizationTrail: true         # Covers all Organization accounts
    EnableLogFileValidation: true     # Integrity validation
    CloudWatchLogsLogGroupArn: !GetAtt CloudTrailLogGroup.Arn
    CloudWatchLogsRoleArn: !GetAtt CloudTrailLogsRole.Arn
    EventSelectors:
      - ReadWriteType: All            # Both read and write events
        IncludeManagementEvents: true
        DataResources:
          - Type: AWS::S3::Object
            Values:
              - arn:aws:s3:::sensitive-bucket-name/  # Data events for sensitive bucket
```

### Security Monitoring Metric Filters

```yaml
# Alert on root account login
RootLoginFilter:
  Type: AWS::Logs::MetricFilter
  Properties:
    LogGroupName: /aws/cloudtrail/organization
    FilterPattern: >-
      { ($.userIdentity.type = "Root") &&
        ($.userIdentity.invokedBy NOT EXISTS) &&
        ($.eventType != "AwsServiceEvent") }
    MetricTransformations:
      - MetricName: RootAccountLogin
        MetricNamespace: CloudTrailMetrics
        MetricValue: "1"

RootLoginAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: root-account-login-detected
    MetricName: RootAccountLogin
    Namespace: CloudTrailMetrics
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 1
    Threshold: 0
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SecurityAlertTopic

# Alert on CloudTrail disabled
CloudTrailDisabledFilter:
  Type: AWS::Logs::MetricFilter
  Properties:
    LogGroupName: /aws/cloudtrail/organization
    FilterPattern: >-
      { ($.eventName = StopLogging) || 
        ($.eventName = DeleteTrail) ||
        ($.eventName = UpdateTrail) }
    MetricTransformations:
      - MetricName: CloudTrailModified
        MetricNamespace: CloudTrailMetrics
        MetricValue: "1"
```

### Automated Response to Security Events

```python
import boto3
import json

def handler(event, context):
    """Respond to CloudTrail events via SNS → Lambda."""
    
    # Parse SNS message
    sns_message = json.loads(event['Records'][0]['Sns']['Message'])
    alarm_name = sns_message['AlarmName']
    
    if alarm_name == 'root-account-login-detected':
        handle_root_login()
    elif alarm_name == 'cloudtrail-disabled':
        re_enable_cloudtrail()

def handle_root_login():
    """Notify security team and create incident."""
    sns = boto3.client('sns')
    ssm = boto3.client('ssm')
    
    # Create SSM OpsItem
    ssm.create_ops_item(
        Title='Root Account Login Detected',
        Source='security-automation',
        Severity='1',
        Category='Security',
        Description='Root account was used to login to the AWS console. Investigate immediately.',
        Notifications=[{'Arn': 'arn:aws:sns:us-east-1:123456789012:security-alerts'}]
    )

def re_enable_cloudtrail():
    """Re-enable CloudTrail if it was disabled."""
    ct = boto3.client('cloudtrail')
    
    # Re-start logging
    ct.start_logging(
        Name='arn:aws:cloudtrail:us-east-1:123456789012:trail/organization-trail'
    )
    
    # Alert: someone tried to disable CloudTrail
    sns = boto3.client('sns')
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:security-critical',
        Subject='CRITICAL: CloudTrail Logging Was Disabled',
        Message='CloudTrail logging was disabled and automatically re-enabled. Investigate immediately.'
    )
```

---

## 4. DevOps Use Cases

### Use Case 1: Incident Investigation

```
Security incident: "Who deleted the production database?"

Step 1: CloudTrail console → filter by eventName = DeleteDBInstance
Step 2: Filter by time range (deployment window)
Step 3: Find: IAMUser "ci-pipeline-role" ran DeleteDBInstance at 14:23 UTC
Step 4: Check requestParameters: identifier = "prod-db"
Step 5: Find root cause: CodePipeline stage had wrong environment variable
         pointing to prod instead of staging

Evidence: Complete audit trail with user, time, action, parameters
```

### Use Case 2: Compliance Reporting

```
PCI DSS Requirement: Log all access to cardholder data

CloudTrail Data Events:
  - S3 bucket: pci-cardholder-data/* → track every GetObject, PutObject
  - DynamoDB table: CardholderData → track every GetItem, PutItem, DeleteItem
  - Lambda function: ProcessPayment → track every invocation

CloudTrail Lake:
  - 7-year retention (PCI requirement)
  - SQL queries for compliance reports
  - Evidence for auditors
```

### Use Case 3: Cost Attribution (Who Launched What)

```
Monthly cost spike investigation:

CloudTrail Lake query:
  SELECT eventTime, userIdentity.userName, requestParameters.instanceType,
         responseElements.instancesSet.items[1].instanceId
  FROM cloudtrail_events
  WHERE eventName = 'RunInstances'
  AND eventTime BETWEEN '2024-01-01' AND '2024-02-01'
  AND requestParameters.instanceType LIKE 'p%'  -- GPU instances
  ORDER BY eventTime DESC

Result: Find who launched expensive GPU instances and when
```

---

## 5. Integration Points

| Service | CloudTrail Integration |
|---------|----------------------|
| **S3** | Log delivery target; data events for object-level tracking |
| **CloudWatch Logs** | Real-time streaming for metric filters and alarms |
| **CloudTrail Lake** | SQL-based query engine (no S3 Athena setup needed) |
| **Athena** | SQL queries over S3-stored CloudTrail logs |
| **EventBridge** | CloudTrail events trigger EventBridge rules |
| **SNS** | Trail notifications; alarm actions |
| **KMS** | Log file encryption at rest |
| **Organizations** | Organization trails cover all member accounts |
| **GuardDuty** | Consumes CloudTrail events as a data source |
| **Security Hub** | CloudTrail findings flow to Security Hub |

---

## 6. Exam Traps & Tips

### Trap 1: Management Events vs. Data Events
- Management events = control plane (CreateBucket, RunInstances) — FREE for first trail
- Data events = data plane (S3 GetObject, Lambda Invoke) — ADDITIONAL COST
- Data events generate HIGH VOLUME — use selectors to filter specific resources

### Trap 2: CloudTrail Is NOT Real-Time
- Logs delivered to S3 within ~15 minutes (not instantaneous)
- For real-time alerting: CloudTrail → CloudWatch Logs → Metric Filter → Alarm
- CloudWatch Logs receives events faster than S3 delivery

### Trap 3: Organization Trail Cannot Be Modified by Members
- Only management account (or delegated admin) can modify org trails
- Member accounts see the trail but cannot change it
- Perfect for security: prevents account owners from disabling centralized logging

### Trap 4: Global Service Events Only from us-east-1
- IAM, STS, CloudFront events are global — always recorded in us-east-1
- Multi-region trail with `IncludeGlobalServiceEvents: true` captures them
- Single-region trail in eu-west-1 will NOT capture IAM events

### Trap 5: Log File Validation
- `EnableLogFileValidation: true` creates cryptographically signed digest files
- Detects if log files were tampered with AFTER delivery to S3
- Does NOT prevent log tampering — use S3 bucket with restrictive policies

### Trap 6: Insights vs. Metric Filters
- **CloudTrail Insights** = anomaly detection for API call rates (unusual volume)
- **Metric Filters** = count specific events (root login, specific API calls)
- Both complement each other: Insights for unknown-unknown anomalies, filters for known threats

---

## 7. Practice Questions

**Q1.** A compliance auditor requires evidence that no one has tampered with CloudTrail logs for the past year. How can this be demonstrated?

A) Show that the S3 bucket has versioning enabled  
B) Run `aws cloudtrail validate-logs` which uses cryptographic digest files to verify log integrity  
C) Show that the CloudTrail trail has `IsLogging: true`  
D) Use AWS Config to audit trail configuration

**Answer: B**  
*Explanation:* CloudTrail log file integrity validation creates SHA-256 digest files hourly that are chained together with RSA signatures. Running `aws cloudtrail validate-logs` verifies each log file's hash against the digest file, proving no log files were modified, deleted, or added after CloudTrail delivered them to S3.

---

**Q2.** A company wants to track every time an S3 object in their `sensitive-data` bucket is accessed (read) by any IAM entity. Standard CloudTrail is enabled. What additional configuration is needed?

A) Enable S3 server access logging  
B) Enable CloudTrail data events for the specific S3 bucket with `ReadWriteType: ReadOnly`  
C) Create an S3 event notification to Lambda  
D) Enable CloudTrail Insights on the trail

**Answer: B**  
*Explanation:* Standard CloudTrail records management events (bucket creation, policy changes) but NOT data events (object reads/writes). To track S3 GetObject calls, you must enable CloudTrail data events on the trail with the specific bucket ARN. `ReadWriteType: ReadOnly` captures GetObject without capturing write operations.

---

**Q3.** A team wants to alert within 2 minutes when any IAM policy is attached to a user. They already have CloudTrail enabled delivering to S3. What additional steps enable this alerting?

A) Enable CloudTrail Insights for error rate monitoring  
B) Configure the trail to also deliver to CloudWatch Logs, create a Metric Filter for `AttachUserPolicy` events, set up a CloudWatch Alarm triggering SNS  
C) Create a Lambda function that polls S3 for new CloudTrail logs every 2 minutes  
D) Enable AWS Config with a managed rule for IAM policies

**Answer: B**  
*Explanation:* CloudTrail logs delivered to S3 have ~15-minute delay — too slow for 2-minute alerting. Configuring the trail to also deliver to CloudWatch Logs provides near-real-time event streaming. A Metric Filter matching `eventName = "AttachUserPolicy"` counts occurrences, and a CloudWatch Alarm with a 1-2 minute evaluation period sends SNS alerts within the required timeframe.

---

**Q4.** An AWS Organization has CloudTrail enabled via an Organization Trail in the management account. A security team in a member account wants to disable CloudTrail to hide their activities. What is the outcome?

A) The member account can disable the Organization Trail from their account  
B) The member account cannot delete, modify, or stop logging on an Organization Trail — only the management account or delegated administrator can  
C) The member account can create a new trail that overrides the Organization Trail  
D) The member account needs to submit a support ticket to disable the trail

**Answer: B**  
*Explanation:* Organization Trails are created in the management account and appear as read-only in member accounts. Member accounts cannot stop logging, update configuration, or delete an Organization Trail. This provides a security control ensuring centralized audit logging cannot be disabled by individual account owners.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Management events = FREE (first trail per region); Data events = COST + HIGH VOLUME
- S3 log delivery: ~15 minutes delay; CloudWatch Logs: near real-time
- `IncludeGlobalServiceEvents: true` required to capture IAM/STS in any region trail
- Organization Trails = read-only in member accounts (can't be disabled)
- `EnableLogFileValidation: true` = cryptographic tamper detection
- CloudTrail Insights = anomaly detection for unusual API rates

### Security Monitoring Quick Reference

| Threat | CloudTrail Filter |
|--------|-------------------|
| Root account login | `userIdentity.type = "Root"` AND ConsoleLogin |
| Unauthorized access | `errorCode = "AccessDenied"` |
| CloudTrail disabled | `eventName = "StopLogging"` |
| MFA deleted | `eventName = "DeleteVirtualMFADevice"` |
| Security group opened | `eventName = "AuthorizeSecurityGroupIngress"` |
| Large instance launch | `eventName = "RunInstances"` + GPU instance type |
