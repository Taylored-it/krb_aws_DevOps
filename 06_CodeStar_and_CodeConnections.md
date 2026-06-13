# 06 - AWS CodeStar and CodeConnections

## 1. Overview

### AWS CodeStar (Legacy)
AWS CodeStar was a **unified development environment** that bundled CodeCommit/GitHub, CodeBuild, CodeDeploy, CodePipeline, and a project dashboard into a single experience. **AWS CodeStar is now deprecated** (no new projects after July 2024). The exam may still reference it in context of existing deployments.

### AWS CodeConnections (Formerly CodeStar Connections)
CodeConnections (previously called "CodeStar Connections") is the service that enables CodePipeline and other AWS developer tools to **connect to third-party source control providers**:
- GitHub
- GitHub Enterprise Server
- Bitbucket Cloud
- GitLab
- GitLab Self-Managed

**Where CodeConnections fits:**
```
[GitHub / Bitbucket / GitLab]
        |
        | (CodeConnections OAuth app installed)
        v
  [CodeConnections Connection ARN]
        |
        | (referenced in CodePipeline source action)
        v
  [CodePipeline Source Stage]
        |
        v
  [Build → Test → Deploy]
```

**Key point:** CodeConnections is what makes "GitHub Version 2" source actions work in CodePipeline, as opposed to the legacy OAuth-token-based "GitHub Version 1."

---

## 2. Deep Dive

### CodeConnections — Core Concepts

**Connection:**
- An authorization link between AWS and a third-party Git provider
- Status: `PENDING` → `AVAILABLE`
- A **human must complete the OAuth handshake** in the console/browser — this cannot be done via IaC alone (CloudFormation creates a PENDING connection; a person must then complete the authorization in the AWS console)
- Once `AVAILABLE`, the connection ARN is referenced in CodePipeline

**Connection States:**
```
CREATE CONNECTION (CloudFormation/Console/CLI)
    |
    v
Status: PENDING (not yet authorized)
    |
    | Human opens console → "Update pending connection"
    | → OAuth redirect to GitHub/Bitbucket
    | → User authorizes AWS app
    v
Status: AVAILABLE (authorized, ready to use)
```

> **Exam trap:** CloudFormation can CREATE a connection (status PENDING) but **cannot complete the authorization** — that requires a human browser session. This is a manual one-time step.

### CodeConnections vs. GitHub Action V1

| Feature | GitHub V1 (OAuth token) | GitHub V2 (CodeConnections) |
|---------|------------------------|----------------------------|
| Auth method | Personal Access Token | OAuth App / GitHub App |
| Token rotation | Manual | Automatic |
| Pull request triggers | No | Yes (V2 pipelines) |
| File path filters | No | Yes (V2 pipelines) |
| Branch filters | No | Yes (V2 pipelines) |
| Security | Less secure (token in pipeline) | More secure (managed connection) |
| Recommended | No (legacy) | Yes (current) |

### Supported Providers

| Provider | Connection Type |
|----------|----------------|
| GitHub | `GitHub` |
| GitHub Enterprise Server | `GitHubEnterpriseServer` |
| Bitbucket Cloud | `Bitbucket` |
| GitLab.com | `GitLab` |
| GitLab Self-Managed | `GitLabSelfManaged` |

### Host (For Self-Managed/Enterprise)

For self-hosted GitHub Enterprise or GitLab Self-Managed, you need a **Host** resource in addition to the connection:

```
Host: defines the URL and VPC config of your self-hosted Git server
Connection: references the Host + provider type
```

```yaml
# CloudFormation: Host for GitHub Enterprise Server
GitHubEnterpriseHost:
  Type: AWS::CodeConnections::Host
  Properties:
    Name: my-github-enterprise
    ProviderType: GitHubEnterpriseServer
    ProviderEndpoint: https://github.mycompany.com
    VpcConfiguration:
      VpcId: vpc-12345678
      SubnetIds:
        - subnet-12345678
      SecurityGroupIds:
        - sg-12345678
      TlsCertificate: <base64-encoded-cert>
```

### IAM Permissions for CodeConnections

```json
{
  "Effect": "Allow",
  "Action": [
    "codestar-connections:UseConnection"
  ],
  "Resource": "arn:aws:codestar-connections:us-east-1:123456789012:connection/connection-id"
}
```

The pipeline's service role needs `codestar-connections:UseConnection` to use a connection as a source.

For cross-account: the connection must be in the **same account as the pipeline** (connections are not cross-account).

---

## 3. Configuration & Code Examples

### CloudFormation: Create CodeConnections Connection

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  GitHubConnection:
    Type: AWS::CodeConnections::Connection
    Properties:
      ConnectionName: github-myorg
      ProviderType: GitHub
      Tags:
        - Key: Team
          Value: DevOps

Outputs:
  ConnectionArn:
    Value: !Ref GitHubConnection
    Description: "Connection ARN (will be PENDING until manually authorized)"
```

**Important:** After deploying, a team member must:
1. Go to CodeConnections in AWS Console
2. Find the connection with status "Pending"
3. Click "Update pending connection"
4. Complete OAuth authorization with GitHub

### CodePipeline with GitHub V2 Source

```yaml
MyPipeline:
  Type: AWS::CodePipeline::Pipeline
  Properties:
    PipelineType: V2
    Stages:
      - Name: Source
        Actions:
          - Name: GitHubSource
            ActionTypeId:
              Category: Source
              Owner: AWS
              Provider: CodeStarSourceConnection  # Still uses this provider name!
              Version: '1'
            Configuration:
              ConnectionArn: !Ref GitHubConnection
              FullRepositoryId: myorg/myrepo
              BranchName: main
              OutputArtifactFormat: CODE_ZIP
              DetectChanges: 'true'  # Enables automatic trigger via webhook
            OutputArtifacts:
              - Name: SourceOutput
            Namespace: SourceVariables
```

> **Exam trap:** Even though the service is now called "CodeConnections," the CodePipeline action provider is still `CodeStarSourceConnection`. This is a common source of confusion.

### V2 Pipeline with Pull Request Triggers

```yaml
MyPipeline:
  Type: AWS::CodePipeline::Pipeline
  Properties:
    PipelineType: V2
    Triggers:
      - ProviderType: CodeStarSourceConnection
        GitConfiguration:
          SourceActionName: GitHubSource
          Push:
            - Branches:
                Includes:
                  - main
                  - release/*
              FilePaths:
                Includes:
                  - src/**
                  - tests/**
                Excludes:
                  - docs/**
                  - '*.md'
          PullRequest:
            - Events:
                - OPEN
                - UPDATED
                - CLOSED
              Branches:
                Includes:
                  - main
```

### Using CodeConnections in CDK

```python
import aws_cdk as cdk
from aws_cdk import (
    aws_codepipeline as codepipeline,
    aws_codepipeline_actions as pipeline_actions,
)

# Reference existing connection (must be AVAILABLE)
connection_arn = "arn:aws:codestar-connections:us-east-1:123456789012:connection/abc-123"

source_output = codepipeline.Artifact()
source_action = pipeline_actions.CodeStarConnectionsSourceAction(
    action_name="GitHub_Source",
    connection_arn=connection_arn,
    output=source_output,
    owner="myorg",
    repo="myrepo",
    branch="main",
    trigger_on_push=True,
)
```

---

## 4. DevOps Use Cases

### Use Case 1: GitHub to AWS CI/CD Pipeline
```
1. Create CodeConnections connection (PENDING)
2. DevOps engineer authorizes connection via console
3. Connection status → AVAILABLE
4. CodePipeline source action references connection ARN
5. Every push to main → webhook triggers pipeline
6. CodeBuild: tests + docker build
7. CodeDeploy: Blue/Green to ECS
```

### Use Case 2: Multiple Repositories, Single Pipeline
```yaml
# Pull from multiple GitHub repos in same pipeline
Stages:
  - Name: Source
    Actions:
      - Name: AppSource
        Provider: CodeStarSourceConnection
        Configuration:
          FullRepositoryId: myorg/app-repo
          ConnectionArn: !Ref GitHubConnection
        OutputArtifacts:
          - Name: AppSource
      - Name: InfraSource
        Provider: CodeStarSourceConnection
        Configuration:
          FullRepositoryId: myorg/infra-repo
          ConnectionArn: !Ref GitHubConnection
        OutputArtifacts:
          - Name: InfraSource
```

### Use Case 3: Feature Branch Preview Environments
```
PR opened to main branch (V2 pipeline trigger)
  → Pipeline triggers on PR event
  → CodeBuild: builds + tests PR code
  → Deploy to ephemeral preview environment (unique URL)
  → Post preview URL as GitHub PR comment (via Lambda action)
PR merged/closed → pipeline tears down preview environment
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodePipeline** | Source action using connection ARN |
| **CodeBuild** | Source provider for direct builds from GitHub |
| **GitHub/Bitbucket/GitLab** | OAuth-based connection to provider |
| **IAM** | `codestar-connections:UseConnection` in pipeline role |
| **CloudFormation** | Creates PENDING connections; cannot authorize |
| **EventBridge** | Push/PR events routed through CodeConnections webhooks |

---

## 6. Exam Traps & Tips

### Trap 1: CloudFormation Cannot Authorize Connections
- CloudFormation can create a connection (PENDING state)
- A human must manually authorize in the console
- Automated pipelines cannot complete this step
- Plan for this as a manual operational step when setting up new environments

### Trap 2: Provider Still Called "CodeStarSourceConnection"
- The service was renamed from "CodeStar Connections" to "CodeConnections"
- But in CloudFormation, CodePipeline, and APIs, the provider name is still `CodeStarSourceConnection`
- IAM action still uses `codestar-connections:*`
- The exam may use either name — understand they're the same

### Trap 3: Cross-Account Connections
- A CodeConnections connection is tied to the **account where it was created**
- You cannot share a connection across accounts
- Each account needs its own connection to the same GitHub org/repo
- Exception: the connection can be used by pipelines in the same account that created it

### Trap 4: GitHub V1 vs V2 Features
- PR triggers ONLY work with GitHub V2 (CodeConnections)
- Branch/file filters ONLY work with V2 pipelines using CodeConnections
- If exam asks about PR-triggered CI, answer involves CodeConnections

### Trap 5: DetectChanges Setting
- `DetectChanges: true` enables webhook-based automatic pipeline triggers
- `DetectChanges: false` means the pipeline won't auto-trigger on push (only manual or external trigger)
- Default is `true` for CodeConnections sources

### Tip: CodeStar (Project Service) vs CodeConnections
- **AWS CodeStar** (project management service) = DEPRECATED
- **CodeStar Connections** (now CodeConnections) = ACTIVE, used for third-party Git connections
- Don't confuse these two on the exam

---

## 7. Practice Questions

**Q1.** A DevOps team creates a CloudFormation stack that includes an `AWS::CodeConnections::Connection` resource for GitHub. After deploying the stack, the CodePipeline fails to start with "Connection is in PENDING state." What must happen next?

A) Re-deploy the CloudFormation stack with a different connection name  
B) A team member must navigate to CodeConnections in the AWS console and complete the OAuth authorization with GitHub  
C) Run `aws codeconnections activate-connection` to change the status to AVAILABLE  
D) Wait 10 minutes for AWS to automatically complete the connection authorization

**Answer: B**  
*Explanation:* CloudFormation can create a CodeConnections connection resource, but it cannot complete the OAuth authorization flow with GitHub. A human must go to the AWS console, find the pending connection, and complete the authorization by logging into GitHub. This is a one-time manual step that cannot be automated via IaC.

---

**Q2.** A company wants their CodePipeline to automatically trigger only when changes are pushed to files in the `src/` directory of the `main` branch of their GitHub repository. What is required?

A) GitHub V1 source action with a Lambda function to filter changed files  
B) GitHub V2 source action (CodeConnections) with a V2 pipeline and file path filter triggers  
C) An EventBridge rule with a content filter on the `src/` path  
D) A CodeBuild pre-build phase that exits early if no `src/` files changed

**Answer: B**  
*Explanation:* File path filtering for pipeline triggers is a feature of V2 CodePipeline with CodeConnections (GitHub V2) source. V2 pipelines support trigger configurations with both branch filters and file path includes/excludes. The legacy GitHub V1 source action does not support this natively.

---

**Q3.** A CodePipeline in Account A needs to use source code from a GitHub repository. A CodeConnections connection was created in Account B (a shared tooling account). Can the pipeline in Account A use this connection?

A) Yes, connections can be shared across accounts via resource-based policies  
B) No, a CodeConnections connection can only be used in the same account where it was created  
C) Yes, by specifying the cross-account connection ARN in the source action  
D) Yes, by assuming an IAM role in Account B that has connection access

**Answer: B**  
*Explanation:* CodeConnections connections are account-scoped — they cannot be used across AWS accounts. Account A must create its own connection to the GitHub repository. Each account that needs GitHub source access must have its own authorized connection.

---

**Q4.** A team uses a V2 CodePipeline with a GitHub source. They want the pipeline to trigger when a pull request is opened against the `main` branch OR when code is pushed directly to `main`. Which combination of trigger configurations achieves this?

A) Two separate pipelines — one for PRs and one for direct pushes  
B) A single V2 pipeline with trigger configuration specifying both `Push` (branch: main) and `PullRequest` (branches: main, events: OPEN, UPDATED) in the GitConfiguration  
C) Configure `DetectChanges: true` in the source action — it automatically handles both push and PR events  
D) Use EventBridge rules to detect both push and PR events and trigger the pipeline separately

**Answer: B**  
*Explanation:* V2 pipelines with CodeConnections support both `Push` and `PullRequest` trigger configurations in the same pipeline. You can configure the `Push` trigger for direct commits to `main` and the `PullRequest` trigger with `OPEN` and `UPDATED` events for pull requests targeting `main`. Both triggers point to the same pipeline.

---

**Q5.** In CodePipeline, when using GitHub as a source provider, what is the CodePipeline action provider name that must be specified in the `ActionTypeId`?

A) `GitHub`  
B) `CodeConnections`  
C) `CodeStarSourceConnection`  
D) `GitHubEnterpriseServer`

**Answer: C**  
*Explanation:* Even though the service has been renamed from "CodeStar Connections" to "CodeConnections," the CodePipeline action provider name remains `CodeStarSourceConnection`. This is the value used in both CloudFormation (`Provider: CodeStarSourceConnection`) and the CodePipeline console. The exam may test this naming inconsistency.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CodeConnections (formerly CodeStar Connections) = third-party Git integration
- CloudFormation creates PENDING connections; **human must complete OAuth** to make AVAILABLE
- Pipeline action provider is still `CodeStarSourceConnection` (not CodeConnections)
- IAM action uses `codestar-connections:UseConnection`
- Connections are **account-scoped** — no cross-account sharing
- GitHub V2 (CodeConnections) enables: PR triggers, branch filters, file path filters
- `DetectChanges: true` = webhook-based auto-trigger; `false` = manual trigger only

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Need PR-triggered pipelines | CodeConnections + V2 pipeline + PullRequest trigger |
| Need file-path-filtered triggers | CodeConnections + V2 pipeline + FilePaths trigger config |
| GitHub source in new account | Create new connection per account (not shareable) |
| Automate connection setup | Use CloudFormation (PENDING) + manual console authorization |
| GitHub Enterprise self-hosted | Create Host resource first, then Connection referencing Host |
| Legacy GitHub V1 with PAT | Migrate to V2 CodeConnections for security + features |

### CodeStar vs CodeConnections Summary
| Service | Status | Purpose |
|---------|--------|---------|
| AWS CodeStar (project management) | **DEPRECATED** | Project dashboard, bundled CI/CD setup |
| AWS CodeConnections (formerly CodeStar Connections) | **ACTIVE** | Third-party Git provider integration |
