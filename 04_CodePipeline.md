# 04 - AWS CodePipeline

## 1. Overview

AWS CodePipeline is a **fully managed continuous delivery service** that orchestrates the build, test, and deploy phases of your release process. It models your release workflow as a series of stages and actions, automatically triggering each stage on change.

**Where it fits:**
```
[Source: CodeCommit/GitHub/S3/ECR]
        |
        v
[Build Stage: CodeBuild]
        |
        v
[Test Stage: CodeBuild/Lambda/Device Farm]
        |
        v
[Manual Approval]  (optional)
        |
        v
[Deploy Stage: CodeDeploy/CloudFormation/ECS/Lambda/Elastic Beanstalk]
```

**Key facts:**
- Visually models your entire release process
- Supports parallel actions within a stage
- Each stage produces/consumes artifacts stored in S3
- Integrates with GitHub, Bitbucket via CodeConnections
- Supports V1 (legacy) and V2 (current) pipeline types

---

## 2. Deep Dive

### Pipeline Structure

```
Pipeline
├── Stage 1: Source
│   └── Action: CodeCommit (SourceOutput artifact)
├── Stage 2: Build
│   ├── Action A: CodeBuild unit tests (parallel)
│   └── Action B: CodeBuild SAST scan (parallel)
├── Stage 3: Staging Deploy
│   └── Action: CloudFormation deploy to staging
├── Stage 4: Integration Tests
│   └── Action: CodeBuild integration tests
├── Stage 5: Manual Approval
│   └── Action: Manual approval gate
└── Stage 6: Production Deploy
    └── Action: CodeDeploy Blue/Green to prod
```

### Pipeline V1 vs V2

| Feature | V1 | V2 |
|---------|----|----|
| Execution mode | SUPERSEDED | QUEUED / PARALLEL / SUPERSEDED |
| Variables | Limited | Enhanced variable support |
| Git tags as triggers | No | Yes |
| Pull request triggers | No | Yes (with CodeConnections) |
| Filters | No | Branch, file path filters |
| Pricing | Per active pipeline/month | Per action execution minute |

> **Exam tip:** V2 is the current recommended version. Key V2 features: pull request triggers, file path filters, parallel/queued execution modes.

### Action Types

| Category | Provider | Action Type |
|----------|----------|-------------|
| Source | CodeCommit | Pull source code |
| Source | GitHub (v2) | Pull source via CodeConnections |
| Source | S3 | Poll S3 bucket for new object |
| Source | ECR | Trigger on new image push |
| Build | CodeBuild | Compile, test, package |
| Test | CodeBuild | Run tests |
| Test | AWS Device Farm | Mobile device testing |
| Test | Third-party (Jenkins) | Custom test actions |
| Deploy | CodeDeploy | Deploy to EC2/Lambda/ECS |
| Deploy | CloudFormation | Create/update stacks |
| Deploy | ECS | Deploy to ECS service |
| Deploy | Elastic Beanstalk | Deploy to EB environment |
| Deploy | S3 | Upload to S3 bucket |
| Deploy | Lambda | Invoke Lambda function |
| Approval | Manual | Human approval gate |
| Invoke | Lambda | Custom Lambda logic |
| Invoke | Step Functions | Orchestrate state machines |

### Artifacts

Every action in CodePipeline either:
- **Produces** output artifacts (stored in S3)
- **Consumes** input artifacts (from previous stage's output)
- Or both

```
Source Stage
  └── Output: SourceOutput (ZIP of repository)
         |
Build Stage
  ├── Input: SourceOutput
  └── Output: BuildOutput (compiled artifacts, imagedefinitions.json)
         |
Deploy Stage
  └── Input: BuildOutput
```

**Artifact storage:** All artifacts are stored in an **S3 bucket** (automatically created or specified). Artifacts are encrypted using KMS (customer-managed or AWS-managed).

### Variables

Variables allow passing dynamic values between actions:

**Namespace types:**
- `#{SourceVariables.CommitId}` — from source action
- `#{BuildVariables.IMAGE_TAG}` — from CodeBuild exported variable
- `#{DeployVariables.DeploymentId}` — from deploy action output

**V2 pipeline variables:**
```yaml
# Define at pipeline level
Variables:
  - Name: Environment
    DefaultValue: production
  - Name: Region
    DefaultValue: us-east-1
```

**Using variables in actions:**
```json
{
  "Name": "Deploy",
  "Configuration": {
    "EnvironmentName": "#{variables.Environment}-#{SourceVariables.BranchName}"
  }
}
```

### Manual Approval

```yaml
- Name: ManualApproval
  Actions:
    - Name: Approve
      ActionTypeId:
        Category: Approval
        Owner: AWS
        Provider: Manual
        Version: '1'
      Configuration:
        NotificationArn: arn:aws:sns:us-east-1:123456789012:ApprovalTopic
        CustomData: "Please review the staging deployment at https://staging.myapp.com before approving production."
        ExternalEntityLink: https://staging.myapp.com
```

- Approval request can be sent via SNS (email notification)
- Approver clicks link → approves/rejects in console or via CLI
- Timeout: pipeline waits up to 7 days (if no approval, pipeline fails)
- Cannot resume after rejection — must re-trigger from the beginning or from a specific stage

### Cross-Account Deployments

```
Pipeline Account (Account A)
  └── CodePipeline
        └── Deploy Action
              |
              | Assumes cross-account role
              v
Target Account (Account B)
  └── CloudFormation / CodeDeploy / ECS
```

Requirements:
1. KMS key policy must allow cross-account access (for artifact encryption)
2. S3 artifact bucket policy must allow Account B access
3. IAM role in Account B (cross-account role) trusted by Account A's pipeline role
4. Pipeline's service role can assume the cross-account role

### Parallel Actions

Actions in the same stage run in parallel:
```yaml
- Name: BuildStage
  Actions:
    - Name: UnitTests
      RunOrder: 1  # Run first
    - Name: SecurityScan
      RunOrder: 1  # Also runs in parallel (same RunOrder)
    - Name: PackageApp
      RunOrder: 2  # Runs after RunOrder 1 completes
```

`RunOrder` determines sequencing within a stage:
- Same `RunOrder` = parallel
- Higher `RunOrder` = runs after lower order completes

### Pipeline Execution Modes (V2)

| Mode | Behavior |
|------|----------|
| SUPERSEDED | New execution supersedes any in-progress execution (default V1 behavior) |
| QUEUED | Executions queue up; each waits for previous to complete |
| PARALLEL | Multiple executions run simultaneously (for different branches/environments) |

### Triggers (V2 Pipelines)

```yaml
Triggers:
  - ProviderType: CodeStarSourceConnection
    GitConfiguration:
      Push:
        - Branches:
            Includes:
              - main
              - release/*
            Excludes:
              - feature/*
          FilePaths:
            Includes:
              - src/**
            Excludes:
              - docs/**
      PullRequest:
        - Events:
            - OPEN
            - UPDATED
          Branches:
            Includes:
              - main
```

---

## 3. Configuration & Code Examples

### Complete CloudFormation Pipeline

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:

  ArtifactBucket:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration:
        Status: Enabled
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms

  PipelineServiceRole:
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
                  - codecommit:GetBranch
                  - codecommit:GetCommit
                  - codecommit:UploadArchive
                  - codecommit:GetUploadArchiveStatus
                  - codecommit:CancelUploadArchive
                Resource: !Sub 'arn:aws:codecommit:${AWS::Region}:${AWS::AccountId}:MyRepo'
              - Effect: Allow
                Action:
                  - codebuild:BatchGetBuilds
                  - codebuild:StartBuild
                Resource: !GetAtt BuildProject.Arn
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                  - s3:GetBucketVersioning
                Resource:
                  - !GetAtt ArtifactBucket.Arn
                  - !Sub '${ArtifactBucket.Arn}/*'
              - Effect: Allow
                Action:
                  - codedeploy:CreateDeployment
                  - codedeploy:GetApplication
                  - codedeploy:GetApplicationRevision
                  - codedeploy:GetDeployment
                  - codedeploy:GetDeploymentConfig
                  - codedeploy:RegisterApplicationRevision
                Resource: '*'

  MyPipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Name: MyApplicationPipeline
      RoleArn: !GetAtt PipelineServiceRole.Arn
      PipelineType: V2
      ExecutionMode: QUEUED
      ArtifactStore:
        Type: S3
        Location: !Ref ArtifactBucket
        EncryptionKey:
          Id: !Ref PipelineKMSKey
          Type: KMS
      Stages:
        - Name: Source
          Actions:
            - Name: Source
              ActionTypeId:
                Category: Source
                Owner: AWS
                Provider: CodeCommit
                Version: '1'
              Configuration:
                RepositoryName: MyRepo
                BranchName: main
                PollForSourceChanges: 'false'
              OutputArtifacts:
                - Name: SourceOutput
              RunOrder: 1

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
                EnvironmentVariables: |
                  [{"name":"ENVIRONMENT","value":"production","type":"PLAINTEXT"}]
              InputArtifacts:
                - Name: SourceOutput
              OutputArtifacts:
                - Name: BuildOutput
              Namespace: BuildVariables
              RunOrder: 1

        - Name: ManualApproval
          Actions:
            - Name: ApproveProduction
              ActionTypeId:
                Category: Approval
                Owner: AWS
                Provider: Manual
                Version: '1'
              Configuration:
                NotificationArn: !Ref ApprovalSNSTopic
                CustomData: "Review at https://staging.example.com. Commit: #{SourceVariables.CommitId}"

        - Name: Deploy
          Actions:
            - Name: DeployToProduction
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: CodeDeploy
                Version: '1'
              Configuration:
                ApplicationName: MyApplication
                DeploymentGroupName: ProductionDeploymentGroup
              InputArtifacts:
                - Name: BuildOutput
              RunOrder: 1
```

### EventBridge Rule to Trigger Pipeline

```yaml
PipelineTriggerRule:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.codecommit
      detail-type:
        - CodeCommit Repository State Change
      resources:
        - !Sub 'arn:aws:codecommit:${AWS::Region}:${AWS::AccountId}:MyRepo'
      detail:
        event:
          - referenceCreated
          - referenceUpdated
        referenceType:
          - branch
        referenceName:
          - main
    Targets:
      - Arn: !Sub 'arn:aws:codepipeline:${AWS::Region}:${AWS::AccountId}:${MyPipeline}'
        Id: TriggerPipeline
        RoleArn: !GetAtt EventBridgePipelineRole.Arn
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Account Pipeline
```
Tool Account:
  CodePipeline → Build → Staging Deploy (assumed role in Dev Account)
                       → Staging Tests
                       → Manual Approval
                       → Prod Deploy (assumed role in Prod Account)
```

### Use Case 2: Feature Branch Pipelines (V2)
```
Trigger: Pull Request opened to main branch
  → Pipeline runs tests on feature branch code
  → Results posted back to PR (via Lambda action)
  → Merge only if pipeline succeeds
```

### Use Case 3: Immutable Deployment Pattern
```
Source → Build (creates new AMI via Packer) → Stage AMI ID
       → Test (launch EC2 from AMI, test) → Approve AMI
       → Deploy (update ASG launch template) → Blue/Green swap
```

### Use Case 4: ECS Pipeline with Image Tag Propagation
```
ECR push triggers pipeline
  → Build stage: gets image tag from ECR source action variable
  → Deploy stage: updates ECS task definition with new image tag
  → CodeDeploy Blue/Green ECS deployment
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodeCommit** | Source stage: polls or event-driven |
| **GitHub/Bitbucket** | Source via CodeConnections (OAuth/app) |
| **CodeBuild** | Build and Test stages |
| **CodeDeploy** | Deploy stage for EC2/Lambda/ECS |
| **CloudFormation** | Deploy stage for IaC |
| **Elastic Beanstalk** | Deploy stage for EB environments |
| **ECS** | Direct ECS deploy action |
| **Lambda** | Invoke action or Lambda deploy action |
| **Step Functions** | Invoke complex workflows |
| **S3** | Source (zip files) or deploy (static websites) |
| **SNS** | Manual approval notifications |
| **EventBridge** | Trigger pipeline on source events |
| **CloudWatch** | Pipeline execution metrics and alarms |
| **KMS** | Artifact encryption |
| **IAM** | Service role + cross-account roles |

---

## 6. Exam Traps & Tips

### Trap 1: Poll for Source Changes Default
- Default `PollForSourceChanges` is `true` (polling every minute)
- Best practice: Set `false` and use EventBridge rule
- The exam will give you a scenario of pipeline "slow to start" — answer is EventBridge

### Trap 2: Stage Failure Doesn't Rollback Previous Stages
- If Deploy stage fails, the Build stage output is not automatically reverted
- CodePipeline stops execution at the failed stage
- Previous stages that succeeded are NOT rolled back

### Trap 3: Parallel Actions — RunOrder
- Actions with the same `RunOrder` run in parallel
- Actions with higher `RunOrder` wait for lower `RunOrder` to complete
- If one parallel action fails, the other parallel actions continue but the stage ultimately fails

### Trap 4: Manual Approval Timeout
- 7 days maximum wait for manual approval
- After 7 days, the pipeline action fails (not the whole pipeline — the approval action)
- You must configure SNS notification or the approver might not know about the pending approval

### Trap 5: Artifact Naming in Multi-Action Stages
- Each action's input artifact must match a previous action's output artifact name exactly
- Typos in artifact names cause pipeline configuration errors

### Trap 6: Cross-Account Artifact Access
- Pipeline's S3 artifact bucket must have bucket policy allowing target account access
- KMS key policy must allow target account to decrypt artifacts
- This is a common exam scenario for cross-account pipelines

### Trap 7: GitHub Integration Methods
- GitHub Action Version 1: uses OAuth token (legacy)
- GitHub Action Version 2: uses CodeConnections (preferred)
- The exam may distinguish between these — always prefer Version 2 / CodeConnections

### Tip: Pipeline Variables vs. Build Outputs
- Variables defined at pipeline level are available everywhere
- Build-exported variables use `#{NamespaceName.VariableName}` syntax
- Source variables: `#{SourceVariables.CommitId}`, `#{SourceVariables.BranchName}`

---

## 7. Practice Questions

**Q1.** A CodePipeline deploy stage fails. The DevOps team wants to retry only the failed deploy stage without re-running the build stage. What is the correct approach?

A) Restart the entire pipeline from the beginning  
B) Use the "Retry" action on the failed stage in the CodePipeline console  
C) Manually re-run the CodeBuild project  
D) Create a new pipeline execution with the same source commit

**Answer: B**  
*Explanation:* CodePipeline supports retrying a failed stage using the "Retry" button in the console (or `retry-stage-execution` API call). This re-runs only the failed stage using the same input artifacts from the previous successful stage, without re-running the entire pipeline.

---

**Q2.** A pipeline takes 60-90 seconds to start after a code push to CodeCommit. The source action has `PollForSourceChanges` set to its default value. How should the team reduce this latency?

A) Increase the polling frequency in CodePipeline settings  
B) Set `PollForSourceChanges: false` and create an EventBridge rule targeting the pipeline  
C) Use CodeBuild webhooks to trigger the pipeline  
D) Enable CodeCommit repository triggers to start the pipeline

**Answer: B**  
*Explanation:* `PollForSourceChanges: true` (default) causes CodePipeline to poll every ~60 seconds. Setting it to `false` and using an EventBridge rule that triggers the pipeline on CodeCommit state change events provides near-instant pipeline starts. EventBridge rules require an IAM role that allows the `codepipeline:StartPipelineExecution` action.

---

**Q3.** A company has CodePipeline in Account A deploying CloudFormation stacks to Account B. The deployment fails with "Access Denied" when assuming the cross-account role. Which TWO conditions must be met for the cross-account deployment to succeed?

A) The CodePipeline service role in Account A must have permission to assume the role in Account B  
B) The S3 artifact bucket policy must grant Account B read access  
C) CodeBuild must run in Account B's VPC  
D) The KMS key used to encrypt artifacts must grant Account B `kms:Decrypt` permissions  
E) The CodeCommit repository must be in Account B

**Answer: A, D**  
*Explanation:* For cross-account pipeline deployments: (A) The pipeline's service role must have `sts:AssumeRole` permission for the target account role. (D) The KMS key encrypting the S3 artifacts must have a key policy allowing Account B to decrypt. Additionally, the S3 bucket policy should allow Account B access (B is also correct for complete setup), but the question asks for TWO. A and D are the most critical — without either, the deployment specifically fails with access denied.

---

**Q4.** A team uses V2 CodePipeline. They want the pipeline to trigger only when changes occur in the `src/` directory of the `main` branch (not when only documentation files change). Which feature enables this?

A) A Lambda function in an Invoke stage that checks changed files  
B) V2 pipeline trigger with file path filters  
C) An EventBridge rule with a pattern matching `src/**`  
D) A CodeBuild pre-build phase that skips subsequent stages if no source changes

**Answer: B**  
*Explanation:* V2 pipelines support trigger configuration with file path filters. You can configure the pipeline to only trigger when pushes include changes in `src/**` and exclude changes in `docs/**`. This is a native feature of V2 pipelines using CodeConnections as the source.

---

**Q5.** A pipeline has three parallel actions in a Build stage (Unit Tests, Integration Tests, Security Scan) all with `RunOrder: 1`. The Integration Tests action fails. What is the behavior?

A) All three actions stop immediately when any one fails  
B) Unit Tests and Security Scan continue running; the Build stage fails after all RunOrder 1 actions complete  
C) The pipeline immediately stops and marks all actions as failed  
D) Security Scan is skipped; Unit Tests completes normally; pipeline continues

**Answer: B**  
*Explanation:* When parallel actions (same RunOrder) run, each runs to completion independently. A failure in one parallel action does not stop other parallel actions from completing. However, once all RunOrder 1 actions complete, if any failed, the overall stage fails and subsequent stages don't run.

---

**Q6.** A CodePipeline deploys to both staging (automatic) and production (manual approval required). The staging deployment failed due to a configuration error. The manual approval action is pending. What happens to the pipeline?

A) The manual approval action automatically rejects due to staging failure  
B) The pipeline stops at the failed staging deploy stage; the manual approval is not reached  
C) The manual approval action proceeds independently of the staging result  
D) The pipeline skips the failed staging stage and proceeds to manual approval

**Answer: B**  
*Explanation:* In CodePipeline, stages execute sequentially. If the staging deploy stage fails, the pipeline stops at that stage. The manual approval action (which is in a subsequent stage) is not reached. To reach production approval, the staging stage must succeed first. This enforces the gate pattern where you must have a successful staging deployment before approving production.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CodePipeline = orchestration, not execution (delegates to CodeBuild, CodeDeploy, etc.)
- Artifacts are stored in **S3** between stages
- V2 pipelines support: PR triggers, file path filters, PARALLEL/QUEUED execution modes
- `PollForSourceChanges: false` + EventBridge = best practice for near-instant pipeline starts
- Manual approval timeout = **7 days**
- Cross-account: need role trust + KMS key policy + S3 bucket policy
- Same `RunOrder` = parallel; higher `RunOrder` = sequential within stage
- Stage failure = pipeline stops at that stage; previous stages are NOT rolled back
- Retry a failed stage without re-running the entire pipeline

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Slow pipeline start (60s delay) | EventBridge trigger + `PollForSourceChanges: false` |
| Deploy to multiple AWS accounts | Cross-account IAM roles + KMS key policy + S3 bucket policy |
| Run tests in parallel | Multiple actions with same `RunOrder` in one stage |
| Require human gate before production | Manual Approval action with SNS notification |
| Trigger only on specific file changes | V2 pipeline trigger with file path filters |
| Retry failed deploy without full rebuild | Use "Retry stage" option on failed stage |
| Pass build outputs to deploy stage | CodeBuild `exported-variables` + pipeline namespace variables |

### Pipeline Action Category Summary
```
Source → Build → Test → Deploy → Approval → Invoke
```
- **Source:** CodeCommit, GitHub, S3, ECR
- **Build/Test:** CodeBuild, Jenkins, Device Farm
- **Deploy:** CodeDeploy, CloudFormation, ECS, Beanstalk, S3
- **Approval:** Manual
- **Invoke:** Lambda, Step Functions
