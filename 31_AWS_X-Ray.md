# 31 - AWS X-Ray

## 1. Overview

AWS X-Ray is a distributed tracing service that helps you understand how requests flow through your distributed applications. For DOP-C02, understand how X-Ray integrates with Lambda, ECS, API Gateway, and other services to identify bottlenecks, errors, and performance issues across service boundaries.

**Core concepts:**
- **Traces** — End-to-end request journey through your system
- **Segments** — Individual service contributions to a trace
- **Subsegments** — Granular operations within a segment
- **Service Map** — Visual graph of service dependencies
- **Groups** — Filter traces by expression for targeted analysis
- **Sampling** — Control what percentage of requests are traced

---

## 2. Deep Dive

### X-Ray Architecture

```
Incoming Request
  ↓
API Gateway (root segment)
  → X-Ray Trace Header: X-Amzn-Trace-Id: Root=1-...;Sampled=1
  ↓
Lambda Function A (segment)
  ├── DynamoDB call (subsegment)
  ├── S3 call (subsegment)
  └── SQS publish (subsegment)
  ↓
Lambda Function B (segment, triggered by SQS)
  └── RDS call (subsegment)

Result: Complete trace shows ALL segments and timing
```

**Trace ID propagation:**
- X-Ray propagates `X-Amzn-Trace-Id` header automatically between AWS services
- For custom services/containers, application code must forward this header
- Without forwarding, the trace breaks at that service boundary

### Sampling Rules

X-Ray samples requests to manage cost and performance:

```
Default sampling rule:
  - First request per second: ALWAYS sampled (reservoir = 1)
  - After that: 5% of remaining requests

Custom sampling rules (evaluated in priority order):
  Priority 1: Health check → sample 0% (exclude noise)
  Priority 2: POST /checkout → sample 100% (critical path)
  Priority 3: GET /api/* → sample 10%
  Default: 5%
```

```json
// Custom sampling rule via console/API
{
  "SamplingRule": {
    "RuleName": "checkout-full-trace",
    "Priority": 100,
    "ReservoirSize": 10,    // First 10 requests/second always traced
    "FixedRate": 1.0,       // 100% of remaining
    "URLPath": "/checkout",
    "HTTPMethod": "POST",
    "Host": "*",
    "ServiceName": "*",
    "ServiceType": "*",
    "ResourceARN": "*",
    "Attributes": {}
  }
}
```

### X-Ray SDK Integration

```python
# Python Lambda with X-Ray tracing
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.core import patch_all

# Patch all AWS SDK calls to be traced automatically
patch_all()

@xray_recorder.capture('process_order')
def process_order(order_data):
    # This creates a subsegment named 'process_order'
    xray_recorder.current_subsegment().put_annotation('orderId', order_data['id'])
    xray_recorder.current_subsegment().put_metadata('orderDetails', order_data)
    
    # Downstream calls automatically create subsegments
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('Orders')
    table.put_item(Item=order_data)  # Creates DynamoDB subsegment
    
    return {'status': 'processed'}

def handler(event, context):
    xray_recorder.begin_segment('OrderProcessor')
    try:
        result = process_order(event['order'])
        return result
    finally:
        xray_recorder.end_segment()
```

**Annotations vs Metadata:**
- **Annotations** — Indexed, searchable key-value pairs (use for filtering)
  - String, number, or boolean
  - Max 50 per trace
  - Searchable in filter expressions
- **Metadata** — Non-indexed, any JSON object (use for rich debugging info)
  - Not searchable
  - No size limit (within trace limit)

### X-Ray Filter Expressions

```
# Find traces with errors
error

# Find slow traces
duration > 5

# Find traces for specific user
annotation.userId = "user-123"

# Find traces hitting a specific service
service("order-service")

# Combine conditions
service("order-service") AND duration > 2 AND annotation.orderId EXISTS

# Find traces with fault (5xx)
fault

# Find traces by status code
http.status = 500

# Find traces for specific URL
http.url CONTAINS "/checkout"
```

### X-Ray Insights (Anomaly Detection)

X-Ray Insights automatically detects:
- Increases in error rate
- Increases in fault rate
- Increases in throttle rate
- Performance anomalies

Creates CloudWatch Events when anomalies are detected.

### X-Ray with ECS and Kubernetes

**ECS Fargate with X-Ray daemon sidecar:**
```json
{
  "containerDefinitions": [
    {
      "name": "app",
      "image": "myapp:latest",
      "environment": [
        {"name": "AWS_XRAY_DAEMON_ADDRESS", "value": "xray-daemon:2000"}
      ]
    },
    {
      "name": "xray-daemon",
      "image": "public.ecr.aws/xray/aws-xray-daemon:latest",
      "portMappings": [
        {"containerPort": 2000, "protocol": "udp"}
      ],
      "cpu": 32,
      "memoryReservation": 256
    }
  ]
}
```

**EKS with X-Ray daemon as DaemonSet:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: xray-daemon
spec:
  selector:
    matchLabels:
      app: xray-daemon
  template:
    spec:
      containers:
        - name: xray-daemon
          image: public.ecr.aws/xray/aws-xray-daemon:latest
          ports:
            - containerPort: 2000
              protocol: UDP
          resources:
            limits:
              cpu: 100m
              memory: 256Mi
```

---

## 3. Configuration & Code Examples

### CloudFormation: Enable X-Ray on Lambda

```yaml
OrderFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionName: order-processor
    Handler: index.handler
    Runtime: python3.12
    Tracing: Active    # Enable X-Ray (PassThrough = disable)
    Environment:
      Variables:
        AWS_XRAY_TRACING_NAME: order-service

# IAM: Lambda execution role needs X-Ray permissions
LambdaRole:
  Type: AWS::IAM::Role
  Properties:
    ManagedPolicyArns:
      - arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess
```

### API Gateway with X-Ray

```yaml
MyApi:
  Type: AWS::Serverless::Api
  Properties:
    StageName: production
    TracingEnabled: true    # Enable X-Ray on API Gateway stage
    AccessLogSetting:
      DestinationArn: !GetAtt ApiLogGroup.Arn
      Format: '{"requestId":"$context.requestId","traceId":"$context.xrayTraceId"}'
```

### Custom Segment and Annotations

```python
from aws_xray_sdk.core import xray_recorder

def handler(event, context):
    # Add annotations to current segment (searchable)
    xray_recorder.current_segment().put_annotation('environment', 'production')
    xray_recorder.current_segment().put_annotation('version', '2.1.0')
    xray_recorder.current_segment().put_annotation('tenantId', event.get('tenantId', 'unknown'))
    
    # Add metadata (not searchable, but rich detail)
    xray_recorder.current_segment().put_metadata('requestDetails', {
        'event': event,
        'functionVersion': context.function_version
    })
    
    # Create a custom subsegment for a non-AWS call
    with xray_recorder.in_subsegment('external-api-call') as subsegment:
        subsegment.put_annotation('externalService', 'payment-gateway')
        response = call_payment_gateway(event)
        subsegment.put_metadata('paymentResponse', response)
    
    return process_result(response)
```

### X-Ray Groups and CloudWatch Integration

```python
import boto3

xray = boto3.client('xray')

# Create X-Ray group for production errors
xray.create_group(
    GroupName='production-errors',
    FilterExpression='(fault OR error) AND service("production-*")',
    InsightsConfiguration={
        'InsightsEnabled': True,
        'NotificationsEnabled': True    # CloudWatch Events on insights
    }
)

# Get traces for the group
traces = xray.filter_expressions.get_trace_summaries(
    StartTime=datetime.now() - timedelta(hours=1),
    EndTime=datetime.now(),
    FilterExpression='fault AND service("order-service")',
    Sampling=False
)
```

---

## 4. DevOps Use Cases

### Use Case 1: Debug Latency Regression After Deployment

```
Before deployment: p99 latency = 200ms
After deployment:  p99 latency = 2000ms

X-Ray investigation:
  1. Filter traces: duration > 1 → find slow traces
  2. Service Map shows: order-service → DynamoDB spike
  3. Drill into segment: DynamoDB PutItem taking 1800ms
  4. Annotation: occurs when tenantId = "large-enterprise"
  5. Root cause: new code path not using DynamoDB batch operations
  6. Fix: use BatchWriteItem instead of individual PutItem calls
```

### Use Case 2: Cross-Service Error Tracing

```
User reports: checkout fails intermittently

Without X-Ray:
  - Check Lambda logs
  - Check API Gateway logs  
  - Check DynamoDB metrics
  - Hard to correlate

With X-Ray:
  1. Filter: http.url CONTAINS "/checkout" AND error
  2. Service Map: highlights failing connections
  3. Trace detail: SQS call → timeout at 29.9 seconds
  4. Root cause: SQS visibility timeout too short + downstream Lambda slow
  5. Fix: increase SQS visibility timeout
```

### Use Case 3: Multi-Account Tracing

```
Account A: API Gateway + Lambda
Account B: Shared DynamoDB tables

X-Ray traces show: API Gateway → Lambda (Account A) → DynamoDB (Account B)

Requirements:
  - Account B must allow Account A to write X-Ray segments
  - IAM cross-account trust for X-Ray daemon
  - OR use X-Ray cross-account console access via IAM role
```

---

## 5. Integration Points

| Service | X-Ray Integration |
|---------|------------------|
| **Lambda** | Native integration; `Tracing: Active` in configuration |
| **API Gateway** | `TracingEnabled: true` on stage; correlates with Lambda |
| **ECS** | X-Ray daemon as sidecar container |
| **EKS** | X-Ray daemon as DaemonSet |
| **Elastic Beanstalk** | X-Ray daemon installed automatically; enable in EB config |
| **EC2** | Install X-Ray daemon manually via user data / SSM |
| **SQS** | Trace header propagated through messages |
| **SNS** | Trace header propagated through notifications |
| **Step Functions** | Native X-Ray integration; traces all state transitions |
| **CloudWatch** | X-Ray Insights generates CloudWatch Events |
| **RUM** | Browser traces correlate with backend X-Ray traces |

---

## 6. Exam Traps & Tips

### Trap 1: X-Ray Sampling = Not All Requests Traced
- By default, only a fraction of requests are traced (1 per second + 5% of rest)
- Do NOT assume 100% coverage without custom sampling rules
- High-value flows (checkout, payments) → set custom rule with higher rate

### Trap 2: Active vs. PassThrough
- `Tracing: Active` = X-Ray samples and traces based on sampling rules
- `Tracing: PassThrough` = X-Ray records the segment only if trace header is present (respects upstream decision)
- Lambda always requires `Tracing: Active` to initiate traces

### Trap 3: Daemon Required for EC2/ECS/EKS
- Lambda uses X-Ray natively (no daemon needed)
- For EC2: install `xray-daemon` via user data or SSM
- For ECS: run `xray-daemon` as sidecar container
- For EKS: run `xray-daemon` as DaemonSet

### Trap 4: Annotations are Indexed, Metadata is Not
- `put_annotation()` → searchable in filter expressions → use for user IDs, order IDs, environments
- `put_metadata()` → not searchable → use for detailed request/response bodies

### Trap 5: X-Ray Groups vs. Sampling Rules
- **Sampling rules** = control WHICH requests are traced (cost control)
- **Groups** = filter existing traces for analysis and Insights
- Different purposes: sampling affects ingestion, groups affect analysis

---

## 7. Practice Questions

**Q1.** A team is investigating why their Lambda function's p99 latency increased after a deployment. They want to find all traces where the function took more than 3 seconds and identify the slow subsegment. What X-Ray feature and filter expression should they use?

A) Use CloudWatch Logs Insights with X-Ray log group  
B) X-Ray console with filter expression `duration > 3 AND service("my-function")`  
C) CloudWatch Metrics with Lambda Duration p99 alarm  
D) AWS Config with custom rule for Lambda performance

**Answer: B**  
*Explanation:* X-Ray filter expressions let you filter traces by duration, service name, error state, annotations, and more. `duration > 3 AND service("my-function")` returns all traces matching both criteria. Once you find slow traces, X-Ray shows a trace timeline breaking down time spent in each segment and subsegment, making it easy to identify the bottleneck.

---

**Q2.** A distributed application uses API Gateway → Lambda → DynamoDB. X-Ray traces show the request reaching API Gateway but the trace ends there, with no Lambda or DynamoDB segments. What is the most likely cause?

A) DynamoDB doesn't support X-Ray integration  
B) Lambda function does not have `Tracing: Active` enabled  
C) The X-Ray daemon is not running on the Lambda instance  
D) X-Ray sampling dropped the downstream segments

**Answer: B**  
*Explanation:* When Lambda has `Tracing: PassThrough` (default before explicitly setting Active), Lambda respects the trace header passed from upstream but doesn't create its own segment if sampling decides not to trace it, or if Active mode isn't set. Setting `Tracing: Active` ensures Lambda creates segments and participates fully in the trace. Lambda doesn't need a separate X-Ray daemon — it integrates natively.

---

**Q3.** A company wants to trace specific high-value transactions (checkout flows) at 100% sample rate while limiting general API traffic to 5%. How should they configure X-Ray sampling?

A) Enable detailed CloudWatch monitoring for the checkout Lambda function  
B) Create two custom X-Ray sampling rules: priority 1 with URLPath=/checkout and FixedRate=1.0; priority 100 (lower priority) with FixedRate=0.05  
C) Set Lambda `Tracing: Active` and accept the default sampling rate for all traffic  
D) Create separate Lambda functions for checkout to apply different tracing configurations

**Answer: B**  
*Explanation:* X-Ray custom sampling rules are evaluated in priority order (lower number = higher priority). Setting checkout at priority 1 with FixedRate=1.0 (100%) ensures all checkout requests are traced. A default rule at priority 100 with FixedRate=0.05 (5%) handles remaining traffic. Rules are matched in priority order, so checkout traffic matches the first rule and never evaluates the default.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **Annotations** = indexed, searchable (user IDs, order IDs, env) — max 50/trace
- **Metadata** = rich data, not searchable (request/response bodies)
- Lambda: `Tracing: Active` required; no daemon needed
- EC2/ECS/EKS: X-Ray daemon required as a separate process/sidecar
- Default sampling: 1 req/s + 5% → tune for critical paths
- **Groups** = filter for analysis; **Sampling rules** = control ingestion
- X-Ray propagates trace headers automatically between AWS services

### Service Map Understanding

```
Service Map shows:
  - Nodes: each service/resource
  - Edges: call relationships between services
  - Color: green (healthy), yellow (errors), red (faults)
  - Ring: response time distribution

Use for:
  - Identifying which service in the chain is failing
  - Finding unexpected dependencies
  - Tracking latency contribution by service
```
