# 24 - Lambda and Serverless for DevOps

## 1. Overview

AWS Lambda is a **serverless compute service** that runs code in response to events without provisioning servers. For DevOps, Lambda is essential for automation, CI/CD pipeline integration, operational tasks, and event-driven architecture.

**Key Lambda facts for DOP-C02:**
- Runs code in response to triggers (EventBridge, API Gateway, SQS, SNS, S3, etc.)
- Max execution time: 15 minutes
- Pay per 100ms of execution time (not idle)
- Scales automatically to handle concurrent invocations
- Supports: Python, Node.js, Java, Go, .NET, Ruby, custom runtimes

---

## 2. Deep Dive

### Lambda Deployment in CI/CD

**Method 1: CodePipeline + CloudFormation**
```yaml
# Pipeline deploy stage using CloudFormation for Lambda
- Name: DeployLambda
  Actions:
    - Name: DeployWithSAM
      ActionTypeId:
        Category: Deploy
        Owner: AWS
        Provider: CloudFormation
        Version: '1'
      Configuration:
        ActionMode: CREATE_UPDATE
        StackName: my-lambda-stack
        TemplatePath: BuildOutput::packaged.yaml
        Capabilities: CAPABILITY_IAM,CAPABILITY_AUTO_EXPAND
        RoleArn: !GetAtt CFNDeployRole.Arn
```

**Method 2: CodePipeline + CodeDeploy (Traffic Shifting)**
```yaml
# SAM with CodeDeploy integration
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Handler: index.handler
    Runtime: python3.11
    AutoPublishAlias: live        # Creates/updates alias 'live'
    DeploymentPreference:
      Type: Canary10Percent5Minutes
      Alarms:
        - !Ref FunctionErrorAlarm
      Hooks:
        PreTraffic: !Ref PreTrafficHook
        PostTraffic: !Ref PostTrafficHook
```

### Lambda Versioning and Aliases

```
Lambda Function (my-function)
├── $LATEST (unpublished, mutable)
├── Version 1 (published, immutable)
├── Version 2 (published, immutable)
└── Version 3 (published, immutable)
    
Aliases:
├── live → Version 3 (100% traffic)
├── staging → Version 2 (100% traffic)
└── live → Version 2 (90%) + Version 3 (10%)  # Canary
```

```bash
# Publish a version
aws lambda publish-version --function-name my-function

# Create/update alias
aws lambda create-alias \
  --function-name my-function \
  --name live \
  --function-version 3

# Configure weighted alias (canary)
aws lambda update-alias \
  --function-name my-function \
  --name live \
  --function-version 3 \
  --routing-config AdditionalVersionWeights={"2"=0.1}
  # 10% to version 2, 90% to version 3
```

> **Exam trap:** Only the ALIAS can have traffic shifting weights. You cannot split traffic between function versions directly — you must use an alias.

### Lambda Concurrency Controls

**Concurrency types:**
- **Reserved concurrency** — Maximum concurrent executions for this function (prevents throttling of other functions AND limits this function)
- **Provisioned concurrency** — Pre-initialized instances to eliminate cold starts

```yaml
# Reserved concurrency (limit max concurrent executions)
MyFunction:
  Type: AWS::Lambda::Function
  Properties:
    ReservedConcurrentExecutions: 100  # Max 100 concurrent; others throttled
    # Setting to 0 = disables the function entirely

# Provisioned concurrency (warm instances for low latency)
FunctionAlias:
  Type: AWS::Lambda::Alias
  Properties:
    FunctionName: !Ref MyFunction
    FunctionVersion: !GetAtt MyFunction.Version  # Must be a published version
    Name: live

ProvisionedConcurrency:
  Type: AWS::Lambda::ProvisionedConcurrencyConfig
  Properties:
    FunctionName: !Ref MyFunction
    Qualifier: live  # Alias or version number
    ProvisionedConcurrentExecutions: 10  # Keep 10 instances warm
```

### Lambda Layers

Share code and dependencies across multiple Lambda functions:

```yaml
SharedDependencyLayer:
  Type: AWS::Lambda::LayerVersion
  Properties:
    LayerName: common-libraries
    Description: Shared Python dependencies
    Content:
      S3Bucket: my-lambda-layers
      S3Key: layers/common-libraries.zip
    CompatibleRuntimes:
      - python3.11
      - python3.10

MyFunction:
  Type: AWS::Lambda::Function
  Properties:
    Layers:
      - !Ref SharedDependencyLayer
```

**Layer structure (for Python):**
```
python/
  lib/
    python3.11/
      site-packages/
        requests/
        boto3/
```

### Lambda Destinations

For asynchronous invocations, configure what happens on success or failure:

```yaml
MyFunction:
  Type: AWS::Lambda::Function
  Properties:
    # ...

FunctionDestinationConfig:
  Type: AWS::Lambda::EventInvokeConfig
  Properties:
    FunctionName: !Ref MyFunction
    Qualifier: $LATEST
    MaximumRetryAttempts: 2        # Retry 2 times on failure
    MaximumEventAgeInSeconds: 3600  # Max age of event in queue
    DestinationConfig:
      OnSuccess:
        Destination: !GetAtt SuccessQueue.Arn  # SQS, SNS, Lambda, EventBridge
      OnFailure:
        Destination: !Ref FailureSNSTopic      # Alert on failure
```

### Lambda with SQS (Event Source Mapping)

```yaml
SQSTrigger:
  Type: AWS::Lambda::EventSourceMapping
  Properties:
    FunctionName: !Ref MyFunction
    EventSourceArn: !GetAtt MySQSQueue.Arn
    BatchSize: 10                    # Process 10 messages at once
    MaximumBatchingWindowInSeconds: 5  # Collect messages for 5 seconds
    FunctionResponseTypes:
      - ReportBatchItemFailures      # Partial batch failure reporting
    StartingPosition: TRIM_HORIZON   # DynamoDB/Kinesis: start from beginning
    # For SQS, StartingPosition not used
```

**Partial batch failure handling:**
```python
def handler(event, context):
    failures = []
    
    for record in event['Records']:
        try:
            process_message(record['body'])
        except Exception as e:
            # Report this item as failed (don't delete from queue)
            failures.append({'itemIdentifier': record['messageId']})
    
    return {'batchItemFailures': failures}
```

### Lambda Power Tuning and Performance

**AWS Lambda Power Tuning tool:**
- Tests function at multiple memory sizes
- Finds optimal cost/performance trade-off
- Increasing memory also increases CPU proportionally

**Cold start mitigation:**
1. Provisioned concurrency (most reliable)
2. Keep functions warm with scheduled pings (EventBridge every 5 min)
3. Use Lambda SnapStart (Java only) — restores from snapshot
4. Move initialization outside handler (connection pooling, client init)

```python
# Move initialization outside handler to reuse across invocations
import boto3

# This executes once per container, not once per invocation
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('my-table')
db_connection = create_db_connection()

def handler(event, context):
    # Use pre-initialized clients (no cold start penalty)
    return table.get_item(Key={'id': event['id']})
```

### Lambda VPC Configuration

```yaml
MyVPCFunction:
  Type: AWS::Lambda::Function
  Properties:
    VpcConfig:
      SubnetIds:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2
      SecurityGroupIds:
        - !Ref LambdaSG
```

> **Exam trap:** Lambda in VPC loses default internet access. Need NAT Gateway for outbound internet. Lambda cold starts are longer in VPC (due to ENI creation, though this has improved significantly).

### Lambda@Edge and CloudFront Functions

- **Lambda@Edge:** Run Lambda at CloudFront edge locations; max 5 seconds
- **CloudFront Functions:** Lightweight JS functions at edge; max 1ms

```python
# Lambda@Edge: Manipulate HTTP headers/URLs
def handler(event, context):
    request = event['Records'][0]['cf']['request']
    
    # Add security header
    headers = request['headers']
    headers['x-forwarded-for'] = [{'value': request.get('clientIp', '')}]
    
    return request
```

---

## 3. Configuration & Code Examples

### Complete Serverless Application with SAM + CodeDeploy

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Globals:
  Function:
    Runtime: python3.11
    Timeout: 30
    MemorySize: 256
    Tracing: Active  # X-Ray tracing
    Environment:
      Variables:
        POWERTOOLS_SERVICE_NAME: my-service
        LOG_LEVEL: INFO

Resources:
  ApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: api.handler
      CodeUri: src/
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Linear10PercentEvery1Minute
        Alarms:
          - !Ref ApiErrorAlarm
          - !Ref ApiLatencyAlarm
        Hooks:
          PreTraffic: !Ref PreTrafficCheck
      Events:
        ApiEvent:
          Type: HttpApi
          Properties:
            Path: /{proxy+}
            Method: ANY

  ApiErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: ApiFunction-Errors
      MetricName: Errors
      Namespace: AWS/Lambda
      Dimensions:
        - Name: FunctionName
          Value: !Ref ApiFunction
        - Name: Resource
          Value: !Sub '${ApiFunction}:live'
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 5
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: notBreaching

  ApiLatencyAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: ApiFunction-P99Latency
      MetricName: Duration
      Namespace: AWS/Lambda
      Dimensions:
        - Name: FunctionName
          Value: !Ref ApiFunction
      ExtendedStatistic: p99
      Period: 60
      EvaluationPeriods: 2
      Threshold: 2000  # 2 seconds P99 latency threshold
      ComparisonOperator: GreaterThanThreshold

  PreTrafficCheck:
    Type: AWS::Serverless::Function
    Properties:
      Handler: pre_traffic.handler
      CodeUri: src/hooks/
      Policies:
        - Statement:
            - Effect: Allow
              Action: codedeploy:PutLifecycleEventHookExecutionStatus
              Resource: '*'
            - Effect: Allow
              Action: lambda:InvokeFunction
              Resource: !Ref ApiFunction
```

---

## 4. DevOps Use Cases

### Use Case 1: Lambda as Pipeline Automation
```
Lambda triggered by EventBridge (schedule or event):
  - Auto-tag EC2 instances
  - Clean up old ECR images
  - Enforce S3 bucket policies
  - Send automated status reports
  - Process and escalate CloudWatch alarms
```

### Use Case 2: API Gateway + Lambda Canary Deployment
```
CodeDeploy configuration:
  1. Publish new Lambda version (v3)
  2. Update 'live' alias: 90% v2, 10% v3 (canary)
  3. Monitor for 5 minutes:
     - CloudWatch alarm: error rate > 1% → rollback
     - Latency P99 > 2 seconds → rollback
  4. If healthy: 'live' alias → 100% v3
  5. Pre-traffic hook: smoke test v3 directly
```

### Use Case 3: Operational Automation
```
AWS Health event → EventBridge → Lambda
  → Lambda checks which EC2 instances affected
  → Lambda gracefully drains affected instances from ASG
  → Lambda triggers replacement instances
  → Lambda notifies ops team
  → Lambda creates incident ticket
```

---

## 5. Integration Points

| Service | Lambda Integration |
|---------|------------------|
| **EventBridge** | Trigger Lambda on any AWS event or schedule |
| **API Gateway** | Lambda as backend for REST/HTTP APIs |
| **SQS** | Event source mapping (batch processing) |
| **SNS** | Async invocation on message publish |
| **S3** | Event notifications on object operations |
| **DynamoDB Streams** | Process table changes |
| **Kinesis** | Stream processing |
| **CloudFormation** | Custom Resources |
| **CodeDeploy** | Traffic shifting with hooks |
| **CodePipeline** | Invoke actions for custom logic |
| **CloudWatch Logs** | Subscription filters to Lambda |
| **Step Functions** | Orchestrate Lambda functions |

---

## 6. Exam Traps & Tips

### Trap 1: Aliases for Traffic Shifting
- Traffic shifting (canary/linear) requires an ALIAS
- `$LATEST` cannot be used for traffic shifting
- Must publish a version first, then create/update alias

### Trap 2: Reserved vs. Provisioned Concurrency
- Reserved: Sets a cap AND guarantees that many concurrent executions won't be throttled for OTHER functions
- Provisioned: Pre-warms instances to eliminate cold starts
- `ReservedConcurrentExecutions: 0` = function is disabled (no invocations)

### Trap 3: Lambda Timeout Maximum
- Max timeout: 15 minutes (900 seconds)
- For longer tasks: use Step Functions or trigger async processes

### Trap 4: VPC Lambda and Internet Access
- Lambda in VPC = no internet by default
- Need NAT Gateway (or VPC endpoint) for outbound internet
- Not adding NAT → Lambda can't reach external APIs, public AWS endpoints

### Trap 5: Async vs. Sync Invocations
- **Synchronous** (API Gateway, direct invoke): Response waits for Lambda completion
- **Asynchronous** (S3, SNS, EventBridge): Lambda returns immediately; retries on failure (up to 2 retries by default)
- Destination config only works for asynchronous invocations

### Tip: Lambda Power Tuning
- Increasing memory also increases CPU (proportional)
- 128 MB → 1,769 MB: linear CPU increase
- 1,769 MB: 1 full vCPU; 3,008 MB: ~1.7 vCPUs; 10,240 MB: ~6 vCPUs
- Often, doubling memory reduces runtime more than it increases cost

---

## 7. Practice Questions

**Q1.** A Lambda function uses a canary deployment via CodeDeploy. The function is deployed with `Canary10Percent5Minutes`. After 2 minutes, a CloudWatch Alarm detects an increased error rate on the new version. What happens?

A) CodeDeploy waits the full 5 minutes before rolling back  
B) CodeDeploy immediately rolls back by shifting all traffic to the previous version  
C) The alarm triggers an SNS notification but deployment continues  
D) CodeDeploy stops sending 10% traffic but doesn't roll back

**Answer: B**  
*Explanation:* When a CloudWatch Alarm associated with the CodeDeploy deployment group triggers, CodeDeploy immediately stops the deployment and rolls back — shifting all traffic back to the previous Lambda version. This is the key benefit of canary deployments with alarm-based rollback: early detection + fast rollback.

---

**Q2.** A Lambda function is configured with `ReservedConcurrentExecutions: 50`. What are the implications?

A) The function is guaranteed to always have 50 warm instances  
B) The function can have up to 50 concurrent executions; beyond that, invocations are throttled. Additionally, 50 concurrent executions are reserved from the account's concurrency limit for this function  
C) The function auto-scales between 0 and 50 instances based on load  
D) The function runs exactly 50 copies simultaneously at all times

**Answer: B**  
*Explanation:* Reserved concurrency sets a maximum concurrent execution limit for the function (throttling above 50) AND reserves that capacity from the account's total concurrency pool (3,000 by default in most regions). This ensures the function always has capacity available (other functions can't consume its reservation) while preventing it from exceeding 50 concurrent executions.

---

**Q3.** A Lambda function deployed to a VPC fails with "Error: Network connection timeout attempting to reach DynamoDB." The function is in a private subnet with no internet access. What is the most cost-effective fix?

A) Add a NAT Gateway to the VPC  
B) Create a VPC Gateway Endpoint for DynamoDB  
C) Move the Lambda function outside the VPC  
D) Add a route to the DynamoDB public endpoint via the Internet Gateway

**Answer: B**  
*Explanation:* DynamoDB supports VPC Gateway Endpoints (free), which allow Lambda functions in private subnets to reach DynamoDB without internet access and without a NAT Gateway. NAT Gateway (A) would work but costs money per hour and per GB of data. Gateway Endpoints are free and the most cost-effective solution for S3 and DynamoDB access from private Lambda functions.

---

**Q4.** A Lambda function processes SQS messages in batches of 10. Sometimes one message in a batch fails, causing all 10 messages to be retried (even successful ones). How can partial batch failures be handled?

A) Reduce BatchSize to 1 (one message per invocation)  
B) Configure `FunctionResponseTypes: [ReportBatchItemFailures]` and return failed message IDs in the response  
C) Delete successfully processed messages from SQS within the Lambda function  
D) Use a DLQ instead of partial batch handling

**Answer: B**  
*Explanation:* Lambda partial batch failure reporting (`ReportBatchItemFailures`) allows the function to report which specific messages failed. The Lambda function returns `{'batchItemFailures': [{'itemIdentifier': 'message-id'}]}`. Only the failed messages return to the queue for retry; successfully processed messages are deleted. This prevents reprocessing of successfully handled messages.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Canary/linear traffic shifting = requires published version + alias
- `$LATEST` cannot be used for traffic shifting
- `ReservedConcurrentExecutions: 0` = function disabled
- Provisioned concurrency = eliminates cold starts (on alias/version only)
- Lambda in VPC = no internet; need NAT Gateway or VPC endpoints
- Destinations (OnSuccess/OnFailure) = async invocations only
- Max timeout: 15 minutes
- `ReportBatchItemFailures` = partial batch failure for SQS/Kinesis

### Lambda Deployment Decision Guide

| Scenario | Deployment Method |
|----------|-----------------|
| High-risk production change | Canary/Linear with CloudWatch Alarm rollback |
| Simple function update | Direct deploy to $LATEST |
| SAM application | `sam deploy` with CodeDeploy DeploymentPreference |
| CloudFormation-managed | CloudFormation update |
| Traffic shifting | AutoPublishAlias + DeploymentPreference (SAM) |

### Cold Start Mitigation Strategies
1. Provisioned concurrency (best, costs more)
2. Move initialization outside handler (reuse across invocations)
3. Keep warm with EventBridge scheduled invocations
4. Lambda SnapStart (Java only)
5. Increase memory (faster container startup)
