# 56 - CI/CD Architecture Patterns

## 1. Overview

CI/CD architecture patterns determine how code flows from development to production. For DOP-C02, understand multi-account pipeline patterns, branching strategies, monorepo handling, self-mutating pipelines, and how to design pipelines that enforce security and quality gates.

**Key patterns:**
- Single-account vs. multi-account pipeline architecture
- GitFlow vs. trunk-based development
- Monorepo vs. multi-repo pipeline patterns
- Self-mutating CDK Pipelines
- Cross-account deployment with IAM role assumption
- Pipeline security gates and approval gates

---

## 2. Deep Dive

### Multi-Account Pipeline Architecture

```
┌─────────────────────────────────────────────────────┐
│  DevOps Account (Pipeline Account)                  │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │  CodePipeline                                │   │
│  │  Source → Build → Test → Approve → Deploy   │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  CodeBuild (build)    S3 (artifacts)    KMS (key)   │
└─────────────┬───────────────┬───────────────────────┘
              │               │ cross-account role
    ┌─────────▼──────┐  ┌─────▼────────────┐
    │  Staging Account│  │ Production Account│
    │                │  │                  │
    │  Deploy Role   │  │  Deploy Role     │
    │  ECS/EC2/Lambda│  │  ECS/EC2/Lambda  │
    └────────────────┘  └──────────────────┘
```

**Why multi-account:**
- Blast radius isolation: prod issue doesn't affect staging
- Permission isolation: dev team can't accidentally touch prod
- Billing separation: cost per environment
- Security: prod account has tighter SCPs

**Cross-account role assumption pattern:**
```
Pipeline Account:       assume role →     Target Account:
CodePipeline Role                         DeployRole (trust: pipeline account)
(has sts:AssumeRole)                      (has deploy permissions: ECS, Lambda, etc.)
```

### Branching Strategies

```
GitFlow:
  main ─────────────────────────────────────────────────────►
       ↑ merge                                     ↑ merge
  release/1.0 ──────────────────────────────────────
             ↑ from develop         ↑ hotfix
  develop ─────────────────────────────────────────
          ↑ feature merges    ↑ feature merges
  feature/login ──────────►
  feature/payment ───────────────────────────────►

  Pros: Clear separation, release control
  Cons: Complex, long-lived branches, merge conflicts
  CI/CD: Build on feature push; deploy develop→staging; deploy release→prod

Trunk-Based Development:
  main ───────────────────────────────────────────────────────►
       ↑ PR    ↑ PR    ↑ PR    ↑ PR
  short-lived feature branches (hours, not days)
  
  Pros: Simple, fast integration, fewer conflicts
  Cons: Requires feature flags for incomplete features
  CI/CD: Every commit to main triggers pipeline through to prod
  
DOP-C02 Preference: Trunk-based for "continuous delivery" scenarios
                    GitFlow for "release management" or "multiple versions" scenarios
```

### Pipeline Trigger Patterns

```
Pattern 1: Push-triggered (most common)
  Developer pushes → EventBridge (CodeCommit) → CodePipeline starts

Pattern 2: PR-triggered validation (pre-merge checks)
  Developer opens PR → EventBridge → CodeBuild runs tests
  → Status check on PR → Merge only if tests pass

Pattern 3: Schedule-triggered (nightly builds, security scans)
  EventBridge Scheduler → CodePipeline → full build+scan

Pattern 4: External trigger
  GitHub webhook → API Gateway → Lambda → CodePipeline.start_pipeline_execution()

Pattern 5: Image scan trigger
  ECR push → Inspector scans → CRITICAL finding → EventBridge → block pipeline
```

### Self-Mutating CDK Pipeline

```python
# cdk_pipeline_stack.py
from aws_cdk import Stack, Environment
from aws_cdk.pipelines import CodePipeline, CodePipelineSource, ShellStep
import aws_cdk as cdk

class PipelineStack(Stack):
    def __init__(self, scope, id, **kwargs):
        super().__init__(scope, id, **kwargs)
        
        pipeline = CodePipeline(
            self,
            "Pipeline",
            pipeline_name="MyServicePipeline",
            synth=ShellStep(
                "Synth",
                input=CodePipelineSource.connection(
                    "my-org/my-repo",
                    "main",
                    connection_arn="arn:aws:codeconnections:us-east-1:123456789012:connection/xxxx"
                ),
                commands=[
                    "npm ci",
                    "npm run build",
                    "npx cdk synth"
                ]
            ),
            # Self-mutation: pipeline updates itself before running app stages
            self_mutation=True,
            docker_enabled_for_synth=True
        )
        
        # Add staging stage
        staging = pipeline.add_stage(
            MyAppStage(self, "Staging",
                env=Environment(account="111111111111", region="us-east-1")
            )
        )
        
        # Add pre-deploy validation step
        staging.add_pre(
            ShellStep("RunUnitTests",
                commands=["npm test"]
            )
        )
        
        # Add production stage with manual approval
        prod = pipeline.add_stage(
            MyAppStage(self, "Production",
                env=Environment(account="222222222222", region="us-east-1")
            ),
            pre=[
                cdk.pipelines.ManualApprovalStep("PromoteToProd")
            ]
        )
```

**Self-mutation explained:**
```
First run: CDK synth → CloudFormation creates pipeline
Subsequent runs:
  1. Synth stage: regenerate CloudFormation template
  2. UpdatePipeline stage: update pipeline itself (self-mutation)
  3. Then run application stages
  
Result: Pipeline DEFINITION changes are automatically applied
        No manual CloudFormation deployments needed for pipeline changes
```

### Monorepo Pipeline Patterns

```
Monorepo structure:
  /
  ├── services/
  │   ├── auth-service/
  │   ├── payment-service/
  │   └── notification-service/
  ├── infrastructure/
  │   ├── networking/
  │   └── shared-services/
  └── shared-libs/

Pattern 1: Single pipeline for all services (simple but slow)
  Any change → rebuild everything
  Problem: Small auth change rebuilds payment service (waste)

Pattern 2: Change detection pipeline (efficient)
  Push to main
    ↓
  Change detection Lambda (git diff --name-only)
    → changes in auth-service/ → trigger auth pipeline
    → changes in payment-service/ → trigger payment pipeline
    → changes in infrastructure/ → trigger infra pipeline
    → multiple changed → trigger all relevant pipelines in parallel

Pattern 3: Per-service pipelines with shared build logic
  Each service has its own CodePipeline
  Shared buildspec.yml templates in infrastructure/
  Services reference shared templates
```

**Change detection Lambda:**
```python
import boto3
import subprocess
import os

codepipeline = boto3.client('codepipeline')

SERVICE_PIPELINE_MAP = {
    'services/auth-service': 'auth-service-pipeline',
    'services/payment-service': 'payment-service-pipeline',
    'services/notification-service': 'notification-service-pipeline',
    'infrastructure/': 'infrastructure-pipeline',
    'shared-libs/': 'ALL'  # shared libs change triggers all
}

def handler(event, context):
    """
    Triggered by CodeCommit push event via EventBridge.
    Determines which services changed and triggers their pipelines.
    """
    # Get commit details from event
    commit_id = event['detail']['commitId']
    previous_commit = event['detail'].get('oldCommitId', 'HEAD~1')
    
    # Get list of changed files
    # In practice, use CodeCommit API to compare commits
    codecommit = boto3.client('codecommit')
    
    differences = codecommit.get_differences(
        repositoryName='my-monorepo',
        beforeCommitSpecifier=previous_commit,
        afterCommitSpecifier=commit_id
    )
    
    changed_files = [
        diff['afterBlob']['path'] 
        for diff in differences.get('differences', [])
        if 'afterBlob' in diff
    ]
    
    # Determine which pipelines to trigger
    pipelines_to_trigger = set()
    
    for changed_file in changed_files:
        for path_prefix, pipeline_name in SERVICE_PIPELINE_MAP.items():
            if changed_file.startswith(path_prefix):
                if pipeline_name == 'ALL':
                    pipelines_to_trigger.update(SERVICE_PIPELINE_MAP.values())
                    pipelines_to_trigger.discard('ALL')
                else:
                    pipelines_to_trigger.add(pipeline_name)
    
    # Trigger relevant pipelines
    for pipeline_name in pipelines_to_trigger:
        codepipeline.start_pipeline_execution(
            name=pipeline_name,
            sourceRevisions=[{
                'actionName': 'Source',
                'revisionType': 'COMMIT_ID',
                'revisionValue': commit_id
            }]
        )
        print(f"Triggered pipeline: {pipeline_name}")
    
    return {'triggeredPipelines': list(pipelines_to_trigger)}
```

---

## 3. Configuration & Code Examples

### Complete Multi-Account Pipeline CloudFormation

```yaml
# Pipeline stack — deployed in DevOps account
# Assumes DeployRole exists in target accounts

Parameters:
  StagingAccountId:
    Type: String
  ProductionAccountId:
    Type: String
  ArtifactBucketName:
    Type: String

Resources:
  # Cross-account artifact bucket
  ArtifactBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref ArtifactBucketName
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms
              KMSMasterKeyID: !Ref PipelineKMSKey

  # KMS key accessible by all accounts
  PipelineKMSKey:
    Type: AWS::KMS::Key
    Properties:
      EnableKeyRotation: true
      KeyPolicy:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub 'arn:aws:iam::${AWS::AccountId}:root'
            Action: 'kms:*'
            Resource: '*'
          - Effect: Allow
            Principal:
              AWS:
                - !Sub 'arn:aws:iam::${StagingAccountId}:root'
                - !Sub 'arn:aws:iam::${ProductionAccountId}:root'
            Action:
              - kms:Decrypt
              - kms:DescribeKey
            Resource: '*'

  # Pipeline execution role
  PipelineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: codepipeline.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: PipelinePolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - sts:AssumeRole  # cross-account deploy roles
                Resource:
                  - !Sub 'arn:aws:iam::${StagingAccountId}:role/DeployRole'
                  - !Sub 'arn:aws:iam::${ProductionAccountId}:role/DeployRole'
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                Resource: !Sub '${ArtifactBucket.Arn}/*'
              - Effect: Allow
                Action:
                  - codebuild:StartBuild
                  - codebuild:BatchGetBuilds
                Resource: '*'
              - Effect: Allow
                Action:
                  - kms:GenerateDataKey
                  - kms:Decrypt
                Resource: !GetAtt PipelineKMSKey.Arn

  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Name: multi-account-pipeline
      RoleArn: !GetAtt PipelineRole.Arn
      ArtifactStore:
        Type: S3
        Location: !Ref ArtifactBucket
        EncryptionKey:
          Type: KMS
          Id: !GetAtt PipelineKMSKey.Arn
      Stages:
        - Name: Source
          Actions:
            - Name: GitSource
              ActionTypeId:
                Category: Source
                Owner: AWS
                Provider: CodeCommit
                Version: '1'
              Configuration:
                RepositoryName: my-app
                BranchName: main
                PollForSourceChanges: false  # EventBridge triggers instead
              OutputArtifacts:
                - Name: SourceArtifact

        - Name: Build
          Actions:
            - Name: BuildAndTest
              ActionTypeId:
                Category: Build
                Owner: AWS
                Provider: CodeBuild
                Version: '1'
              Configuration:
                ProjectName: !Ref BuildProject
              InputArtifacts:
                - Name: SourceArtifact
              OutputArtifacts:
                - Name: BuildArtifact

        - Name: DeployStaging
          Actions:
            - Name: DeployToStaging
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: CloudFormation
                Version: '1'
              Configuration:
                ActionMode: CREATE_UPDATE
                StackName: my-app-staging
                TemplatePath: BuildArtifact::template.yaml
                RoleArn: !Sub 'arn:aws:iam::${StagingAccountId}:role/DeployRole'
                Capabilities: CAPABILITY_IAM
              InputArtifacts:
                - Name: BuildArtifact
              RoleArn: !Sub 'arn:aws:iam::${StagingAccountId}:role/DeployRole'

        - Name: ManualApproval
          Actions:
            - Name: ApproveProduction
              ActionTypeId:
                Category: Approval
                Owner: AWS
                Provider: Manual
                Version: '1'
              Configuration:
                NotificationArn: !Ref ApprovalTopic
                CustomData: 'Review staging deployment before approving production'

        - Name: DeployProduction
          Actions:
            - Name: DeployToProduction
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: CloudFormation
                Version: '1'
              Configuration:
                ActionMode: CREATE_UPDATE
                StackName: my-app-production
                TemplatePath: BuildArtifact::template.yaml
                RoleArn: !Sub 'arn:aws:iam::${ProductionAccountId}:role/DeployRole'
                Capabilities: CAPABILITY_IAM
              InputArtifacts:
                - Name: BuildArtifact
              RoleArn: !Sub 'arn:aws:iam::${ProductionAccountId}:role/DeployRole'
```

### Deploy Role in Target Account (deployed via StackSet)

```yaml
# Deployed to staging and production accounts via StackSets
# Must trust the DevOps (pipeline) account

Parameters:
  PipelineAccountId:
    Type: String

Resources:
  DeployRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: DeployRole
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub 'arn:aws:iam::${PipelineAccountId}:root'
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AWSCloudFormationFullAccess
      Policies:
        - PolicyName: DeployPolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - ecs:UpdateService
                  - ecs:RegisterTaskDefinition
                  - ecs:DescribeServices
                  - lambda:UpdateFunctionCode
                  - lambda:PublishVersion
                  - lambda:UpdateAlias
                  - iam:PassRole
                  - s3:GetObject
                  - s3:PutObject
                  - kms:Decrypt
                  - kms:GenerateDataKey
                Resource: '*'
```

### Feature Flag Pattern with Pipeline

```python
# In CodeBuild buildspec — feature flag integration
# New features hidden behind flags during rollout

# check_feature_flags.py
import boto3
import json

ssm = boto3.client('ssm')

def check_feature_flag(flag_name):
    """Check if a feature flag is enabled."""
    try:
        response = ssm.get_parameter(
            Name=f'/features/{flag_name}',
            WithDecryption=False
        )
        return response['Parameter']['Value'].lower() == 'true'
    except ssm.exceptions.ParameterNotFound:
        return False

def set_feature_flag(flag_name, enabled, environment):
    """Enable/disable a feature flag per environment."""
    ssm.put_parameter(
        Name=f'/{environment}/features/{flag_name}',
        Value='true' if enabled else 'false',
        Type='String',
        Overwrite=True
    )
    print(f"Feature flag '{flag_name}' set to {enabled} in {environment}")

# Pipeline stage: after staging validation, enable feature in prod
if check_feature_flag('new-checkout-flow'):
    set_feature_flag('new-checkout-flow', True, 'production')
```

---

## 4. DevOps Use Cases

### Use Case: GitFlow with Automated Environment Deployments

```
Branches → Environments:
  feature/* → No automatic deployment (only PR validation in CodeBuild)
  develop   → Automatic deploy to Dev environment
  release/* → Automatic deploy to Staging environment  
  main      → Automatic deploy to Production (after manual approval)

Pipeline design:
  EventBridge rule: on CodeCommit push to 'develop' branch → start Dev pipeline
  EventBridge rule: on push to 'release/*' → start Staging pipeline
  EventBridge rule: on push to 'main' → start Prod pipeline (with approval gate)

PR validation (not a pipeline, just CodeBuild):
  EventBridge: CodeCommit PR created/updated → CodeBuild → run tests
  → CodeBuild reports back to CodeCommit PR as comment
```

### Use Case: Trunk-Based Development with Feature Flags

```
Single branch: main
All changes merged to main frequently (multiple times per day)

Pipeline:
  Push to main → CodePipeline
    1. Build + unit tests
    2. Security scans (SAST, SCA)
    3. Deploy to Staging (always — no gating)
    4. Integration tests on Staging
    5. Canary deploy to Production (10% for 10 min)
    6. CloudWatch alarm: if error rate > 1% → rollback
    7. Full production deployment
  
Feature flags:
  Incomplete features shipped but flag=false (not visible to users)
  When feature ready → update Parameter Store flag=true
  No code deployment needed to enable feature
```

### Use Case: Multi-Region Pipeline

```
Pipeline in us-east-1 (primary):
  Source → Build → Deploy us-east-1 → Health Check → Deploy eu-west-1

Cross-region artifact replication:
  S3 source bucket in us-east-1
  CodePipeline automatically replicates to eu-west-1 artifact bucket

Regional deployment actions:
  Each deploy stage specifies Region parameter (CodePipeline cross-region)
  
Rollback:
  If eu-west-1 deploy fails → pipeline stops (us-east-1 stays deployed)
  Manual rollback of eu-west-1 only
  CloudFormation ChangeSet for rollback capability
```

---

## 5. Integration Points

| Service | CI/CD Integration |
|---------|------------------|
| **CodeCommit** | Source stage; EventBridge triggers on push/PR |
| **CodeConnections** | Connect GitHub/Bitbucket as source (replaces CodeStar Connections) |
| **CodeBuild** | Build, test, security scan stages |
| **CodeDeploy** | Deploy stage for EC2/Lambda/ECS |
| **CloudFormation** | Infrastructure deployment stage (ChangeSet create/execute) |
| **Lambda** | Custom pipeline actions, approval gates |
| **SSM Parameter Store** | Feature flags, config values during pipeline |
| **Secrets Manager** | Credentials during build/deploy |
| **ECR** | Container image storage between build and deploy stages |
| **S3** | Pipeline artifact store (cross-account requires KMS) |
| **KMS** | Encrypt pipeline artifacts for cross-account access |
| **EventBridge** | Trigger pipelines, notify on state changes |
| **SNS** | Pipeline failure notifications |
| **CloudWatch** | Pipeline metrics, canary alarm for rollback |

---

## 6. Exam Traps & Tips

### Trap 1: PollForSourceChanges vs. EventBridge
- `PollForSourceChanges: true` = CodePipeline polls CodeCommit every minute (legacy)
- `PollForSourceChanges: false` + EventBridge rule = event-driven (recommended)
- AWS recommends EventBridge for triggering; default new pipelines use EventBridge
- Exam: if both options presented, EventBridge is correct

### Trap 2: Cross-Account Pipeline Needs KMS
- Default S3 encryption is NOT accessible cross-account
- Cross-account pipeline MUST use customer-managed KMS key
- Key policy must allow target account's root + roles
- S3 bucket policy must allow target account access
- If exam asks "why can't staging account read artifacts" → missing KMS access

### Trap 3: Manual Approval SNS Topic
- Manual approval action sends notification to SNS topic
- The approval/rejection is done through the CodePipeline console or API, not SNS
- SNS = notification only; approval via console, CLI, or API

### Trap 4: CodeBuild VPC Mode Side Effect
- CodeBuild in VPC loses public internet access by default
- Must add NAT Gateway or VPC endpoints for: ECR, S3, CloudWatch Logs, Secrets Manager
- "CodeBuild failing to pull Docker image" in VPC → missing ECR VPC endpoints

### Trap 5: CloudFormation Deploy Stage Action Modes
```
CHANGE_SET_REPLACE → Creates/replaces ChangeSet but doesn't execute
CHANGE_SET_EXECUTE → Executes previously created ChangeSet
CREATE_UPDATE      → Creates or updates stack directly
DELETE_ONLY        → Deletes stack
```
- Exam: "preview changes before deploy" → use CHANGE_SET_REPLACE then CHANGE_SET_EXECUTE
- "Fastest deployment" → CREATE_UPDATE (skips ChangeSet)

---

## 7. Practice Questions

**Q1.** A company uses a monorepo with 5 microservices. They want to avoid rebuilding all services when only one service changes. What is the most efficient solution?

A) Create one CodePipeline that checks all services and deploys all every time  
B) Create 5 separate CodePipelines; use an EventBridge rule on CodeCommit pushes that triggers a Lambda to detect which service changed and start only the relevant pipeline(s)  
C) Use 5 separate CodeCommit repositories instead of a monorepo  
D) Set up scheduled daily builds for each service

**Answer: B**  
*Explanation:* A change detection Lambda reads the git diff of the pushed commit, maps changed file paths to service pipelines, and triggers only the relevant pipelines. This provides per-service CI/CD isolation while maintaining a monorepo. Converting to multi-repo (C) solves the problem but requires restructuring the codebase. Scheduled builds (D) add unnecessary delay and don't build only on changes.

---

**Q2.** A team wants to set up a pipeline where any change to the pipeline's own definition is automatically applied without manual CloudFormation deployments. Which CDK feature supports this?

A) CodePipeline webhook triggers  
B) CDK Pipelines with `self_mutation=True` — the pipeline adds an "UpdatePipeline" stage that runs `cdk deploy` on itself before proceeding to application stages  
C) CloudFormation StackSets with AutoDeployment  
D) EventBridge rule watching the CDK app repository

**Answer: B**  
*Explanation:* CDK Pipelines with `self_mutation=True` generates a pipeline that includes an "UpdatePipeline" stage. When the CDK app changes (including pipeline definition changes), the Synth stage re-generates the CloudFormation template, the UpdatePipeline stage applies it to the pipeline itself, and then the new pipeline definition continues with the application deployment stages. This is the "self-mutating pipeline" pattern.

---

**Q3.** A company needs to deploy the same application to 3 regions (us-east-1, eu-west-1, ap-southeast-1) simultaneously after each build. What is the simplest CodePipeline configuration?

A) Create 3 separate pipelines, one per region  
B) Create parallel deploy actions in a single Deploy stage, each targeting a different region using CodePipeline cross-region actions  
C) Create a post-build Lambda that triggers regional deployments  
D) Use CloudFormation StackSets in the deploy stage

**Answer: B**  
*Explanation:* CodePipeline supports cross-region actions — deploy actions can specify a Region parameter to deploy to a different region. Multiple parallel deploy actions (RunOrder: 1 on all three) in the same stage deploy to all three regions simultaneously. CodePipeline automatically manages artifact replication to the target region's artifact bucket. StackSets (D) is for multi-account, not specifically multi-region parallel deploys within a pipeline.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Multi-account pipelines need **KMS + S3 bucket policy** for cross-account artifact access
- `PollForSourceChanges: false` + EventBridge rule = correct pattern for CodeCommit triggers
- CDK Pipelines `self_mutation=True` = pipeline updates itself before running app stages
- Monorepo: change detection Lambda + separate pipelines per service
- CloudFormation deploy stage: `CHANGE_SET_REPLACE` → preview; `CHANGE_SET_EXECUTE` → apply
- GitFlow: multiple long-lived branches; Trunk-based: single branch + feature flags
- Cross-region pipelines: CodePipeline handles artifact replication automatically

### Pipeline Stage Reference

```
Common Stage Order:
  1. Source      (CodeCommit, GitHub via CodeConnections, S3)
  2. Build       (CodeBuild: compile, unit test, SAST, package)
  3. Security    (CodeBuild: container scan, DAST) [optional]
  4. Deploy Dev  (CloudFormation, CodeDeploy, ECS) [optional]
  5. Deploy Staging (same as dev)
  6. Approval    (Manual Approval action) [optional]
  7. Deploy Prod (CloudFormation, CodeDeploy with B/G)

Security gate Lambda (between stages):
  - Check Inspector findings before deploy
  - Fail if CRITICAL CVEs found
  - Allow HIGH with notification
```
