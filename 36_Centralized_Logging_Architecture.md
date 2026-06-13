# 36 - Centralized Logging Architecture

## 1. Overview

Centralized logging aggregates logs from multiple accounts, regions, and services into a single location for analysis, compliance, and incident response. For DOP-C02, understand how to architect a multi-account log aggregation pipeline using CloudWatch Logs, Kinesis, and S3.

**Why centralize logs:**
- Single pane of glass for operations
- Cross-account incident investigation
- Compliance: immutable audit trail
- Cost optimization: centralized storage with lifecycle policies
- Security: prevents account owners from deleting their own logs

---

## 2. Deep Dive

### Architecture Patterns

**Pattern 1: CloudWatch Logs → Cross-Account Destination → Kinesis**
```
Account A (app)          Account B (app)          Account C (app)
CloudWatch Logs          CloudWatch Logs          CloudWatch Logs
     ↓                        ↓                        ↓
Subscription Filter      Subscription Filter      Subscription Filter
     ↓                        ↓                        ↓
     └────────────────────────┴────────────────────────┘
                              ↓
              Central Account: Kinesis Data Stream
                              ↓
              Kinesis Firehose → S3 (partitioned by account/date)
                              ↓
              Athena / OpenSearch for analysis
```

**Pattern 2: CloudWatch Logs → Kinesis Firehose (Direct)**
```
CloudWatch Logs → Kinesis Firehose → S3
                              ↓
                         Transform: Lambda (optional)
                              ↓
                         Format: JSON, Parquet
                              ↓
                         Partition: account/region/year/month/day
```

**Pattern 3: Fluent Bit / Fluentd Aggregation**
```
ECS Tasks (Fluent Bit sidecar)
EKS Pods (Fluent Bit DaemonSet)
EC2 (CloudWatch Agent / Fluent Bit)
     ↓
Fluent Bit → Multiple outputs simultaneously:
  → CloudWatch Logs (real-time alerting)
  → Kinesis Firehose (archival to S3)
  → OpenSearch (search and analysis)
```

### S3 Log Organization Structure

```
s3://central-logs-bucket/
├── AWSLogs/
│   └── {accountId}/
│       ├── CloudTrail/
│       │   └── {region}/
│       │       └── {year}/{month}/{day}/
│       ├── VPCFlowLogs/
│       │   └── {region}/{year}/{month}/{day}/
│       └── Config/
│           └── {region}/ConfigHistory/
├── Application/
│   └── {accountId}/
│       └── {application}/
│           └── {year}/{month}/{day}/
└── ECS/
    └── {cluster}/{service}/{year}/{month}/{day}/
```

### Kinesis vs. Kinesis Firehose for Log Streaming

```
Kinesis Data Streams:
  - Real-time, millisecond latency
  - Multiple consumers (Lambda, Kinesis Analytics, custom apps)
  - Shards: manually scale
  - Data retention: 24h default, up to 365 days
  - Use when: multiple consumers, real-time processing required

Kinesis Firehose:
  - Near real-time (60s - 900s buffer)
  - Single destination: S3, Redshift, OpenSearch, Splunk, HTTP
  - Auto-scaling (no shards to manage)
  - Built-in data transformation via Lambda
  - Built-in format conversion (JSON → Parquet/ORC)
  - Use when: batch delivery to storage, no multiple consumers needed

For log centralization: Usually Kinesis Firehose (simpler, auto-scales)
```

### Athena for Log Analysis

```sql
-- Query VPC Flow Logs stored in S3
CREATE EXTERNAL TABLE vpc_flow_logs (
  version INT,
  account STRING,
  interfaceid STRING,
  sourceaddress STRING,
  destinationaddress STRING,
  sourceport INT,
  destinationport INT,
  protocol INT,
  numpackets INT,
  numbytes BIGINT,
  starttime INT,
  endtime INT,
  action STRING,
  logstatus STRING
)
PARTITIONED BY (year STRING, month STRING, day STRING)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ' '
LOCATION 's3://central-logs/VPCFlowLogs/123456789012/us-east-1/'
TBLPROPERTIES ("skip.header.line.count"="1");

-- Find rejected traffic to sensitive port
SELECT sourceaddress, COUNT(*) as attempts
FROM vpc_flow_logs
WHERE destinationport = 22
  AND action = 'REJECT'
  AND year = '2024'
  AND month = '01'
GROUP BY sourceaddress
ORDER BY attempts DESC
LIMIT 20
```

---

## 3. Configuration & Code Examples

### CloudFormation: Central Logging Account Setup

```yaml
# Central Account: Accept logs from all org accounts

CentralLogBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: !Sub 'org-central-logs-${AWS::AccountId}'
    BucketEncryption:
      ServerSideEncryptionConfiguration:
        - ServerSideEncryptionByDefault:
            SSEAlgorithm: aws:kms
            KMSMasterKeyID: !Ref LogKMSKey
    VersioningConfiguration:
      Status: Enabled
    LifecycleConfiguration:
      Rules:
        - Id: TierToGlacier
          Status: Enabled
          Transitions:
            - TransitionInDays: 90
              StorageClass: GLACIER_IR
          ExpirationInDays: 2555    # 7 years

CentralLogBucketPolicy:
  Type: AWS::S3::BucketPolicy
  Properties:
    Bucket: !Ref CentralLogBucket
    PolicyDocument:
      Statement:
        - Sid: AllowCloudTrailWrite
          Effect: Allow
          Principal:
            Service: cloudtrail.amazonaws.com
          Action: s3:PutObject
          Resource: !Sub '${CentralLogBucket.Arn}/AWSLogs/*'
          Condition:
            StringEquals:
              AWS:SourceOrgID: !Ref OrganizationId

# Kinesis Firehose for application log delivery
LogDeliveryStream:
  Type: AWS::KinesisFirehose::DeliveryStream
  Properties:
    DeliveryStreamName: central-app-logs
    DeliveryStreamType: DirectPut
    S3DestinationConfiguration:
      BucketARN: !GetAtt CentralLogBucket.Arn
      RoleARN: !GetAtt FirehoseRole.Arn
      Prefix: 'Application/!{partitionKeyFromQuery:accountId}/!{timestamp:yyyy}/!{timestamp:MM}/!{timestamp:dd}/'
      ErrorOutputPrefix: 'Errors/'
      BufferingHints:
        SizeInMBs: 128
        IntervalInSeconds: 300
      CompressionFormat: GZIP
      ProcessingConfiguration:
        Enabled: true
        Processors:
          - Type: MetadataExtraction
            Parameters:
              - ParameterName: MetadataExtractionQuery
                ParameterValue: '{accountId:.accountId}'
              - ParameterName: JsonParsingEngine
                ParameterValue: JQ-1.6
```

### Source Account: Log Forwarding Setup

```yaml
# Source Account: Forward logs to central account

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
              Action:
                - firehose:PutRecord
                - firehose:PutRecordBatch
              Resource: !Sub 'arn:aws:firehose:${AWS::Region}:CENTRAL_ACCOUNT:deliverystream/central-app-logs'

AppLogForwardingSubscription:
  Type: AWS::Logs::SubscriptionFilter
  Properties:
    LogGroupName: /myapp/production/application
    FilterPattern: ''    # Forward all logs
    DestinationArn: !Sub 'arn:aws:firehose:${AWS::Region}:CENTRAL_ACCOUNT:deliverystream/central-app-logs'
    RoleArn: !GetAtt LogsToFirehoseRole.Arn
```

### ECS Fargate with FireLens to Multiple Destinations

```json
{
  "family": "app-with-centralized-logging",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "myapp:latest",
      "logConfiguration": {
        "logDriver": "awsfirelens",
        "options": {}
      }
    },
    {
      "name": "log_router",
      "image": "public.ecr.aws/aws-observability/aws-for-fluent-bit:stable",
      "essential": true,
      "firelensConfiguration": {
        "type": "fluentbit",
        "options": {
          "enable-ecs-log-metadata": "true",
          "config-file-type": "s3",
          "config-file-value": "arn:aws:s3:::my-config-bucket/fluent-bit.conf"
        }
      }
    }
  ]
}
```

```ini
# fluent-bit.conf: send to CW Logs + Kinesis Firehose
[OUTPUT]
    Name              cloudwatch_logs
    Match             *
    region            us-east-1
    log_group_name    /ecs/myapp
    log_stream_prefix app-
    auto_create_group true

[OUTPUT]
    Name              kinesis_firehose
    Match             *
    region            us-east-1
    delivery_stream   central-app-logs
```

### Athena Table for Application Logs

```sql
-- Create Athena table for centralized JSON application logs
CREATE EXTERNAL TABLE app_logs (
  timestamp STRING,
  level STRING,
  service STRING,
  message STRING,
  requestId STRING,
  userId STRING,
  duration_ms INT
)
PARTITIONED BY (
  accountid STRING,
  year STRING,
  month STRING,
  day STRING
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://org-central-logs/Application/'
TBLPROPERTIES (
  "projection.enabled" = "true",
  "projection.accountid.type" = "enum",
  "projection.accountid.values" = "111111111111,222222222222,333333333333",
  "projection.year.type" = "date",
  "projection.year.format" = "yyyy",
  "projection.year.range" = "2023,NOW",
  "projection.month.type" = "date",
  "projection.month.format" = "MM",
  "projection.month.range" = "01,12",
  "projection.day.type" = "date",
  "projection.day.format" = "dd",
  "projection.day.range" = "01,31",
  "storage.location.template" = "s3://org-central-logs/Application/${accountid}/${year}/${month}/${day}/"
);
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Account Security Investigation

```
Security incident in account 222222222222

Central account investigation:
  1. Athena query on CloudTrail logs:
     SELECT * FROM cloudtrail_logs
     WHERE accountid = '222222222222'
     AND eventtime > '2024-01-15 00:00:00'
     AND errorcodes IS NOT NULL

  2. Cross-account application log query:
     SELECT * FROM app_logs
     WHERE accountid = '222222222222'
     AND level = 'ERROR'
     AND day = '15'

  3. VPC Flow Logs:
     SELECT * FROM vpc_flow_logs
     WHERE accountid = '222222222222'
     AND action = 'REJECT'

All data in one place, no need to assume roles into member accounts
```

### Use Case 2: Cost Allocation by Log Volume

```
Monthly log cost review:
  Athena query on Firehose delivery stats:
  
  SELECT accountid, 
         COUNT(*) as log_records,
         SUM(LENGTH(message)) / 1024 / 1024 as total_mb
  FROM app_logs
  WHERE year = '2024' AND month = '01'
  GROUP BY accountid
  ORDER BY total_mb DESC

Result: Team with excessive logging identified → optimize log levels
```

---

## 5. Integration Points

| Service | Role in Centralized Logging |
|---------|----------------------------|
| **CloudWatch Logs** | Source; subscription filters forward logs |
| **Kinesis Firehose** | Transport; buffers and delivers to S3 |
| **S3** | Storage; partitioned for Athena queries |
| **Athena** | SQL analysis of stored logs |
| **OpenSearch** | Real-time search and dashboards (Kibana-compatible) |
| **Organizations** | S3 bucket policy with SourceOrgID condition |
| **KMS** | Encryption for logs at rest and in transit |
| **Lake Formation** | Fine-grained access control for Athena log queries |

---

## 6. Exam Traps & Tips

### Trap 1: Subscription Filter Limit
- Max 2 subscription filters per log group
- If both slots used: can't add another destination
- Plan which 2 destinations are most important

### Trap 2: Kinesis Firehose Buffering Delay
- Firehose buffers before delivering to S3 (60s–900s)
- Not truly real-time — use Kinesis Data Streams if millisecond latency needed
- For log archival (not real-time alerting), Firehose is the right choice

### Trap 3: S3 Bucket Policy with Organization Condition
- Use `aws:PrincipalOrgID` or `AWS:SourceOrgID` to allow all org accounts
- Without this: must list every account ARN explicitly
- Scales automatically when new accounts join the organization

### Trap 4: CloudWatch Logs Cross-Account Destination vs. Firehose
- Cross-account destination (Kinesis in central account): requires destination policy
- Direct Firehose: each account's CloudWatch Logs forwards to central account's Firehose
- Both work; direct Firehose is simpler but requires IAM role in each source account

---

## 7. Practice Questions

**Q1.** A company has 50 AWS accounts and wants to centralize all CloudTrail logs to a single S3 bucket for compliance analysis. The solution must automatically include any new accounts added to the organization. Which approach is most scalable?

A) Create IAM roles in each account and script S3 log copying nightly  
B) Configure an Organization Trail in the management account that delivers all account logs to a central S3 bucket with `aws:PrincipalOrgID` bucket policy condition  
C) Use Config Aggregator to collect CloudTrail logs from all accounts  
D) Create subscription filters in each account forwarding CloudTrail logs to central CloudWatch Logs

**Answer: B**  
*Explanation:* An Organization Trail is created once in the management account and automatically covers all existing and future member accounts. The S3 bucket policy using `aws:PrincipalOrgID` (or `AWS:SourceOrgID` for service principals) automatically grants access to any account that joins the organization, making it self-managing. New accounts are automatically covered without any configuration change.

---

**Q2.** A team wants to query application logs from 10 AWS accounts using SQL. Logs are stored in S3 partitioned by accountId/year/month/day. Which AWS service enables this SQL-based cross-account log analysis?

A) CloudWatch Logs Insights (cross-account mode)  
B) Amazon Athena with an external table defined on the partitioned S3 path  
C) Amazon Kinesis Data Analytics  
D) AWS Glue interactive sessions

**Answer: B**  
*Explanation:* Amazon Athena runs SQL queries on data stored in S3. By creating an external table with partition projection matching the S3 path structure (accountId/year/month/day), Athena can efficiently query logs across all accounts without scanning the entire bucket. Athena is serverless, pay-per-query, and natively integrates with partitioned S3 data.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Subscription filter limit: **2 per log group** — plan carefully
- Organization Trail = covers all accounts automatically (best for centralization)
- Kinesis Firehose = 60s-900s buffering; not real-time
- Kinesis Data Streams = real-time; use when multiple consumers or low latency needed
- S3 bucket policy with `aws:PrincipalOrgID` = auto-scales to new org accounts
- Athena partition projection = avoids MSCK REPAIR TABLE for auto-discovered partitions

### Architecture Decision Guide

| Requirement | Choose |
|-------------|--------|
| Near-real-time + single S3 destination | CloudWatch → Kinesis Firehose → S3 |
| Real-time + multiple consumers | CloudWatch → Kinesis Data Streams → Lambda/Analytics |
| All CloudTrail logs centralized | Organization Trail → S3 |
| Container logs (ECS/EKS) | FireLens (Fluent Bit) → Firehose + CW Logs |
| SQL analysis of stored logs | Athena on partitioned S3 |
| Real-time search | OpenSearch via Firehose |
