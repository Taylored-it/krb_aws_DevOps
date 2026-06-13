# 29 - CloudWatch Logs and Insights

## 1. Overview

CloudWatch Logs is the centralized log management service in AWS. For DOP-C02, understand log ingestion from all sources, structured querying with Logs Insights, metric extraction from logs, log retention management, and cross-account log aggregation patterns.

**Core components:**
- **Log Groups** — Logical containers for log streams (per application/service)
- **Log Streams** — Ordered sequence of log events (per instance/container/function)
- **Metric Filters** — Extract metrics from log patterns
- **Subscription Filters** — Stream logs to Lambda, Kinesis, Kinesis Firehose
- **CloudWatch Logs Insights** — Interactive query language for log analysis
- **Log Anomaly Detection** — ML-based pattern analysis

---

## 2. Deep Dive

### Log Ingestion Sources

```
Sources → CloudWatch Logs:

EC2 Instances:         CloudWatch Agent (file-based collection)
Lambda:                Automatic (each invocation logged to /aws/lambda/<name>)
ECS/Fargate:           awslogs log driver or FireLens
EKS:                   Fluent Bit DaemonSet → CloudWatch
API Gateway:           Access logs + execution logs
CodeBuild:             Build logs (/aws/codebuild/<project>)
VPC Flow Logs:         Network traffic metadata
CloudTrail:            API call logs
Route 53:              DNS query logs
RDS:                   Database error, slow query, general logs
```

### Log Group Configuration

```yaml
MyLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: /myapp/production/application
    RetentionInDays: 30        # 1, 3, 5, 7, 14, 30, 60, 90, 120, 150, 180, 365, 400, 545, 731, 1096, 1827, 3653
    KmsKeyId: !GetAtt LogEncryptionKey.Arn
    Tags:
      - Key: Environment
        Value: production
```

> **Exam trap:** Default log retention is **Never expire** (infinite). Always set retention to control costs. Logs are not automatically deleted unless you configure retention.

### Metric Filters

Extract numeric data from log patterns to create CloudWatch metrics:

```yaml
# Count ERROR occurrences in application logs
ErrorMetricFilter:
  Type: AWS::Logs::MetricFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: '[timestamp, level="ERROR", ...]'
    MetricTransformations:
      - MetricName: ApplicationErrors
        MetricNamespace: MyApp/Production
        MetricValue: "1"          # Count each ERROR as 1
        DefaultValue: 0           # When no match in period, use 0

# Extract numeric value from log
LatencyMetricFilter:
  Type: AWS::Logs::MetricFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: '[timestamp, level, message, latency_ms]'
    MetricTransformations:
      - MetricName: RequestLatency
        MetricNamespace: MyApp/Production
        MetricValue: "$latency_ms"  # Extract the numeric field value
        Unit: Milliseconds
```

**Filter pattern syntax:**
```
Simple string match:    ERROR
AND matching:           ERROR Exception
OR matching:            ?ERROR ?WARN
NOT matching:           -DEBUG
JSON field match:       { $.level = "ERROR" }
JSON numeric filter:    { $.statusCode = 500 }
JSON range:             { $.latency > 1000 }
Space-delimited:        [timestamp, level="ERROR", message]
```

### Subscription Filters

Stream logs to downstream services for real-time processing:

```yaml
# Stream to Lambda for real-time processing
LambdaSubscription:
  Type: AWS::Logs::SubscriptionFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: ERROR
    DestinationArn: !GetAtt ProcessorFunction.Arn

# Stream to Kinesis Firehose for S3 archival
FirehoseSubscription:
  Type: AWS::Logs::SubscriptionFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: ''       # Empty = all logs
    DestinationArn: !GetAtt DeliveryStream.Arn
    RoleArn: !GetAtt LogsToFirehoseRole.Arn

# Cross-account: stream to Kinesis in central account
CrossAccountSubscription:
  Type: AWS::Logs::SubscriptionFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: ''
    DestinationArn: arn:aws:logs:us-east-1:CENTRAL_ACCOUNT:destination:central-kinesis
```

> **Exam trap:** Log group subscription filter limit is **2 per log group** (1 if using Logs Insights live tail). Plan accordingly in cross-account architectures.

### CloudWatch Logs Insights Queries

Insights provides a SQL-like query language for log analysis:

```sql
-- Find top 10 slowest Lambda invocations
fields @timestamp, @duration, @requestId
| filter @type = "REPORT"
| sort @duration desc
| limit 10

-- Count errors by error type
fields @message
| filter @message like /ERROR/
| parse @message "ERROR: *" as errorType
| stats count(*) as errorCount by errorType
| sort errorCount desc

-- Analyze API latency percentiles
fields @timestamp, @duration
| filter @type = "REPORT"
| stats avg(@duration), pct(@duration, 50), pct(@duration, 95), pct(@duration, 99) by bin(5m)

-- Find memory-related Lambda issues
fields @timestamp, @maxMemoryUsed, @memorySize, @requestId
| filter @type = "REPORT"
| filter @maxMemoryUsed / @memorySize * 100 > 90
| sort @timestamp desc

-- Count 4xx and 5xx by path (API Gateway logs)
fields @timestamp, status, resourcePath
| filter status >= 400
| stats count(*) as requestCount by status, resourcePath
| sort requestCount desc
```

**Insights query syntax:**
```
fields     — Select specific fields (parsed automatically from JSON)
filter     — Where clause
parse      — Extract values using patterns
stats      — Aggregate functions: count, sum, avg, min, max, pct
sort       — Order results
limit      — Cap result count
dedup      — Deduplicate by field
display    — Select output columns
```

### Log Anomaly Detection

```yaml
LogAnomalyDetector:
  Type: AWS::Logs::LogAnomalyDetector
  Properties:
    LogGroupArnList:
      - !GetAtt AppLogGroup.Arn
    DetectorName: app-anomaly-detector
    EvaluationFrequency: TEN_MIN
    FilterPattern: ''       # Monitor all patterns
    AnomalyVisibilityTime: 7  # days
```

---

## 3. Configuration & Code Examples

### Lambda Function Structured Logging

```python
import json
import logging
import time

# Configure structured JSON logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def handler(event, context):
    start_time = time.time()
    
    try:
        result = process_event(event)
        
        logger.info(json.dumps({
            "event": "processing_complete",
            "request_id": context.aws_request_id,
            "input_type": event.get('type'),
            "items_processed": result['count'],
            "duration_ms": int((time.time() - start_time) * 1000),
            "status": "success"
        }))
        
        return result
        
    except Exception as e:
        logger.error(json.dumps({
            "event": "processing_failed",
            "request_id": context.aws_request_id,
            "error_type": type(e).__name__,
            "error_message": str(e),
            "duration_ms": int((time.time() - start_time) * 1000),
            "status": "error"
        }))
        raise
```

### CloudFormation: Log Aggregation Architecture

```yaml
# Application stack: configure log forwarding
AppLogGroup:
  Type: AWS::Logs::LogGroup
  Properties:
    LogGroupName: !Sub '/myapp/${EnvironmentName}/application'
    RetentionInDays: 14

# Metric filter for error counting
ErrorFilter:
  Type: AWS::Logs::MetricFilter
  Properties:
    LogGroupName: !Ref AppLogGroup
    FilterPattern: '{ $.status = "error" }'
    MetricTransformations:
      - MetricName: ApplicationErrors
        MetricNamespace: !Sub 'MyApp/${EnvironmentName}'
        MetricValue: "1"
        DefaultValue: 0

# Alarm on error count
ErrorAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub '${EnvironmentName}-application-errors'
    MetricName: ApplicationErrors
    Namespace: !Sub 'MyApp/${EnvironmentName}'
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    DatapointsToAlarm: 1
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    TreatMissingData: notBreaching
    AlarmActions:
      - !Ref AlertTopic

# Stream ALL logs to Kinesis Firehose for S3 archival
LogsToFirehoseRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: !Sub 'logs.${AWS::Region}.amazonaws.com'
          Action: sts:AssumeRole
    Policies:
      - PolicyName: PutToFirehose
        PolicyDocument:
          Statement:
            - Effect: Allow
              Action: firehose:PutRecord
              Resource: !GetAtt LogArchiveStream.Arn

ArchivalSubscription:
  Type: AWS::Logs::SubscriptionFilter
  Properties:
    LogGroupName: !Ref AppLogGroup
    FilterPattern: ''
    DestinationArn: !GetAtt LogArchiveStream.Arn
    RoleArn: !GetAtt LogsToFirehoseRole.Arn
```

### Cross-Account Log Centralization

```python
# In Central Logging Account: Create destination
import boto3

logs = boto3.client('logs', region_name='us-east-1')

# Create Kinesis stream in central account
kinesis = boto3.client('kinesis')
kinesis.create_stream(StreamName='central-log-stream', ShardCount=2)

stream_arn = f"arn:aws:kinesis:us-east-1:{CENTRAL_ACCOUNT}:stream/central-log-stream"
role_arn = f"arn:aws:iam::{CENTRAL_ACCOUNT}:role/CWLogsToKinesisRole"

# Create destination in central account
logs.put_destination(
    destinationName='central-kinesis',
    targetArn=stream_arn,
    roleArn=role_arn
)

# Set destination policy to allow source accounts
destination_policy = json.dumps({
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Principal": {
            "AWS": [
                f"arn:aws:iam::{SOURCE_ACCOUNT_1}:root",
                f"arn:aws:iam::{SOURCE_ACCOUNT_2}:root"
            ]
        },
        "Action": "logs:PutSubscriptionFilter",
        "Resource": f"arn:aws:logs:us-east-1:{CENTRAL_ACCOUNT}:destination:central-kinesis"
    }]
})

logs.put_destination_policy(
    destinationName='central-kinesis',
    accessPolicy=destination_policy
)
```

### ECS Fargate Logging with FireLens

```json
// Task definition with FireLens log router
{
  "containerDefinitions": [
    {
      "name": "app",
      "image": "myapp:latest",
      "logConfiguration": {
        "logDriver": "awsfirelens",
        "options": {
          "Name": "cloudwatch",
          "region": "us-east-1",
          "log_group_name": "/ecs/myapp",
          "log_stream_prefix": "app/"
        }
      }
    },
    {
      "name": "log_router",
      "image": "public.ecr.aws/aws-observability/aws-for-fluent-bit:stable",
      "essential": true,
      "firelensConfiguration": {
        "type": "fluentbit",
        "options": {
          "enable-ecs-log-metadata": "true"
        }
      }
    }
  ]
}
```

---

## 4. DevOps Use Cases

### Use Case 1: Real-Time Error Detection and Response

```
Application logs ERROR → CloudWatch Logs
  ↓
Metric Filter: count errors → CloudWatch Metric
  ↓
CloudWatch Alarm: errors > 10 in 5 min
  ↓
SNS → Lambda → PagerDuty incident
              → Slack alert with log snippet
              → Create SSM OpsCenter item
```

### Use Case 2: Security Event Detection

```
CloudTrail → CloudWatch Logs
  ↓
Metric Filters:
  - Root account login: { $.userIdentity.type = "Root" && $.eventName = "ConsoleLogin" }
  - Unauthorized API calls: { $.errorCode = "UnauthorizedAccess" || $.errorCode = "AccessDenied" }
  - Security group changes: { $.eventName = "AuthorizeSecurityGroupIngress" }
  ↓
CloudWatch Alarms → SNS → Security team + automated response
```

### Use Case 3: Log-Based Performance Analysis

```
Logs Insights scheduled query (via Lambda + EventBridge):
  SELECT bin(5m), avg(duration_ms), pct(duration_ms, 99)
  FROM /myapp/production/application
  WHERE event = 'api_call'
  GROUP BY endpoint

Results → stored as custom CloudWatch metrics
  → Dashboard shows latency trends over time
  → Alarm if p99 > SLA threshold
```

---

## 5. Integration Points

| Service | CloudWatch Logs Integration |
|---------|----------------------------|
| **Lambda** | Automatic log group `/aws/lambda/<name>` per function |
| **ECS** | `awslogs` driver or FireLens (Fluent Bit) |
| **EC2** | CloudWatch Agent for file-based log collection |
| **API Gateway** | Access logs + execution logs to custom log group |
| **CloudTrail** | Trail delivery to CloudWatch Logs for metric filters |
| **Kinesis Firehose** | Log archival to S3 via subscription filter |
| **Lambda** | Subscription filter for real-time processing |
| **OpenSearch** | Log Firehose → OpenSearch for search and visualization |
| **Athena** | Query S3-archived logs with SQL |

---

## 6. Exam Traps & Tips

### Trap 1: Default Retention = Never Expire
- By default, CloudWatch Logs retains data forever
- This costs money! Always set `RetentionInDays` on log groups
- For compliance: set retention to match your policy (30, 90, 365 days)

### Trap 2: Subscription Filter Limit
- Max **2 subscription filters** per log group
- One often used for Lambda (real-time), one for Kinesis (archival)
- Plan architecture around this limit

### Trap 3: Metric Filter on Existing Logs
- Metric filters only process NEW log events after the filter is created
- Historical logs are NOT processed retroactively
- Use Logs Insights for querying historical data

### Trap 4: Insights Query Scope
- Queries run against specific log groups (not all logs)
- Can query up to 50 log groups simultaneously
- Cross-account queries require cross-account observability setup

### Trap 5: VPC Flow Logs Format
- VPC Flow Logs use a specific format — not JSON by default
- Custom format available: select fields you need
- Insights parses `@message` field; for custom format, use `parse` statement

### Trap 6: CloudTrail + CloudWatch Logs
- CloudTrail writes API calls to S3 by default (not CW Logs)
- To enable metric filters on CloudTrail: explicitly configure Trail to deliver to CloudWatch Logs
- CloudTrail + CW Logs = real-time security monitoring capability

---

## 7. Practice Questions

**Q1.** A security team wants to receive an alert within 5 minutes whenever anyone uses the root AWS account to log into the console. What is the most efficient architecture?

A) Configure a CloudWatch Events rule to match root login events from IAM  
B) Enable CloudTrail, deliver logs to CloudWatch Logs, create a Metric Filter matching root console login, create an alarm triggering SNS  
C) Set up a Lambda function that polls the IAM API every minute for root logins  
D) Configure GuardDuty to alert on root account usage

**Answer: B**  
*Explanation:* The standard pattern is: CloudTrail → CloudWatch Logs → Metric Filter (matching `$.userIdentity.type = "Root"` AND `$.eventName = "ConsoleLogin"`) → CloudWatch Alarm → SNS. This provides near-real-time alerting. GuardDuty also detects root logins (option D) but isn't specifically for this use case as efficiently as the direct CW Logs approach.

---

**Q2.** A team uses CloudWatch Logs Insights to query Lambda function logs. They want to find all requests where execution time exceeded 5 seconds in the last hour. Which query achieves this?

A) `SELECT * FROM LambdaLogs WHERE duration > 5000`  
B) `fields @timestamp, @duration, @requestId | filter @type = "REPORT" | filter @duration > 5000 | sort @timestamp desc`  
C) `filter duration > 5000 | display @requestId`  
D) `search "REPORT" | where duration > 5000`

**Answer: B**  
*Explanation:* CloudWatch Logs Insights uses its own query syntax with fields, filter, stats, sort, and limit commands. Lambda REPORT lines contain `@duration` (in ms), `@requestId`, and `@type = "REPORT"`. The query filters for REPORT lines, then applies the duration filter. The `fields` command selects display columns.

---

**Q3.** A company wants to centralize logs from 10 AWS accounts into a single security account for compliance analysis. What architecture achieves this at scale?

A) Deploy CloudWatch Agents in each account that push directly to the security account  
B) Create CloudWatch Logs subscription filters in each account targeting a Kinesis stream in the security account; set destination policy to allow source accounts  
C) Use AWS Config to aggregate logs from all accounts  
D) Create an S3 bucket in the security account and configure all accounts to write logs there

**Answer: B**  
*Explanation:* CloudWatch Logs cross-account log aggregation uses subscription filters in source accounts pointing to a CloudWatch Logs destination in the central account. The destination wraps a Kinesis stream. A destination access policy (using `put_destination_policy`) grants source accounts permission to send logs. This is the AWS-recommended pattern for multi-account log centralization.

---

**Q4.** After creating a Metric Filter on a log group to count application errors, a team notices the metric shows 0 even though errors occurred before the filter was created. What is the cause?

A) The Metric Filter requires CloudTrail to be enabled  
B) Metric Filters only apply to log events ingested after the filter was created  
C) The filter pattern syntax is incorrect  
D) CloudWatch Metrics have a 15-minute delay for Metric Filters

**Answer: B**  
*Explanation:* CloudWatch Logs Metric Filters process new log events as they arrive after filter creation. Historical log events that were already in the log group are not retroactively scanned. To analyze historical data, use CloudWatch Logs Insights queries.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Default log retention = **Never expire** — always set `RetentionInDays`
- Max **2 subscription filters** per log group
- Metric filters process only **new log events** — no retroactive processing
- CloudTrail does NOT automatically deliver to CloudWatch Logs — must configure explicitly
- CloudWatch Agent required for EC2 memory/disk/file logs
- Logs Insights can query up to 50 log groups simultaneously
- Subscription filter targets: Lambda (real-time), Kinesis/Firehose (streaming), cross-account

### Log Group → Metric Pipeline

```
Application logs ERROR
  → CloudWatch Logs (log group)
  → Metric Filter: count matches
  → CloudWatch Metric (custom namespace)
  → CloudWatch Alarm
  → SNS → Response action
```

### Query Reference

| Goal | Insights Command |
|------|-----------------|
| Select fields | `fields @timestamp, @message` |
| Filter events | `filter level = "ERROR"` |
| Extract patterns | `parse @message "ERROR: *" as errorType` |
| Aggregate | `stats count(*) by errorType` |
| Time buckets | `stats count(*) by bin(5m)` |
| Percentiles | `stats pct(@duration, 99)` |
