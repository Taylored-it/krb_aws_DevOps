# 25 - SQS, SNS, and EventBridge for DevOps

## 1. Overview

Messaging and event services are the backbone of decoupled, resilient architectures. For DOP-C02, focus on how these services enable **event-driven DevOps patterns** — CI/CD automation, monitoring responses, and operational workflows.

**The three services:**
- **SQS (Simple Queue Service)** — Queue for reliable, ordered message delivery
- **SNS (Simple Notification Service)** — Pub/Sub for fan-out notifications
- **EventBridge** — Event bus for AWS service events and custom events, with sophisticated routing

---

## 2. Deep Dive

### SQS for DevOps

**Key SQS types:**

| Feature | Standard Queue | FIFO Queue |
|---------|---------------|-----------|
| Order | Best-effort | Strict FIFO |
| Throughput | Nearly unlimited | 3,000/s (batching) or 300/s |
| Deduplication | No | YES (deduplication ID) |
| At-least-once | YES | Exactly-once |
| Use case | High throughput | Order-critical |

**Important SQS settings:**
- **Visibility Timeout** — How long a message is hidden after being received (default: 30s, max: 12 hours)
- **Message Retention** — How long messages stay if not consumed (default: 4 days, max: 14 days)
- **Delivery Delay** — Delay before message becomes visible (default: 0, max: 15 minutes)
- **Max Message Size** — 256 KB (use S3 + SQS Extended Client for larger)
- **Long Polling** — `WaitTimeSeconds: 20` (reduces empty receives, cheaper)

**Dead Letter Queue (DLQ):**
```yaml
MyQueue:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: my-processing-queue
    VisibilityTimeout: 300        # 5 minutes (must be > Lambda timeout × 6)
    MessageRetentionPeriod: 345600 # 4 days
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt MyDLQ.Arn
      maxReceiveCount: 3          # After 3 failures, send to DLQ

MyDLQ:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: my-processing-queue-dlq
    MessageRetentionPeriod: 1209600  # 14 days (max)
```

> **Exam trap:** Visibility timeout should be at least 6x the Lambda timeout to prevent messages being processed twice (Lambda might still be running when visibility expires).

**SQS with Lambda (Event Source Mapping):**
```yaml
LambdaTrigger:
  Type: AWS::Lambda::EventSourceMapping
  Properties:
    FunctionName: !Ref ProcessorFunction
    EventSourceArn: !GetAtt MyQueue.Arn
    BatchSize: 10
    FunctionResponseTypes:
      - ReportBatchItemFailures
```

### SNS for DevOps

**SNS fan-out pattern:**
```
SNS Topic: order-created
├── Lambda: send confirmation email
├── Lambda: update inventory
├── SQS: queue for async processing
├── HTTP endpoint: webhook to payment service
└── Email subscription: operations team alerts
```

**Message filtering:**
```yaml
# Filter: Lambda only receives "high-value" orders
MySubscription:
  Type: AWS::SNS::Subscription
  Properties:
    TopicArn: !Ref OrderTopic
    Protocol: lambda
    Endpoint: !GetAtt ProcessHighValueOrders.Arn
    FilterPolicy:
      OrderValue:
        - numeric:
            - ">="
            - 1000
      OrderType:
        - premium
        - enterprise
```

**SNS → SQS Fan-Out + Queue Isolation:**
```
SNS Topic
├── SQS Queue A (Team A service) → Lambda A
└── SQS Queue B (Team B service) → Lambda B

Benefits:
- Queue A full → doesn't affect Queue B
- Lambda A fails → messages in Queue A, not affecting Team B
- Teams can process at their own pace
```

### EventBridge for DevOps

**EventBridge is the MOST tested messaging service on DOP-C02** — understand all patterns deeply.

**EventBridge components:**
- **Event buses** — Containers for events (default, custom, partner)
- **Rules** — Match events and route to targets
- **Targets** — What receives matched events (Lambda, SQS, Step Functions, Kinesis, etc.)
- **Event patterns** — JSON patterns to match events
- **Scheduler** — Rate/cron based event delivery

**Event pattern examples:**

```json
// Match all CodePipeline failures
{
  "source": ["aws.codepipeline"],
  "detail-type": ["CodePipeline Pipeline Execution State Change"],
  "detail": {
    "state": ["FAILED"]
  }
}

// Match EC2 state changes to running
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["running"],
    "instance-id": [{"prefix": "i-"}]
  }
}

// Match S3 bucket policy changes (CloudTrail event)
{
  "source": ["aws.s3"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": ["PutBucketPolicy", "DeleteBucketPolicy"],
    "requestParameters": {
      "bucketName": [{"prefix": "prod-"}]
    }
  }
}
```

**EventBridge targets:**
- Lambda functions
- SQS queues
- SNS topics
- Step Functions
- CodePipeline (trigger execution)
- CodeBuild (start build)
- ECS tasks
- Kinesis streams
- API Gateway
- Systems Manager Run Command / Automation

### EventBridge Scheduler (AWS Scheduler)

```yaml
# Cron-based invocation
ScheduledLambda:
  Type: AWS::Scheduler::Schedule
  Properties:
    Name: nightly-report
    ScheduleExpression: cron(0 2 * * ? *)
    FlexibleTimeWindow:
      Mode: OFF
    Target:
      Arn: !GetAtt ReportFunction.Arn
      RoleArn: !GetAtt SchedulerRole.Arn
      Input: '{"reportType": "daily", "region": "us-east-1"}'
    State: ENABLED
```

### EventBridge Cross-Account Event Sharing

```
Account A (source)
  EventBridge Default Bus
    └── Rule: Forward security events to central account
         └── Target: Event bus in Account B (security account)

Account B (central security)
  Custom Event Bus: security-events
    └── Rule: Match and route to Security Lambda
```

```yaml
# In Account A: Forward events to Account B
ForwardSecurityEvents:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.guardduty
        - aws.securityhub
    Targets:
      - Id: SecurityBus
        Arn: !Sub 'arn:aws:events:us-east-1:SECURITY_ACCOUNT_ID:event-bus/security-events'
        RoleArn: !GetAtt CrossAccountRole.Arn

# In Account B: Policy on security-events bus
SecurityBusPolicy:
  Type: AWS::Events::EventBusPolicy
  Properties:
    EventBusName: security-events
    StatementId: AllowAccountA
    Action: events:PutEvents
    Principal:
      AWS: !Sub 'arn:aws:iam::ACCOUNT_A_ID:root'
```

### EventBridge Pipes

EventBridge Pipes connects source → enrichment → target in a single integration:

```
SQS → [Filter] → [Lambda enrichment] → EventBridge → [Target: Step Functions]
```

```yaml
MyPipe:
  Type: AWS::Pipes::Pipe
  Properties:
    Name: sqs-to-step-functions
    Source: !GetAtt MyQueue.Arn
    Filter:
      Filters:
        - Pattern: '{"body": {"eventType": ["ORDER_CREATED"]}}'
    Enrichment: !GetAtt EnrichmentFunction.Arn
    Target: !Ref OrderStateMachine
    SourceParameters:
      SqsQueueParameters:
        BatchSize: 10
    TargetParameters:
      StepFunctionStateMachineParameters:
        InvocationType: FIRE_AND_FORGET
```

---

## 3. Configuration & Code Examples

### SNS Alarms → Operations Automation

```yaml
# CloudWatch Alarm → SNS → Lambda → PagerDuty/Jira
HighErrorAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: API-HighErrorRate
    MetricName: 5XXError
    Namespace: AWS/ApiGateway
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 100
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref OpsAlertTopic

OpsAlertTopic:
  Type: AWS::SNS::Topic
  Properties:
    Subscriptions:
      - Protocol: lambda
        Endpoint: !GetAtt PagerDutyFunction.Arn
      - Protocol: email
        Endpoint: ops-team@company.com
```

### EventBridge: Auto-Tag EC2 Instances

```yaml
# Auto-tag new EC2 instances with creator identity
AutoTagRule:
  Type: AWS::Events::Rule
  Properties:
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
```

```python
def handler(event, context):
    detail = event['detail']
    instance_ids = [
        item['instanceId']
        for item in detail['responseElements']['instancesSet']['items']
    ]
    
    user_arn = detail['userIdentity']['arn']
    user_name = user_arn.split('/')[-1]
    
    ec2 = boto3.client('ec2')
    ec2.create_tags(
        Resources=instance_ids,
        Tags=[
            {'Key': 'CreatedBy', 'Value': user_name},
            {'Key': 'CreatedAt', 'Value': detail['eventTime']},
        ]
    )
```

### SQS-Based Worker Pattern with Circuit Breaker

```python
# Lambda processes SQS with error tracking
import boto3

cloudwatch = boto3.client('cloudwatch')
dynamodb = boto3.resource('dynamodb')

def handler(event, context):
    error_count = 0
    success_count = 0
    failures = []
    
    for record in event['Records']:
        try:
            process_item(record['body'])
            success_count += 1
        except Exception as e:
            error_count += 1
            failures.append({'itemIdentifier': record['messageId']})
    
    # Report custom metrics
    cloudwatch.put_metric_data(
        Namespace='MyApp/Processing',
        MetricData=[
            {'MetricName': 'ProcessingErrors', 'Value': error_count, 'Unit': 'Count'},
            {'MetricName': 'ProcessingSuccess', 'Value': success_count, 'Unit': 'Count'},
        ]
    )
    
    return {'batchItemFailures': failures}
```

---

## 4. DevOps Use Cases

### Use Case 1: CI/CD Event-Driven Notifications
```
CodePipeline fails
  → EventBridge event
  → SNS topic
  ├── Email to dev team
  ├── Slack via Lambda
  └── PagerDuty via webhook

CodeDeploy Blue/Green completes
  → EventBridge event
  → Lambda:
    - Record deployment in DynamoDB (audit log)
    - Notify success via SNS
    - Trigger integration tests if staging
```

### Use Case 2: Security Event Response
```
GuardDuty finding (HIGH severity)
  → EventBridge → SNS → Multiple targets:
    ├── Lambda: Isolate compromised instance (revoke SGs, detach from ASG)
    ├── Lambda: Capture instance forensics (snapshot, memory dump)
    ├── SSM Automation: Run incident runbook
    └── Incident Manager: Create incident
```

### Use Case 3: SQS-Based Async Processing
```
Web API: POST /generate-report
  → Validates request
  → Puts message to SQS
  → Returns 202 Accepted immediately

SQS → Lambda (batch processor):
  → Generates report (can take minutes)
  → Saves to S3
  → Notifies user via SNS
  
User polls: GET /reports/{id}/status
```

---

## 5. Integration Points

| Service | Primary Use in DevOps |
|---------|----------------------|
| **SQS** | Worker queues, decoupling services, Lambda triggers |
| **SNS** | Fan-out notifications, alarm actions, CodePipeline notifications |
| **EventBridge** | Pipeline triggers, operational automation, cross-account events |
| **Lambda** | Target for all three messaging services |
| **CloudWatch** | Alarm actions → SNS; EventBridge for metric anomalies |
| **CodePipeline** | Triggered by EventBridge; notifications via SNS |
| **Step Functions** | Orchestrate responses to events |

---

## 6. Exam Traps & Tips

### Trap 1: SQS Visibility Timeout
- Visibility timeout should be ≥ 6x the Lambda function timeout
- If Lambda takes 30 seconds, set visibility to 180+ seconds
- If timeout expires before Lambda completes → message becomes visible again → duplicate processing

### Trap 2: SNS vs. EventBridge
- **SNS:** Simple pub/sub; limited filtering; good for notifications + fan-out
- **EventBridge:** Rich routing rules; content-based filtering; AWS service events; preferred for complex routing
- For cross-account event sharing → EventBridge (not SNS)
- For AWS service event routing → EventBridge (not SNS)

### Trap 3: EventBridge Doesn't Guarantee Delivery
- EventBridge is "at least once" delivery to targets
- For guaranteed delivery, configure DLQ on targets (Lambda DLQ, SQS DLQ)

### Trap 4: FIFO SQS with Lambda
- FIFO queue + Lambda = messages processed in order
- Lambda creates one concurrent execution per message group
- `MessageGroupId` determines ordering within a group

### Trap 5: SQS DLQ vs. Lambda DLQ
- SQS DLQ: for messages that fail after `maxReceiveCount` attempts
- Lambda DLQ (destination.OnFailure): for failed asynchronous Lambda invocations
- Different concepts — configure both as needed

---

## 7. Practice Questions

**Q1.** A Lambda function processes SQS messages. The function takes up to 90 seconds to process each message. Occasionally, the same message is processed twice. What is the most likely cause?

A) The SQS queue has duplicate messages (Standard queue)  
B) The SQS visibility timeout (30 seconds default) expires before Lambda finishes, making the message visible again  
C) Lambda's batch size is too large  
D) The Lambda function isn't deleting messages after processing

**Answer: B**  
*Explanation:* The default SQS visibility timeout is 30 seconds. If Lambda takes 90 seconds to process a message but visibility timeout is 30 seconds, the message becomes visible again after 30 seconds (while Lambda is still processing). Another Lambda invocation picks up the same message, causing duplicate processing. Set visibility timeout to at least 6x the Lambda timeout (≥540 seconds in this case).

---

**Q2.** A security team wants all GuardDuty findings with severity ≥7 to automatically trigger an SSM Automation document that isolates the affected instance. What is the MOST efficient architecture?

A) GuardDuty → CloudWatch Logs → Metric Filter → SNS → Lambda → SSM  
B) EventBridge rule matching GuardDuty HIGH severity findings → target: SSM Automation document  
C) Lambda polling GuardDuty API every minute → triggers SSM if HIGH findings  
D) GuardDuty → SNS → Lambda → SSM

**Answer: B**  
*Explanation:* EventBridge natively receives GuardDuty findings as events and can directly target SSM Automation documents (as a target type). This requires no Lambda intermediary, is event-driven (no polling), and is the most operationally efficient. Option D also works but adds unnecessary Lambda overhead when EventBridge can target SSM directly.

---

**Q3.** A service publishes messages to an SNS topic. Two downstream services (billing and analytics) need to process each message independently without affecting each other's reliability. What pattern achieves this?

A) Both services subscribe directly to the SNS topic via HTTP endpoints  
B) SNS fan-out: SNS → two separate SQS queues, one per service; each service's Lambda reads from its queue  
C) SNS → one SQS queue; both services read from the same queue  
D) SNS → Lambda → routes messages to billing or analytics based on content

**Answer: B**  
*Explanation:* The SNS fan-out pattern routes each message to multiple SQS queues independently. If analytics service is slow/failed, messages accumulate in the analytics queue without affecting the billing queue. Each service processes at its own pace with its own retry logic. This is complete decoupling and isolation.

---

**Q4.** A team wants to automatically trigger their CodePipeline whenever a new version of an image is pushed to ECR. Which architecture achieves this?

A) Configure an S3 notification on the ECR artifact bucket to trigger CodePipeline  
B) Set CodePipeline source to poll ECR every minute  
C) Create an EventBridge rule matching `ECR Image Action` events with `action-type: PUSH`, targeting CodePipeline  
D) Use CodeBuild to poll ECR for new images and trigger the pipeline

**Answer: C**  
*Explanation:* ECR emits EventBridge events when images are pushed (`ECR Image Action` event type, `action-type: PUSH`). An EventBridge rule can match these events and trigger CodePipeline execution. This is event-driven (immediate) and more efficient than polling.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **SQS visibility timeout** ≥ 6× Lambda timeout to prevent duplicate processing
- **SNS fan-out**: SNS → multiple SQS queues = isolated independent consumers
- **EventBridge** = preferred for AWS service event routing and complex filtering
- **EventBridge** supports direct cross-account event routing
- SQS DLQ = failed messages after maxReceiveCount; Lambda destinations = failed async Lambda invocations
- **FIFO** = guaranteed order + exactly-once processing (lower throughput)
- EventBridge Pipes = source → filter → enrichment → target in one resource

### Service Selection Guide

| Use Case | Service |
|----------|---------|
| Queue worker pattern | SQS |
| Guaranteed order processing | SQS FIFO |
| Fan-out notifications | SNS (multiple subscribers) |
| AWS service event routing | EventBridge |
| Cross-account event sharing | EventBridge |
| Cron/scheduled tasks | EventBridge Scheduler |
| Complex event filtering | EventBridge |
| Simple notification fan-out | SNS |
| Reliable message delivery with retry | SQS + DLQ |
| Real-time stream processing | Kinesis Data Streams |
