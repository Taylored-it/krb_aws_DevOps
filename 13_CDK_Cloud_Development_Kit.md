# 13 - AWS Cloud Development Kit (CDK)

## 1. Overview

The AWS Cloud Development Kit (CDK) is an **open-source IaC framework** that allows you to define cloud infrastructure using familiar programming languages (TypeScript, Python, Java, C#, Go) instead of YAML/JSON. CDK synthesizes into CloudFormation templates, giving you all of CloudFormation's benefits with the power of a real programming language.

**CDK vs. CloudFormation:**
```
Developer writes Python/TypeScript/Java code
        |
        | cdk synth
        v
CloudFormation template (YAML/JSON generated)
        |
        | cdk deploy (or CloudFormation API)
        v
AWS Resources
```

**Why CDK?**
- Loops, conditionals, functions — no more copy-pasting YAML
- IDE support: autocomplete, type checking, refactoring
- Object-oriented: reuse components with inheritance/composition
- Unit testing infrastructure before deployment
- Higher-level abstractions (L2, L3 constructs)

---

## 2. Deep Dive

### CDK Core Concepts

**App:** The root of the CDK construct tree
**Stack:** Maps to a CloudFormation stack; unit of deployment
**Construct:** A cloud component (VPC, Lambda function, etc.)
**Environment:** Account + Region combination

```
App
└── Stack (maps to CFN stack)
    └── Constructs (VPC, Lambda, S3, etc.)
        └── Sub-constructs (Subnets, Security Groups)
```

### Construct Levels (L1, L2, L3)

**L1 Constructs (Cfn prefix):** Direct 1:1 mapping to CloudFormation resources
- `CfnBucket`, `CfnFunction`, `CfnStack`
- Maximum control, minimum abstraction
- Requires explicit configuration of everything

```python
# L1 construct - directly maps to CloudFormation
from aws_cdk import aws_s3 as s3

bucket = s3.CfnBucket(self, "MyBucket",
    bucket_name="my-bucket",
    versioning_configuration=s3.CfnBucket.VersioningConfigurationProperty(
        status="Enabled"
    )
)
```

**L2 Constructs:** High-level constructs with sensible defaults and helper methods
- `Bucket`, `Function`, `Vpc`, `Table`
- Automatically generates many sub-resources (security groups, roles, etc.)
- More opinionated — follows best practices

```python
# L2 construct - opinionated, helper methods
from aws_cdk import aws_s3 as s3, aws_lambda as lambda_

bucket = s3.Bucket(self, "MyBucket",
    versioned=True,
    encryption=s3.BucketEncryption.S3_MANAGED,
    removal_policy=cdk.RemovalPolicy.DESTROY
)

fn = lambda_.Function(self, "MyFunction",
    runtime=lambda_.Runtime.PYTHON_3_11,
    handler="index.handler",
    code=lambda_.Code.from_asset("lambda"),
    memory_size=256,
    timeout=cdk.Duration.seconds(30)
)

# Grant permissions (helper method) - automatically creates IAM policy
bucket.grant_read_write(fn)
```

**L3 Constructs (Patterns):** High-level patterns combining multiple services
- `aws_ecs_patterns.ApplicationLoadBalancedFargateService`
- `aws_apigatewayv2_integrations.HttpLambdaIntegration`
- Encode best practices for common architectures

```python
# L3 construct - entire pattern
from aws_cdk import aws_ecs_patterns as ecs_patterns, aws_ecs as ecs

service = ecs_patterns.ApplicationLoadBalancedFargateService(self, "MyService",
    cluster=cluster,
    memory_limit_mib=1024,
    cpu=512,
    desired_count=3,
    task_image_options=ecs_patterns.ApplicationLoadBalancedTaskImageOptions(
        image=ecs.ContainerImage.from_registry("nginx"),
        container_port=80
    )
)
# This creates: ALB, Target Group, ECS Service, Task Definition, Security Groups, IAM Roles
```

### CDK Application Structure

```
my-cdk-app/
├── app.py (or bin/app.ts for TypeScript)
├── my_cdk_app/
│   ├── __init__.py
│   ├── my_stack.py       # Stack definition
│   └── constructs/       # Custom constructs
│       └── vpc_construct.py
├── tests/
│   ├── unit/
│   │   └── test_my_stack.py
│   └── integration/
├── cdk.json              # CDK configuration
├── requirements.txt
└── cdk.out/              # Synthesized CloudFormation templates
```

### CDK CLI Commands

```bash
cdk init app --language python  # Initialize new CDK project
cdk synth                        # Synthesize CloudFormation templates
cdk diff                         # Show diff between deployed and local
cdk deploy                       # Deploy the stack
cdk deploy --all                 # Deploy all stacks
cdk destroy                      # Destroy the stack
cdk ls                           # List all stacks
cdk bootstrap                    # Bootstrap CDK in account/region
```

### CDK Bootstrap

Before deploying CDK apps, you must bootstrap the account/region:

```bash
# Bootstrap current account/region
cdk bootstrap aws://ACCOUNT-ID/REGION

# Bootstrap with trust for CI/CD pipeline
cdk bootstrap --trust PIPELINE-ACCOUNT-ID \
  --cloudformation-execution-policies arn:aws:iam::aws:policy/AdministratorAccess \
  aws://TARGET-ACCOUNT/REGION
```

**Bootstrap creates:**
- `CDKToolkit` CloudFormation stack
- S3 bucket (staging for assets)
- ECR repository (for Docker images)
- IAM roles (for CDK deployments)

### CDK Pipelines

CDK Pipelines is a self-mutating CI/CD pipeline built on CodePipeline:

```python
from aws_cdk import pipelines

class MyPipelineStack(Stack):
    def __init__(self, scope, id, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        pipeline = pipelines.CodePipeline(self, "Pipeline",
            pipeline_name="MyPipeline",
            cross_account_keys=True,  # For cross-account deployments
            synth=pipelines.ShellStep("Synth",
                input=pipelines.CodePipelineSource.connection(
                    "myorg/myrepo", "main",
                    connection_arn="arn:aws:codestar-connections:..."
                ),
                commands=[
                    "pip install -r requirements.txt",
                    "npm install -g aws-cdk",
                    "cdk synth"
                ]
            )
        )
        
        # Dev stage
        dev = MyApplicationStage(self, "Dev",
            env=cdk.Environment(account="111111111111", region="us-east-1")
        )
        dev_stage = pipeline.add_stage(dev)
        
        # Add tests to the dev stage
        dev_stage.add_step(pipelines.ShellStep("TestDev",
            env_from_cfn_outputs={
                "ENDPOINT": dev.load_balancer_address
            },
            commands=["curl -f $ENDPOINT"]
        ))
        
        # Prod stage with manual approval
        prod = MyApplicationStage(self, "Prod",
            env=cdk.Environment(account="222222222222", region="us-east-1")
        )
        pipeline.add_stage(prod,
            pre=[pipelines.ManualApprovalStep("ApproveProd")]
        )
```

### CDK Aspects

Aspects are a way to apply operations to ALL constructs in a scope — like a visitor pattern. Use for:
- Applying tags to all resources
- Adding encryption to all S3 buckets
- Enforcing naming conventions

```python
from aws_cdk import IAspect
import jsii

@jsii.implements(IAspect)
class TagAllResources:
    def visit(self, node):
        if isinstance(node, CfnResource):
            Tags.of(node).add("ManagedBy", "CDK")
            Tags.of(node).add("Team", "platform")

# Apply aspect to entire app
cdk.Aspects.of(app).add(TagAllResources())
```

### CDK Testing

```python
# tests/unit/test_my_stack.py
import aws_cdk as cdk
from aws_cdk import assertions
from my_cdk_app.my_stack import MyStack

def test_s3_bucket_created():
    app = cdk.App()
    stack = MyStack(app, "TestStack")
    template = assertions.Template.from_stack(stack)
    
    # Assert bucket exists with versioning
    template.has_resource_properties("AWS::S3::Bucket", {
        "VersioningConfiguration": {
            "Status": "Enabled"
        }
    })

def test_lambda_has_correct_runtime():
    app = cdk.App()
    stack = MyStack(app, "TestStack")
    template = assertions.Template.from_stack(stack)
    
    template.has_resource_properties("AWS::Lambda::Function", {
        "Runtime": "python3.11"
    })

def test_resource_count():
    app = cdk.App()
    stack = MyStack(app, "TestStack")
    template = assertions.Template.from_stack(stack)
    
    template.resource_count_is("AWS::SQS::Queue", 2)

def test_iam_policy_allows_s3_read():
    app = cdk.App()
    stack = MyStack(app, "TestStack")
    template = assertions.Template.from_stack(stack)
    
    template.has_resource_properties("AWS::IAM::Policy", {
        "PolicyDocument": {
            "Statement": assertions.Match.array_with([
                assertions.Match.object_like({
                    "Action": ["s3:GetObject", "s3:ListBucket"],
                    "Effect": "Allow"
                })
            ])
        }
    })
```

---

## 3. Configuration & Code Examples

### Complete CDK Stack: ECS Fargate + ALB

```python
from aws_cdk import (
    Stack, Duration, RemovalPolicy,
    aws_ec2 as ec2,
    aws_ecs as ecs,
    aws_ecs_patterns as ecs_patterns,
    aws_ecr as ecr,
    aws_logs as logs,
)
from constructs import Construct

class ApplicationStack(Stack):
    def __init__(self, scope: Construct, id: str, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        # VPC
        vpc = ec2.Vpc(self, "AppVpc",
            max_azs=2,
            nat_gateways=1,
            subnet_configuration=[
                ec2.SubnetConfiguration(
                    name="Public",
                    subnet_type=ec2.SubnetType.PUBLIC,
                    cidr_mask=24
                ),
                ec2.SubnetConfiguration(
                    name="Private",
                    subnet_type=ec2.SubnetType.PRIVATE_WITH_EGRESS,
                    cidr_mask=24
                )
            ]
        )
        
        # ECS Cluster
        cluster = ecs.Cluster(self, "AppCluster",
            vpc=vpc,
            container_insights=True
        )
        
        # ECR Repository
        repo = ecr.Repository(self, "AppRepo",
            repository_name="my-application",
            removal_policy=RemovalPolicy.RETAIN
        )
        
        # Log group
        log_group = logs.LogGroup(self, "AppLogs",
            log_group_name="/ecs/my-application",
            retention=logs.RetentionDays.ONE_MONTH,
            removal_policy=RemovalPolicy.DESTROY
        )
        
        # Fargate service with ALB (L3 pattern)
        fargate_service = ecs_patterns.ApplicationLoadBalancedFargateService(
            self, "AppService",
            cluster=cluster,
            cpu=512,
            memory_limit_mib=1024,
            desired_count=2,
            task_image_options=ecs_patterns.ApplicationLoadBalancedTaskImageOptions(
                image=ecs.ContainerImage.from_ecr_repository(repo, "latest"),
                container_port=8080,
                log_driver=ecs.LogDrivers.aws_logs(
                    stream_prefix="app",
                    log_group=log_group
                ),
                environment={
                    "NODE_ENV": "production"
                }
            ),
            public_load_balancer=True,
            listener_port=443
        )
        
        # Auto Scaling
        scaling = fargate_service.service.auto_scale_task_count(max_capacity=10)
        scaling.scale_on_cpu_utilization("CpuScaling",
            target_utilization_percent=70,
            scale_in_cooldown=Duration.seconds(60),
            scale_out_cooldown=Duration.seconds(60)
        )
        
        # Health check
        fargate_service.target_group.configure_health_check(
            path="/health",
            healthy_http_codes="200"
        )
```

### CDK Context and Parameters

```python
# In stack code, read context values (from cdk.json or command line)
environment = self.node.try_get_context("environment") or "dev"
region = self.node.try_get_context("region") or "us-east-1"

# cdk.json
{
  "context": {
    "environment": "prod",
    "region": "us-east-1",
    "@aws-cdk/aws-s3:serverAccessLogsUseBucketPolicy": true
  }
}

# Command line
cdk deploy -c environment=prod -c region=us-east-1
```

### Custom Construct (Reusable Component)

```python
from aws_cdk import aws_s3 as s3, aws_kms as kms, RemovalPolicy
from constructs import Construct

class SecureS3Bucket(Construct):
    """Opinionated S3 bucket with company security standards"""
    
    def __init__(self, scope: Construct, id: str, bucket_name: str, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        # Company standard: always use CMK encryption
        self.key = kms.Key(self, "BucketKey",
            description=f"KMS key for {bucket_name}",
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN
        )
        
        self.bucket = s3.Bucket(self, "Bucket",
            bucket_name=bucket_name,
            encryption=s3.BucketEncryption.KMS,
            encryption_key=self.key,
            versioned=True,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            enforce_ssl=True,
            removal_policy=RemovalPolicy.RETAIN
        )
    
    def grant_read(self, identity):
        return self.bucket.grant_read(identity)
    
    def grant_read_write(self, identity):
        return self.bucket.grant_read_write(identity)


# Usage in stack
class MyStack(Stack):
    def __init__(self, scope, id, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        # Use custom construct — always gets company security standards
        data_bucket = SecureS3Bucket(self, "DataBucket",
            bucket_name="my-company-data"
        )
        data_bucket.grant_read_write(my_lambda_function)
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Account CDK Deployment

```python
# Define environments
dev_env = cdk.Environment(account="111111111111", region="us-east-1")
prod_env = cdk.Environment(account="222222222222", region="us-east-1")

# Create stacks targeting specific accounts
NetworkStack(app, "DevNetwork", env=dev_env)
NetworkStack(app, "ProdNetwork", env=prod_env)

# Deploy all: cdk deploy --all
# Bootstrap both accounts first:
# cdk bootstrap aws://111111111111/us-east-1
# cdk bootstrap aws://222222222222/us-east-1 --trust PIPELINE_ACCOUNT
```

### Use Case 2: CDK Unit Tests in CI/CD

```yaml
# buildspec.yml for CDK project
version: 0.2
phases:
  install:
    commands:
      - pip install -r requirements.txt
      - npm install -g aws-cdk
  build:
    commands:
      - python -m pytest tests/unit/ -v
      - cdk synth --all > /dev/null  # Ensure synthesis succeeds
      - cfn-nag cdk.out/*.template.json  # Security scan generated templates
  post_build:
    commands:
      - cdk deploy --all --require-approval never
```

---

## 5. Integration Points

| Service | CDK Integration |
|---------|----------------|
| **CloudFormation** | CDK synthesizes to CFN templates |
| **CodePipeline** | CDK Pipelines builds self-mutating pipelines |
| **CodeBuild** | Runs `cdk synth` and `cdk deploy` |
| **S3** | Staging bucket for CDK assets (bootstrapped) |
| **ECR** | Docker asset repository (bootstrapped) |
| **IAM** | CDK creates roles automatically for L2/L3 constructs |
| **Systems Manager** | Context lookup via SSM |

---

## 6. Exam Traps & Tips

### Trap 1: CDK vs. CloudFormation
- CDK compiles TO CloudFormation — all CDK deployments are CloudFormation under the hood
- CDK doesn't bypass CloudFormation; it generates templates and deploys them
- `cdk synth` = CloudFormation template generation; `cdk deploy` = CloudFormation stack update

### Trap 2: Bootstrap Required
- CDK requires bootstrapping each account/region before deployment
- Bootstrap creates the CDKToolkit stack with S3, ECR, and IAM resources
- For cross-account deployments, target accounts must trust the pipeline account in bootstrap

### Trap 3: L1 vs. L2 vs. L3
- L1 = `Cfn` prefix, direct CloudFormation, maximum control
- L2 = Standard constructs, best practices, helper methods (grant*, add*, etc.)
- L3 = Patterns (multiple services combined)
- The exam may ask which level provides "sensible defaults" = L2

### Trap 4: CDK Escape Hatches
- Sometimes you need L1 access from L2 constructs
- Use `escape hatches` to access underlying CFN resource:
  ```python
  cfn_bucket = bucket.node.default_child  # Access the L1 CfnBucket
  cfn_bucket.add_property_override("VersioningConfiguration.Status", "Enabled")
  ```

### Trap 5: CDK Context Lookup
- Context lookups (VPC ID, AZ lists) happen at synthesis time, not deploy time
- First run: context is empty, CDK looks up values and caches in `cdk.context.json`
- Subsequent runs use cached values (commit `cdk.context.json` to version control)

### Tip: CDK Diff Before Deploy
- Always run `cdk diff` before `cdk deploy` in production
- Shows what CloudFormation changes will be made
- Equivalent to CloudFormation change sets

---

## 7. Practice Questions

**Q1.** A DevOps team uses CDK to define infrastructure. They want to ensure that all S3 buckets created by any CDK construct in their application automatically have server-side encryption enabled. What is the MOST efficient way to enforce this?

A) Add encryption configuration to every individual `s3.Bucket` construct manually  
B) Create a custom L2 construct that wraps `s3.Bucket` and always enables encryption  
C) Use CDK Aspects to visit all `CfnBucket` resources and add encryption configuration  
D) Use AWS Config rules to detect and remediate non-encrypted buckets after deployment

**Answer: C**  
*Explanation:* CDK Aspects provide a way to apply operations to all constructs of a given type in a scope. By creating an Aspect that implements `IAspect.visit()`, you can check if a node is a `CfnBucket` and add encryption configuration. Apply the Aspect to the entire App or Stack to affect all S3 buckets. This is more efficient than option B (would require all teams to use custom construct) or A (manual and error-prone).

---

**Q2.** A CDK application in a tooling account needs to deploy resources to a production account. The `cdk deploy` command fails with "Bootstrap stack not found in production account." What is the required step?

A) Run `cdk bootstrap` in the tooling account only — it handles all target accounts  
B) Run `cdk bootstrap` in the production account with `--trust` pointing to the tooling account's CDK execution role  
C) Create the CDKToolkit CloudFormation stack manually in the production account  
D) Add a `crossAccountKeys: true` property to the CDK pipeline configuration

**Answer: B**  
*Explanation:* Each account/region where CDK deploys must be bootstrapped. For cross-account deployments, the target account (production) must be bootstrapped with `--trust TOOLING-ACCOUNT-ID` so the tooling account's CDK roles can deploy to it. The `--cloudformation-execution-policies` flag controls what CloudFormation can do in the target account.

---

**Q3.** A CDK developer uses an L2 construct `s3.Bucket` and calls `bucket.grant_read(myLambda)`. What does this automatically generate in the CloudFormation template?

A) A bucket policy only  
B) An IAM policy with S3 read permissions attached to the Lambda's execution role  
C) An IAM role with S3 read permissions assigned to the Lambda  
D) An S3 access point

**Answer: B**  
*Explanation:* The `grant_read()` method on L2 constructs is a helper that automatically generates the appropriate IAM policy statement (allowing `s3:GetObject`, `s3:ListBucket`) and attaches it to the Lambda function's execution role. This is the primary benefit of L2 constructs — they handle IAM plumbing automatically following least-privilege principles.

---

**Q4.** A CDK Pipelines self-mutating pipeline is set up. The team changes the pipeline structure (adds a new deploy stage). What happens when this change is pushed to the main branch?

A) Nothing — CDK Pipelines only manages application deployment, not the pipeline itself  
B) The pipeline runs the UpdatePipeline step first, which deploys the new pipeline definition, then re-runs the updated pipeline to deploy the application  
C) The team must manually run `cdk deploy` to update the pipeline  
D) CloudFormation drift detection detects the pipeline change and updates it automatically

**Answer: B**  
*Explanation:* CDK Pipelines includes a built-in `UpdatePipeline` stage (self-mutation) that runs `cdk deploy` on the pipeline stack whenever the pipeline code changes. This happens before application deployment stages. The updated pipeline then runs from the beginning with the new structure to deploy the application. This makes the pipeline "self-managing."

---

**Q5.** A CDK team wants to run unit tests on their CDK code to verify that specific AWS resources are created with the correct configurations. Which CDK module provides this testing capability?

A) `aws_cdk.assertions`  
B) `aws_cdk.testing`  
C) `aws_cdk.cfnspec`  
D) `aws_cdk.cloud_assembly_schema`

**Answer: A**  
*Explanation:* `aws_cdk.assertions` is the CDK assertions library that provides `Template.from_stack()` and methods like `has_resource_properties()`, `resource_count_is()`, and `has_output()` for testing CDK stacks. It checks the synthesized CloudFormation template against expected configurations. This enables unit testing of infrastructure without deploying it.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CDK synthesizes to CloudFormation — all deployments are CloudFormation under the hood
- L1 = `Cfn` prefix, exact CFN mapping; L2 = best practices + helpers; L3 = full patterns
- `grant_*()` methods on L2 constructs automatically create least-privilege IAM policies
- Bootstrap is required per account/region: `cdk bootstrap aws://ACCOUNT/REGION`
- Cross-account deploy: target account bootstrapped with `--trust PIPELINE_ACCOUNT`
- CDK Pipelines = self-mutating pipeline that updates itself when CDK code changes
- CDK Aspects = visit all constructs in scope to apply cross-cutting concerns
- `cdk.assertions` module for unit testing synthesized templates
- `cdk diff` = equivalent to CloudFormation change set

### Decision: CDK vs. CloudFormation

| Scenario | Prefer |
|----------|--------|
| Complex logic (loops, conditions) | CDK |
| Simple, static infrastructure | Either |
| Team knows Python/TypeScript | CDK |
| Team knows YAML only | CloudFormation |
| Reusable construct libraries | CDK (custom constructs) |
| Maximum portability (no build step) | CloudFormation |
| Unit testing infrastructure | CDK (assertions) |
| Existing CloudFormation templates | CloudFormation (or migrate) |
