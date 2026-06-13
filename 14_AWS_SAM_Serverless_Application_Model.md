# 14 - AWS SAM (Serverless Application Model)

## 1. Overview

AWS SAM is an **open-source framework for building serverless applications**. It extends CloudFormation with simplified syntax and tools specifically for Lambda functions, API Gateway, DynamoDB, SQS, SNS, and other serverless services.

SAM consists of:
1. **SAM template specification** — Simplified CloudFormation with `Transform: AWS::Serverless-2016-10-31`
2. **SAM CLI** — Local development, testing, building, and deployment tool

**Where it fits:**
```
[SAM Template (serverless.yaml)]
        |
        | sam build
        v
[Built artifact with dependencies]
        |
        | sam deploy (or CloudFormation)
        v
[Lambda Functions + API Gateway + DynamoDB + ...]
```

**Key facts:**
- SAM templates ARE CloudFormation templates (with a SAM Transform)
- `Transform: AWS::Serverless-2016-10-31` converts SAM shorthand to full CloudFormation
- SAM CLI enables local Lambda execution (docker-based)
- SAM supports CodeDeploy integration for traffic shifting

---

## 2. Deep Dive

### SAM Resource Types

| SAM Type | Expands to CloudFormation |
|----------|--------------------------|
| `AWS::Serverless::Function` | Lambda Function + IAM Role + Event Source Mappings |
| `AWS::Serverless::Api` | API Gateway REST API |
| `AWS::Serverless::HttpApi` | API Gateway HTTP API (v2) |
| `AWS::Serverless::SimpleTable` | DynamoDB Table |
| `AWS::Serverless::Application` | Nested SAM application |
| `AWS::Serverless::LayerVersion` | Lambda Layer |
| `AWS::Serverless::StateMachine` | Step Functions State Machine |
| `AWS::Serverless::Connector` | IAM permissions between resources |

### SAM Function Globals

```yaml
# template.yaml
Transform: AWS::Serverless-2016-10-31

Globals:
  # Apply these properties to ALL functions in the template
  Function:
    Runtime: python3.11
    Timeout: 30
    MemorySize: 256
    Environment:
      Variables:
        STAGE: !Ref Stage
    Layers:
      - !Ref CommonLayer
    Tracing: Active  # Enable X-Ray

  Api:
    Cors:
      AllowMethods: "'GET,POST,PUT,DELETE,OPTIONS'"
      AllowHeaders: "'Content-Type,Authorization'"
      AllowOrigin: "'*'"
    Auth:
      DefaultAuthorizer: MyCognitoAuthorizer
```

### Complete SAM Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Serverless API Application

Parameters:
  Stage:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]

Globals:
  Function:
    Runtime: python3.11
    Timeout: 30
    MemorySize: 256
    Environment:
      Variables:
        TABLE_NAME: !Ref ProductsTable
        STAGE: !Ref Stage
    Tracing: Active
    Layers:
      - !Ref CommonDependenciesLayer

Resources:
  # === API Gateway ===
  ProductsApi:
    Type: AWS::Serverless::HttpApi
    Properties:
      StageName: !Ref Stage
      CorsConfiguration:
        AllowOrigins:
          - 'https://myapp.com'
        AllowMethods:
          - GET
          - POST
          - PUT
          - DELETE
      Auth:
        DefaultAuthorizer: CognitoAuthorizer
        Authorizers:
          CognitoAuthorizer:
            IdentitySource: $request.header.Authorization
            JwtConfiguration:
              Audience:
                - !Ref UserPoolClient
              Issuer: !Sub 'https://cognito-idp.${AWS::Region}.amazonaws.com/${UserPool}'

  # === Lambda Functions ===
  GetProductsFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub '${Stage}-get-products'
      Handler: products.get_products
      CodeUri: src/products/
      Description: "Get all products"
      Events:
        ApiEvent:
          Type: HttpApi
          Properties:
            ApiId: !Ref ProductsApi
            Path: /products
            Method: GET
      # Override globals for this function
      MemorySize: 512
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref ProductsTable
        - Statement:
            - Effect: Allow
              Action: ssm:GetParameter
              Resource: !Sub 'arn:aws:ssm:${AWS::Region}:${AWS::AccountId}:parameter/${Stage}/*'

  CreateProductFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: products.create_product
      CodeUri: src/products/
      Events:
        ApiEvent:
          Type: HttpApi
          Properties:
            ApiId: !Ref ProductsApi
            Path: /products
            Method: POST
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref ProductsTable

  ProcessOrderFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: orders.process_order
      CodeUri: src/orders/
      Events:
        # SQS trigger
        OrderQueue:
          Type: SQS
          Properties:
            Queue: !GetAtt OrdersQueue.Arn
            BatchSize: 10
            FunctionResponseTypes:
              - ReportBatchItemFailures
      Policies:
        - SQSPollerPolicy:
            QueueName: !GetAtt OrdersQueue.QueueName
        - DynamoDBCrudPolicy:
            TableName: !Ref OrdersTable

  NotificationFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: notifications.send
      CodeUri: src/notifications/
      Events:
        # SNS trigger
        OrderCreatedEvent:
          Type: SNS
          Properties:
            Topic: !Ref OrderCreatedTopic
        # EventBridge trigger
        DailyReport:
          Type: Schedule
          Properties:
            Schedule: rate(1 day)
            Name: DailyReportSchedule
            Description: "Generate daily report"
            Enabled: true

  # === Lambda Layer ===
  CommonDependenciesLayer:
    Type: AWS::Serverless::LayerVersion
    Properties:
      LayerName: common-dependencies
      Description: "Shared dependencies (boto3, requests, etc.)"
      ContentUri: layers/common/
      CompatibleRuntimes:
        - python3.11
        - python3.10
      RetentionPolicy: Retain  # Keep old versions

  # === DynamoDB Tables ===
  ProductsTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      TableName: !Sub '${Stage}-products'
      PrimaryKey:
        Name: ProductId
        Type: String
      SSESpecification:
        SSEEnabled: true

  # === SQS Queue ===
  OrdersQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub '${Stage}-orders'
      VisibilityTimeoutSeconds: 300
      MessageRetentionPeriod: 86400
      RedrivePolicy:
        deadLetterTargetArn: !GetAtt OrdersDLQ.Arn
        maxReceiveCount: 3

  OrdersDLQ:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub '${Stage}-orders-dlq'

  # === SNS Topic ===
  OrderCreatedTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Sub '${Stage}-order-created'

Outputs:
  ApiUrl:
    Description: API Gateway URL
    Value: !Sub 'https://${ProductsApi}.execute-api.${AWS::Region}.amazonaws.com/${Stage}'
  GetProductsFunctionArn:
    Description: Get Products Lambda ARN
    Value: !GetAtt GetProductsFunction.Arn
```

### SAM Policy Templates

SAM provides pre-built policy templates (shorthand for common IAM patterns):

```yaml
# Common SAM policy templates
Policies:
  - DynamoDBReadPolicy:          # Allow read from DynamoDB table
      TableName: !Ref MyTable
  - DynamoDBCrudPolicy:          # Allow CRUD on DynamoDB table
      TableName: !Ref MyTable
  - DynamoDBStreamReadPolicy:    # Allow read from DynamoDB stream
      TableName: !Ref MyTable
      StreamName: !GetAtt MyTable.StreamArn
  - SQSPollerPolicy:             # Allow polling SQS queue
      QueueName: !GetAtt MyQueue.QueueName
  - SQSSendMessagePolicy:        # Allow sending to SQS queue
      QueueName: !GetAtt MyQueue.QueueName
  - SNSPublishMessagePolicy:     # Allow publishing to SNS topic
      TopicName: !GetAtt MyTopic.TopicName
  - S3ReadPolicy:                # Allow read from S3 bucket
      BucketName: !Ref MyBucket
  - S3CrudPolicy:                # Allow CRUD on S3 bucket
      BucketName: !Ref MyBucket
  - VPCAccessPolicy: {}          # Allow Lambda VPC access
  - SSMParameterReadPolicy:      # Allow reading SSM parameters
      ParameterName: '/my/param/*'
  - KMSDecryptPolicy:            # Allow KMS decryption
      KeyId: !Ref MyKey
  - CloudWatchPutMetricPolicy: {} # Allow putting CloudWatch metrics
  - StepFunctionsExecutionPolicy: # Allow starting Step Functions
      StateMachineName: !GetAtt MyStateMachine.Name
```

### SAM Connectors

SAM Connectors automate IAM permission configuration between SAM resources:

```yaml
Resources:
  WriteFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      ...

  ProcessingTable:
    Type: AWS::DynamoDB::Table
    ...

  # Connector: WriteFunction can write to ProcessingTable
  WriteFunctionToTable:
    Type: AWS::Serverless::Connector
    Properties:
      Source:
        Id: WriteFunction
      Destination:
        Id: ProcessingTable
      Permissions:
        - Write
```

### SAM Deployment with CodeDeploy

SAM integrates with CodeDeploy for traffic shifting on Lambda deployments:

```yaml
DeploymentPreference:
  Type: Canary10Percent5Minutes
  Alarms:
    - !Ref FunctionErrorAlarm
  Hooks:
    PreTraffic: !Ref PreTrafficHook
    PostTraffic: !Ref PostTrafficHook
```

**Deployment preference types:**
- `AllAtOnce` — all traffic immediately
- `Canary10Percent5Minutes` — 10% for 5 min, then 100%
- `Canary10Percent30Minutes` — 10% for 30 min
- `Linear10PercentEvery1Minute` — linear shift
- `Linear10PercentEvery10Minutes` — linear shift (slower)
- Custom: `{Type: Canary, Percentage: 20, Interval: 10}`

---

## 3. Configuration & Code Examples

### SAM CLI Workflow

```bash
# Initialize a new SAM project
sam init --runtime python3.11 --name my-app

# Build (installs dependencies, packages code)
sam build

# Test locally
sam local invoke GetProductsFunction --event events/get-products.json

# Start local API Gateway
sam local start-api --port 3000

# Run unit tests with local Lambda
sam local invoke -e tests/events/create-product.json CreateProductFunction

# Generate sample events
sam local generate-event apigateway http-api-proxy

# Deploy (first time - guided)
sam deploy --guided

# Deploy (subsequent times)
sam deploy

# Validate template
sam validate

# View logs
sam logs -n GetProductsFunction --stack-name my-app --tail

# Delete stack
sam delete
```

### samconfig.toml (Deployment Configuration)

```toml
version = 0.1

[default.build.parameters]
use_container = true  # Build in Docker container

[default.deploy.parameters]
stack_name = "my-serverless-app"
s3_bucket = "my-sam-deployment-bucket"
s3_prefix = "my-app"
region = "us-east-1"
confirm_changeset = true
capabilities = "CAPABILITY_IAM CAPABILITY_AUTO_EXPAND"
parameter_overrides = "Stage=prod"

[staging.deploy.parameters]
stack_name = "my-serverless-app-staging"
parameter_overrides = "Stage=staging"

[prod.deploy.parameters]
stack_name = "my-serverless-app-prod"
parameter_overrides = "Stage=prod"
confirm_changeset = true
```

### Complete buildspec.yml for SAM Pipeline

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.11
    commands:
      - pip install aws-sam-cli
      - pip install pytest pytest-mock moto boto3

  pre_build:
    commands:
      - echo Running unit tests...
      - python -m pytest tests/unit/ -v --junitxml=unit-tests.xml
      - sam validate --template template.yaml

  build:
    commands:
      - echo Building SAM application...
      - sam build --use-container
      
  post_build:
    commands:
      - echo Packaging SAM application...
      - sam package
          --output-template-file packaged.yaml
          --s3-bucket $DEPLOYMENT_BUCKET
          --s3-prefix $CODEBUILD_BUILD_NUMBER
      
      # Extract packaged template path for CodePipeline
      - echo Done packaging

artifacts:
  files:
    - packaged.yaml
    - samconfig.toml

reports:
  UnitTests:
    files: [unit-tests.xml]
    file-format: JUNITXML
```

---

## 4. DevOps Use Cases

### Use Case 1: SAM in CodePipeline

```
Source (CodeCommit)
    |
Build (CodeBuild: sam build + sam package → packaged.yaml artifact)
    |
Deploy Dev (CloudFormation: deploy packaged.yaml)
    |
Integration Tests (CodeBuild)
    |
Manual Approval
    |
Deploy Prod (CloudFormation: deploy packaged.yaml with --parameter-overrides Stage=prod)
```

### Use Case 2: Lambda Canary with Automatic Rollback

```yaml
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Handler: index.handler
    CodeUri: .
    AutoPublishAlias: live  # Automatically create version + alias
    DeploymentPreference:
      Type: Canary10Percent5Minutes
      Alarms:
        - !Ref MyFunctionErrorAlarm

MyFunctionErrorAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: my-function-errors
    MetricName: Errors
    Namespace: AWS/Lambda
    Dimensions:
      - Name: FunctionName
        Value: !Ref MyFunction
    Statistic: Sum
    Period: 60
    EvaluationPeriods: 1
    Threshold: 5
    ComparisonOperator: GreaterThanThreshold
```

---

## 5. Integration Points

| Service | SAM Integration |
|---------|----------------|
| **Lambda** | Primary compute; SAM manages versions, aliases |
| **API Gateway** | REST and HTTP APIs via event sources |
| **DynamoDB** | SimpleTable and full DynamoDB integration |
| **SQS/SNS** | Event sources for functions |
| **EventBridge** | Schedule and rule-based event triggers |
| **CodeDeploy** | Traffic shifting via DeploymentPreference |
| **CloudFormation** | SAM templates transform to CFN templates |
| **CodePipeline** | CI/CD pipeline for SAM apps |
| **X-Ray** | Tracing enabled via `Tracing: Active` |

---

## 6. Exam Traps & Tips

### Trap 1: SAM = CloudFormation Transform
- SAM templates ARE CloudFormation templates
- The `Transform: AWS::Serverless-2016-10-31` line tells CloudFormation to use the SAM macro
- You need `CAPABILITY_AUTO_EXPAND` when deploying SAM templates via CloudFormation/CLI

### Trap 2: sam build vs sam package
- `sam build` — compiles code + installs dependencies (local)
- `sam package` — uploads artifacts to S3, generates packaged template with S3 URLs
- Both are needed before deployment

### Trap 3: AutoPublishAlias + DeploymentPreference
- `AutoPublishAlias` creates a Lambda alias and new version on each deploy
- `DeploymentPreference` uses CodeDeploy to shift traffic between old and new alias
- Without `AutoPublishAlias`, `DeploymentPreference` doesn't work

### Trap 4: Globals Apply to All Functions
- `Globals.Function` properties apply to ALL functions in the template
- Individual function properties OVERRIDE globals (not additive for most properties)
- Exception: `Layers` is additive — function layers + global layers are combined

### Trap 5: SAM Local vs. Production
- `sam local invoke` runs Lambda in a local Docker container
- Useful for development but doesn't perfectly replicate all AWS service integrations
- Environment variables, IAM, and service calls need to be mocked or handled differently

### Tip: SAM Policy Templates vs. Inline IAM
- SAM policy templates are shorthand for common IAM patterns
- They're expanded to full IAM policies during synthesis
- Use them for standard patterns (DynamoDBCrudPolicy, S3ReadPolicy, etc.)
- Use inline `Statement` for custom permissions

---

## 7. Practice Questions

**Q1.** A team uses SAM to deploy a serverless API. After deploying, they realize the Lambda function needs to write to a DynamoDB table. The function currently has no DynamoDB permissions. What is the MOST efficient way to add these permissions in the SAM template?

A) Create a standalone IAM policy and attach it to the Lambda function's role  
B) Add the function's execution role ARN to the DynamoDB table's resource-based policy  
C) Add `DynamoDBCrudPolicy: {TableName: !Ref MyTable}` to the function's `Policies` property  
D) Create a new IAM role with DynamoDB permissions and assign it to the Lambda function

**Answer: C**  
*Explanation:* SAM provides built-in policy templates like `DynamoDBCrudPolicy` that automatically generate the correct IAM permissions. This is more concise than creating a full IAM role/policy (A or D) and follows the principle of least-privilege. SAM policy templates expand to fully valid IAM policies during CloudFormation synthesis.

---

**Q2.** A SAM application needs to deploy Lambda functions with a 10% traffic canary for 30 minutes, with automatic rollback if the error rate exceeds a threshold. Which SAM configuration enables this?

A) Add `TrafficShifting: Canary10Percent30Minutes` to the function's Properties  
B) Add `DeploymentPreference.Type: Canary10Percent30Minutes` and reference a CloudWatch Alarm in `DeploymentPreference.Alarms`  
C) Use CodeDeploy directly with a separate deployment configuration  
D) Set `AutoPublishAlias: live` and configure a Route 53 weighted record

**Answer: B**  
*Explanation:* SAM's `DeploymentPreference` integrates with CodeDeploy. Setting `Type: Canary10Percent30Minutes` implements a 10% canary for 30 minutes before shifting 100% traffic. Adding `Alarms: [!Ref MyAlarm]` causes CodeDeploy to automatically roll back if the alarm triggers. `AutoPublishAlias` is also required for DeploymentPreference to work.

---

**Q3.** When running `sam deploy` for the first time on a SAM template, the deployment fails with "Requires capabilities: [CAPABILITY_AUTO_EXPAND]". Why is this required?

A) SAM templates create IAM resources with named roles  
B) SAM templates use CloudFormation macros (the AWS::Serverless transform) which expands SAM shorthand into full CloudFormation resources  
C) The SAM template contains nested stacks  
D) SAM templates use CloudFormation drift detection features

**Answer: B**  
*Explanation:* The `Transform: AWS::Serverless-2016-10-31` directive uses a CloudFormation macro that transforms SAM resource types into standard CloudFormation resources. Any template using CloudFormation macros requires `CAPABILITY_AUTO_EXPAND`. This allows CloudFormation to process the macro expansion.

---

**Q4.** A Lambda function in a SAM template needs to be triggered by both an HTTP API endpoint AND an SQS queue. How is this configured?

A) Create two separate Lambda functions with different event sources  
B) Configure multiple entries under the function's `Events` property — one for `HttpApi` and one for `SQS`  
C) Use EventBridge to bridge both sources to a single Lambda  
D) Create separate EventSourceMappings manually outside SAM

**Answer: B**  
*Explanation:* A SAM function can have multiple entries in its `Events` property, each with a different event source type. SAM generates the appropriate event source mappings, API routes, and trigger configurations for each event. You can mix HTTP API, SQS, SNS, Schedule, DynamoDB streams, and other event sources on the same function.

---

**Q5.** A team uses `Globals` in their SAM template to set `Runtime: python3.11` for all functions. One function needs to use `nodejs18.x`. How should this be handled?

A) Remove the global runtime setting and add it to each function individually  
B) Add `Runtime: nodejs18.x` directly to that function's Properties — it overrides the global setting  
C) Create a separate SAM template for the Node.js function  
D) Use a Lambda Layer to convert the Python runtime to Node.js

**Answer: B**  
*Explanation:* Properties defined directly on a function in SAM override the global settings for that function. Adding `Runtime: nodejs18.x` to the specific function's Properties overrides the global `python3.11` setting for that function only, while all other functions continue to use the global runtime.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- SAM = CloudFormation + `Transform: AWS::Serverless-2016-10-31`
- SAM templates require `CAPABILITY_AUTO_EXPAND` when deploying via CLI/CloudFormation
- `sam build` = compile + dependencies; `sam package` = upload to S3 + generate packaged template
- `AutoPublishAlias` + `DeploymentPreference` = CodeDeploy traffic shifting
- SAM policy templates = shorthand for common IAM patterns (DynamoDBCrudPolicy, etc.)
- `Globals.Function` applies to all functions; function-level properties override globals
- `Globals.Function.Layers` = additive (combined with function-level layers)
- `sam local invoke` = run Lambda in Docker locally

### SAM vs. CDK vs. CloudFormation

| Scenario | Prefer |
|----------|--------|
| Serverless-heavy application (Lambda + API GW + DynamoDB) | SAM |
| General AWS infrastructure | CDK or CloudFormation |
| Local Lambda development/testing | SAM CLI |
| Complex infrastructure with loops/conditions | CDK |
| Canary deployments for Lambda | SAM DeploymentPreference |
| Organization-wide infrastructure | CloudFormation StackSets |

### SAM CLI Quick Reference
```
sam init         # Create new project
sam build        # Build application
sam validate     # Validate template
sam local invoke # Test Lambda locally
sam local start-api # Start local API Gateway
sam deploy       # Deploy to AWS
sam logs         # View Lambda logs
sam delete       # Delete stack
```
