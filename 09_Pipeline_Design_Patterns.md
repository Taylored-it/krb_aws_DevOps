# 09 - Pipeline Design Patterns

## 1. Overview

Pipeline design patterns are reusable architectural approaches for structuring CI/CD workflows. The DOP-C02 exam heavily tests your ability to design pipelines that are efficient, secure, scalable, and appropriate for different organizational models. Understanding these patterns and when to apply them is critical.

**Core pipeline design concerns:**
- Single vs. multi-account pipelines
- Trunk-based vs. feature-branch workflows
- Monorepo vs. polyrepo strategies
- Pipeline as Code (PaC)
- Self-mutating pipelines
- Cross-account and cross-region deployments
- Artifact promotion patterns

---

## 2. Deep Dive

### Pattern 1: Simple Linear Pipeline

The most basic pattern — linear sequence of stages:

```
Source → Build → Test → Deploy(Dev) → Test(Dev) → Deploy(Staging) → 
Test(Staging) → Approve → Deploy(Prod) → Smoke Tests
```

**When to use:** Single application, single team, moderate risk tolerance

### Pattern 2: Multi-Account Pipeline (Recommended for Enterprise)

```
┌─────────────────────────────────────────────────────┐
│                    Tooling Account                   │
│  [CodePipeline] → [CodeBuild] → [Artifact S3]       │
│       │                                              │
│       │ Assume cross-account role                    │
└───────┼──────────────────────────────────────────────┘
        │
   ┌────┴────┐         ┌──────────┐       ┌──────────┐
   │   Dev   │ ──────► │ Staging  │ ────► │  Prod    │
   │ Account │         │ Account  │       │ Account  │
   └─────────┘         └──────────┘       └──────────┘
```

**Benefits:**
- Blast radius isolation (prod failure doesn't affect tooling)
- Least-privilege IAM (prod role only accessible after human approval)
- Clear audit trail per account
- Cost allocation per environment

**Requirements:**
- Cross-account IAM roles in each target account
- KMS key policy allowing cross-account artifact decryption
- S3 artifact bucket policy with cross-account access

### Pattern 3: Fan-Out (Deploy to Multiple Regions/Accounts Simultaneously)

```
Build → Test → [Deploy US-East-1] 
                [Deploy EU-West-1]   ← Parallel
                [Deploy AP-Southeast-1]
```

**Implementation:** Multiple CodePipeline deploy actions with same `RunOrder` pointing to different regions/accounts.

**When to use:** Global applications requiring simultaneous regional deployment, compliance requirements

```yaml
# CloudFormation: Cross-region deploy actions
- Name: Deploy
  Actions:
    - Name: DeployUSEast1
      ActionTypeId:
        Category: Deploy
        Owner: AWS
        Provider: CloudFormation
        Version: '1'
      Region: us-east-1
      RoleArn: !Sub 'arn:aws:iam::${ProdAccountId}:role/DeployRole'
      Configuration:
        StackName: MyApp-Production
        ActionMode: CREATE_UPDATE
        TemplatePath: BuildOutput::template-packaged.yaml
      RunOrder: 1
    
    - Name: DeployEUWest1
      ActionTypeId:
        Category: Deploy
        Owner: AWS
        Provider: CloudFormation
        Version: '1'
      Region: eu-west-1
      RoleArn: !Sub 'arn:aws:iam::${ProdAccountId}:role/DeployRole-EU'
      Configuration:
        StackName: MyApp-Production
        ActionMode: CREATE_UPDATE
        TemplatePath: BuildOutput::template-packaged.yaml
      RunOrder: 1  # Same RunOrder = parallel
```

### Pattern 4: Pipeline as Code (PaC)

Define your entire pipeline in CloudFormation/CDK/Terraform. Benefits:
- Pipeline definition is version-controlled
- New environments/accounts get identical pipelines
- Changes to pipeline are reviewed like code

**CDK Pipelines pattern (self-mutating):**

```python
from aws_cdk import (
    pipelines as pipelines,
    aws_codepipeline_actions as cpactions,
)

class MyPipelineStack(Stack):
    def __init__(self, scope, id, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        pipeline = pipelines.CodePipeline(
            self, "Pipeline",
            synth=pipelines.ShellStep(
                "Synth",
                input=pipelines.CodePipelineSource.connection(
                    "myorg/myrepo", "main",
                    connection_arn="arn:aws:codestar-connections:..."
                ),
                commands=[
                    "npm ci",
                    "npm run build",
                    "npx cdk synth"
                ]
            )
        )
        
        # Deploy to staging
        staging = MyApplicationStage(self, "Staging",
            env={"account": "111111111111", "region": "us-east-1"}
        )
        staging_stage = pipeline.add_stage(staging)
        staging_stage.add_step(
            pipelines.ShellStep("IntegrationTests",
                commands=["python -m pytest tests/integration/"]
            )
        )
        
        # Manual approval
        prod = MyApplicationStage(self, "Production",
            env={"account": "222222222222", "region": "us-east-1"}
        )
        pipeline.add_stage(prod, pre=[
            pipelines.ManualApprovalStep("ApproveProduction")
        ])
```

**Self-mutating pipeline:** The pipeline modifies itself when the CDK code changes. On first run, it deploys the pipeline definition, then re-runs to deploy the application.

### Pattern 5: Trunk-Based Development

```
main ──────────────────────────────────────────►
      ↑          ↑          ↑
      │          │          │
  feature/A  feature/B  hotfix/C
  (short-lived, < 2 days)
```

**Pipeline behavior:**
- Short-lived feature branches → unit tests on commit
- Merge to main → full integration/staging pipeline
- Frequent small commits → fast feedback, less merge conflict

### Pattern 6: GitFlow Pipeline

```
main (production releases)
  ↑
develop (integration)
  ↑
feature/*, hotfix/*, release/*
```

**Multi-pipeline GitFlow:**
```
feature/* push → Feature Pipeline (unit tests only)
develop push → Integration Pipeline (full test + staging deploy)
release/* push → Release Pipeline (staging + performance + approval + prod)
main push → Production Pipeline (prod deploy + smoke tests)
```

**When to use:** Teams with strict release processes, multiple products, compliance requirements

### Pattern 7: Artifact Promotion Pattern

```
Build once, promote the same artifact across environments:

Build Stage:
  - Compile code → produce artifact.zip (v1.2.3)
  - Tag artifact with version + git commit SHA
  - Upload to S3 with version tag

Dev Deploy:
  - Download artifact v1.2.3 from S3
  - Deploy to Dev
  - Run tests

Staging Promote (if Dev passes):
  - Download SAME artifact v1.2.3
  - Deploy to Staging
  - Run tests

Prod Promote (if Staging passes):
  - Download SAME artifact v1.2.3
  - Deploy to Prod
```

Benefits:
- What you test is exactly what you deploy to production
- Artifact is immutable (not rebuilt per environment)
- Clear audit trail from code commit to production

**Implementation in CodePipeline:**
```yaml
# S3 artifact store with versioning
ArtifactBucket:
  Type: AWS::S3::Bucket
  Properties:
    VersioningConfiguration:
      Status: Enabled
    LifecycleConfiguration:
      Rules:
        - Id: ExpireOldArtifacts
          Status: Enabled
          NoncurrentVersionExpirationInDays: 30
```

### Pattern 8: Environment-Specific Pipelines

Some organizations have separate pipelines per environment with promotion gates:

```
Dev Pipeline:   [Source] → [Build] → [Deploy Dev]
                                          |
                                    (successful) → triggers
                                          |
Staging Pipeline:          [Deploy Staging] → [Integration Tests]
                                                      |
                                               (successful) → triggers
                                                      |
Prod Pipeline:                         [Approval] → [Deploy Prod]
```

**Trigger mechanism:** EventBridge rules on pipeline completion events

```json
{
  "source": ["aws.codepipeline"],
  "detail-type": ["CodePipeline Pipeline Execution State Change"],
  "detail": {
    "pipeline": ["dev-pipeline"],
    "state": ["SUCCEEDED"]
  }
}
```

### Pattern 9: Monorepo Pipeline

```
Monorepo:
├── service-auth/
├── service-payments/
├── service-notifications/
└── shared-libs/
```

**Challenge:** Any commit triggers builds for all services even if only one changed.

**Solution: Selective pipeline triggers with file path filters (V2 pipelines)**

```yaml
# V2 pipeline trigger for service-auth only
Triggers:
  - ProviderType: CodeStarSourceConnection
    GitConfiguration:
      Push:
        - Branches:
            Includes: [main]
          FilePaths:
            Includes:
              - service-auth/**
              - shared-libs/**  # Rebuild auth if shared libs change
```

**Alternative: Lambda-based change detection**
```python
def check_changed_services(event, context):
    """
    Check which services changed in this commit
    Trigger corresponding service pipelines
    """
    changed_files = get_changed_files(event)
    
    service_pipelines = {
        'service-auth/': 'auth-service-pipeline',
        'service-payments/': 'payments-service-pipeline',
        'service-notifications/': 'notifications-service-pipeline',
    }
    
    for path_prefix, pipeline_name in service_pipelines.items():
        if any(f.startswith(path_prefix) for f in changed_files):
            codepipeline.start_pipeline_execution(name=pipeline_name)
```

### Pattern 10: Immutable Infrastructure Pipeline

```
Source → Build (Packer) → AMI ID
    → Test AMI (CodeBuild: launch, test, terminate)
    → Approve AMI (Manual or automated)
    → Update Launch Template with new AMI ID
    → Blue/Green ASG deployment (swap to new AMI)
    → Terminate old instances
```

Key principle: **Never modify running instances** — always launch new ones with new AMI.

---

## 3. Configuration & Code Examples

### EventBridge: Chain Pipelines

```yaml
# Trigger staging pipeline when dev pipeline succeeds
DevPipelineSuccessTrigger:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.codepipeline
      detail-type:
        - CodePipeline Pipeline Execution State Change
      detail:
        pipeline:
          - !Ref DevPipeline
        state:
          - SUCCEEDED
    Targets:
      - Arn: !Sub 'arn:aws:codepipeline:${AWS::Region}:${AWS::AccountId}:${StagingPipeline}'
        Id: TriggerStagingPipeline
        RoleArn: !GetAtt EventBridgePipelineRole.Arn
```

### Cross-Account, Cross-Region Pipeline (Full Pattern)

```
Tooling Account (us-east-1)
  CodePipeline
  CodeBuild
  Artifact S3 (replicated to us-west-2 via S3 replication)
  KMS key (replicated key in us-west-2)

Dev Account (us-east-1) → Deploy CloudFormation
Staging Account (us-east-1) → Deploy CloudFormation  
Prod Account (us-east-1) → Deploy CloudFormation
Prod Account (us-west-2) → Deploy CloudFormation (cross-region action)
```

```yaml
# Cross-region action in CodePipeline
- Name: DeployProdUSWest2
  ActionTypeId:
    Category: Deploy
    Owner: AWS
    Provider: CloudFormation
    Version: '1'
  Region: us-west-2  # Target region
  RoleArn: arn:aws:iam::PROD_ACCOUNT:role/DeployRole-USWest2
  Configuration:
    StackName: MyApp-Production
    ActionMode: CREATE_UPDATE
  InputArtifacts:
    - Name: BuildOutput
```

For cross-region actions, CodePipeline needs a **replication bucket** in the target region. Artifacts are automatically replicated.

### Self-Service Pipeline Template

For large organizations, provide a "golden pipeline" template teams can use:

```yaml
# Shared pipeline template (Service Catalog product)
AWSTemplateFormatVersion: '2010-09-09'
Parameters:
  ServiceName:
    Type: String
  GitHubRepo:
    Type: String
  DeploymentEnvironments:
    Type: CommaDelimitedList
    Default: "dev,staging,prod"

Resources:
  ServicePipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Name: !Sub '${ServiceName}-pipeline'
      # ... standard pipeline configuration
```

---

## 4. DevOps Use Cases

### Use Case 1: Financial Services (High Compliance)
```
Requirements: Separate accounts, audit trails, manual approval for prod,
              no cross-environment access from dev

Pattern:
- Multi-account pipeline (Tooling → Dev → Staging → Prod)
- Manual approval gate before Staging AND before Prod
- All artifacts immutable (hash verified)
- CloudTrail enabled in all accounts
- Pipeline execution logged to compliance S3 bucket
```

### Use Case 2: Startup (Speed Priority)
```
Requirements: Fast feedback, minimal process, small team

Pattern:
- Single pipeline: Source → Build+Test → Staging Auto-deploy → Prod (canary)
- Canary 10% for 5 minutes → automatic full deploy if no alarms
- CloudWatch alarms → automatic rollback
- No manual approval (alarm-gated)
```

### Use Case 3: Microservices (Scale)
```
Requirements: 50+ services, independent deployment, minimal blast radius

Pattern:
- Monorepo with file-path-triggered pipelines per service
- Each service has its own pipeline
- Shared library changes trigger all dependent service pipelines
- Service mesh (App Mesh) for traffic management
- Canary deployments per service
```

---

## 5. Integration Points

| Pattern | Key Services |
|---------|-------------|
| Multi-account | CodePipeline, IAM cross-account roles, KMS, S3 |
| Self-mutating | CDK Pipelines, CodePipeline, CodeBuild |
| Fan-out multi-region | CodePipeline cross-region actions, S3 replication |
| Chained pipelines | EventBridge, CodePipeline |
| Monorepo | V2 CodePipeline file filters, Lambda |
| Artifact promotion | S3 versioning, CodePipeline |

---

## 6. Exam Traps & Tips

### Trap 1: Cross-Region Pipeline Replication
- For cross-region actions, CodePipeline needs artifact buckets in **each target region**
- AWS recommends creating replication buckets manually or via CloudFormation
- These are separate S3 buckets (not same-region bucket)

### Trap 2: Self-Mutating Pipeline Chicken-and-Egg
- On first deploy, the pipeline doesn't exist — you deploy it with the CDK CLI
- After first deploy, the pipeline manages itself
- If pipeline code has an error, the pipeline might break itself
- Best practice: test CDK changes before merging

### Trap 3: Trunk-Based vs. GitFlow for Exams
- Trunk-based: fewer branches, faster iteration, requires feature flags
- GitFlow: more branches, slower, but more control over releases
- The exam may ask which is better for "continuous deployment" → Trunk-based
- The exam may ask which is better for "scheduled quarterly releases" → GitFlow

### Trap 4: Artifact Immutability
- Best practice: build ONCE, promote the same artifact
- Never rebuild from source for each environment (you'd be testing different things)
- S3 versioning enables artifact management

### Trap 5: Pipeline Notification Options
- SNS + Email: for human-readable notifications
- EventBridge + Lambda: for programmatic responses to pipeline events
- Chatbot: for Slack/Teams notifications

### Tip: Pipeline Stage Naming Conventions
- Use environment names as stage names: Source → Build → Dev → Staging → Prod
- Makes pipeline state easy to understand in console
- Helps with EventBridge event filtering

---

## 7. Practice Questions

**Q1.** A company has 50 microservices in a monorepo. Every commit triggers all 50 pipelines even when only one service changes. What is the MOST efficient solution to fix this?

A) Split the monorepo into 50 separate repositories  
B) Use a V2 CodePipeline for each service with file path filters that only trigger on changes to that service's directory  
C) Use a Lambda function as the first CodePipeline stage that checks what changed  
D) Schedule pipelines to run hourly and check for changes

**Answer: B**  
*Explanation:* V2 CodePipeline supports file path filters in trigger configurations. Each microservice's pipeline can be configured to only trigger when files in its specific directory (or shared libraries it depends on) change. This eliminates unnecessary builds while maintaining independence per service.

---

**Q2.** A financial services company requires that production deployments use the EXACT same artifact that was tested in staging (not rebuilt from source). How should the pipeline be designed?

A) Configure CodeBuild to rebuild from source for each environment using the same source commit  
B) Store the build artifact in S3 with a versioned key (using commit SHA); each environment's deploy stage references the same S3 object  
C) Use CodeCommit tags to mark the tested commit and rebuild from that tag  
D) Use AWS Backup to snapshot the staging environment and restore to production

**Answer: B**  
*Explanation:* The artifact promotion pattern stores the build artifact in S3 versioned by commit SHA. The staging deployment uses this artifact, and after testing, the production stage uses the same S3 object — ensuring identical code runs in both environments. This is the standard "build once, promote everywhere" pattern.

---

**Q3.** A team uses CDK Pipelines. They want the pipeline itself to update automatically when they change the pipeline definition in code (without manually running CDK deploy). What feature of CDK Pipelines enables this?

A) CodePipeline V2's automatic stage detection  
B) CDK Pipelines' self-mutation feature: a dedicated "UpdatePipeline" stage that re-runs `cdk deploy` whenever the pipeline definition changes  
C) CloudFormation drift detection automatically updating the pipeline  
D) CodeBuild's buildspec version pinning

**Answer: B**  
*Explanation:* CDK Pipelines includes a self-mutation stage that runs `cdk deploy` (or `cdk synth` + CloudFormation) whenever pipeline infrastructure code changes. This stage runs before application stages, so the pipeline first updates itself, then runs the updated version to deploy the application.

---

**Q4.** A company wants to deploy their application to us-east-1 and eu-west-1 simultaneously (same deployment window). The CodePipeline is in us-east-1. What is required for the eu-west-1 deployment?

A) A separate CodePipeline in eu-west-1 triggered by the us-east-1 pipeline via EventBridge  
B) A cross-region action in the deploy stage of the us-east-1 pipeline, with a replication S3 bucket in eu-west-1  
C) S3 CRR (Cross-Region Replication) and manual CloudFormation deployment in eu-west-1  
D) CodePipeline multi-region mode enabled in pipeline settings

**Answer: B**  
*Explanation:* CodePipeline supports cross-region actions where a deploy action targets a different region. Artifacts are automatically replicated to an S3 bucket in the target region. The pipeline action specifies `Region: eu-west-1` and CodePipeline handles the replication. Multiple actions with the same `RunOrder` pointing to different regions run simultaneously.

---

**Q5.** A staging pipeline should automatically start when the development pipeline succeeds. What is the MOST operationally efficient architecture?

A) Schedule the staging pipeline to run every 30 minutes and check if dev was successful  
B) Add the staging deployment as a later stage in the same CodePipeline as dev  
C) Create an EventBridge rule that matches the dev pipeline SUCCEEDED event and triggers the staging pipeline  
D) Manually trigger the staging pipeline after reviewing dev deployment results

**Answer: C**  
*Explanation:* EventBridge natively captures CodePipeline state change events. An EventBridge rule matching the dev pipeline's SUCCEEDED state can automatically trigger the staging pipeline's execution via an IAM role that has `codepipeline:StartPipelineExecution` permission. This is event-driven, immediate, and serverless.

---

## 8. Summary / Key Operational Rules

### Pipeline Pattern Selection Guide

| Scenario | Pattern |
|----------|---------|
| Small team, single app | Linear single pipeline |
| Multiple environments, compliance | Multi-account pipeline |
| Global application | Fan-out multi-region |
| Monorepo, many services | Per-service pipelines with file path filters |
| Self-managing infrastructure | CDK self-mutating pipelines |
| Build once, test everywhere | Artifact promotion with S3 versioning |
| Sequential environment promotion | EventBridge-chained pipelines |
| Fast iteration, startup | Canary with alarm-based rollback |

### Must-Remember Facts
- Cross-account: need cross-account IAM role + KMS policy + S3 bucket policy
- Cross-region: need replication S3 bucket in target region
- V2 pipelines: file path filters, PR triggers, PARALLEL/QUEUED modes
- CDK Pipelines: self-mutating via UpdatePipeline stage
- Artifact promotion: build once → promote same artifact across environments
- EventBridge: chain pipelines based on success/failure events
- Trunk-based development = continuous deployment; GitFlow = scheduled releases
- Multi-account pipeline: Tooling → Dev → Staging → Prod accounts

### Cross-Account Pipeline Checklist
```
□ Cross-account IAM role in target account (trusted by pipeline role in tooling account)
□ KMS key policy: grants target account kms:Decrypt
□ S3 artifact bucket policy: grants target account s3:GetObject
□ Pipeline service role: has sts:AssumeRole for target account role
□ CloudFormation stack policy (if needed): allows cross-account creation
```
