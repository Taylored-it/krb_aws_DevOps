# 01 - AWS CodeCommit

## 1. Overview

AWS CodeCommit is a **fully managed, private Git repository service** hosted on AWS. It eliminates the need to operate your own source control system and integrates natively with other AWS developer tools (CodeBuild, CodePipeline, CodeDeploy).

**Where it fits in the DevOps lifecycle:**
```
[Developer Workstation]
        |
        | git push
        v
  [CodeCommit Repo]  <--- Triggers CodePipeline / CodeBuild
        |
        v
  [CI/CD Pipeline]
```

**Key facts for DOP-C02:**
- Hosted Git — fully compatible with standard Git clients
- Uses AWS IAM for authentication (no separate user/password management)
- Supports HTTPS and SSH access
- No size limits on repositories (unlike some competitors)
- **Note: AWS announced CodeCommit is no longer accepting new customers (as of 2024).** Existing users can continue using it. The exam still tests it — understand its concepts and how to migrate away.

---

## 2. Deep Dive

### Repository Structure
- Standard Git objects: blobs, trees, commits, tags, branches
- Default branch is configurable (main, master, etc.)
- Supports pull requests, code reviews, approval rules

### Authentication Methods

| Method | How it works | IAM entity |
|--------|-------------|------------|
| HTTPS (Git credentials) | Username/password generated in IAM | IAM user only |
| HTTPS (AWS CLI credential helper) | Uses AWS credentials via `credential.helper` | IAM user, role, federated |
| SSH | SSH key uploaded to IAM user profile | IAM user only |
| HTTPS with AWS Managed Keys | Via `git-remote-codecommit` (GRC) | IAM user, role, federated |

> **Exam trap:** Federated users and IAM roles **cannot** use HTTPS Git credentials or SSH keys — they must use the **AWS CLI credential helper** or **git-remote-codecommit (GRC)**.

### IAM Policies for CodeCommit

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codecommit:GitPull",
        "codecommit:GitPush",
        "codecommit:CreateBranch",
        "codecommit:DeleteBranch",
        "codecommit:GetBranch",
        "codecommit:ListBranches"
      ],
      "Resource": "arn:aws:codecommit:us-east-1:123456789012:MyRepo"
    }
  ]
}
```

**Managed policies:**
- `AWSCodeCommitFullAccess` — full admin
- `AWSCodeCommitPowerUser` — no repo deletion
- `AWSCodeCommitReadOnly` — read-only
- `AmazonCodeGuruReviewerFullAccess` — for code reviews

### Notifications and Triggers

**Repository triggers** (older, simpler):
- Invoke Lambda or send to SNS on push, branch creation, etc.
- Configured per-repository

**EventBridge (recommended):**
- More flexible than triggers
- Can react to pull request events, comments, approvals
- Routes to Lambda, SQS, Step Functions, etc.

```
CodeCommit Event --> EventBridge Rule --> Target (Lambda, SNS, SQS)
```

**Example EventBridge rule for PR creation:**
```json
{
  "source": ["aws.codecommit"],
  "detail-type": ["CodeCommit Pull Request State Change"],
  "detail": {
    "event": ["pullRequestCreated"],
    "repositoryNames": ["MyRepo"]
  }
}
```

### Approval Rule Templates
- Define minimum number of approvals before merging
- Can require specific IAM users/roles to approve
- Templates can be applied to multiple repositories

```
Approval Rule Template:
  - Required approvals: 2
  - Approval pool: arn:aws:iam::123456789012:role/SeniorDevs
```

### Cross-Account Access
- CodeCommit repository lives in Account A
- Developers in Account B need access
- Solution: IAM role in Account A with CodeCommit permissions + trust policy for Account B

```
Account B Developer
    |
    | assume role
    v
Account A IAM Role (CodeCommit access)
    |
    v
CodeCommit Repo (Account A)
```

### CodeCommit + CodeGuru Reviewer
- Automatically reviews pull requests for code quality
- Detects security vulnerabilities, bugs, performance issues
- Uses ML models trained on millions of code reviews
- Integration: enable in CodeGuru Reviewer console, associate repository

---

## 3. Configuration & Code Examples

### Setting up HTTPS access (credential helper)
```bash
git config --global credential.helper '!aws codecommit credential-helper $@'
git config --global credential.UseHttpPath true
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/MyRepo
```

### Using git-remote-codecommit (GRC) — recommended for roles/federation
```bash
pip install git-remote-codecommit
git clone codecommit::us-east-1://MyRepo
# With a specific profile:
git clone codecommit::us-east-1://profile@MyRepo
```

### CloudFormation: Create a CodeCommit Repository
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyCodeCommitRepo:
    Type: AWS::CodeCommit::Repository
    Properties:
      RepositoryName: MyApplication
      RepositoryDescription: "Application source code"
      Triggers:
        - Name: MainBranchTrigger
          DestinationArn: !GetAtt MyLambdaFunction.Arn
          Branches:
            - main
          Events:
            - push
      Tags:
        - Key: Environment
          Value: Production
```

### Setting up notifications via EventBridge
```yaml
# CloudFormation EventBridge Rule
MyCodeCommitNotificationRule:
  Type: AWS::Events::Rule
  Properties:
    Name: CodeCommitPRNotification
    EventPattern:
      source:
        - aws.codecommit
      detail-type:
        - CodeCommit Pull Request State Change
      detail:
        event:
          - pullRequestCreated
          - pullRequestMergeStatusUpdated
    State: ENABLED
    Targets:
      - Arn: !Ref MySNSTopic
        Id: SNSTarget
```

### Branching Strategy Example (GitFlow adapted for CodeCommit)
```
main (protected, approval rules required)
  |
  +-- develop (integration branch)
        |
        +-- feature/TICKET-123
        +-- feature/TICKET-456
        +-- hotfix/CRITICAL-789
```

---

## 4. DevOps Use Cases

### Use Case 1: Branch Protection + Automated CI Trigger
1. Developer pushes to `feature/*` branch
2. EventBridge detects push, triggers CodeBuild for unit tests
3. Developer opens PR to `develop`
4. Approval rule requires 1 peer review + passing CI status
5. Merge triggers CodePipeline for deploy to dev environment

### Use Case 2: Automated Security Scanning on Push
```
git push --> CodeCommit --> EventBridge --> Lambda
                                              |
                                     Trigger CodeBuild
                                     (SAST scan with Bandit/Semgrep)
                                              |
                                     Post results to PR comments
```

### Use Case 3: Cross-Account Repository Sharing
- Central "shared libraries" repo in tooling account
- Application teams in separate accounts pull via assumed role
- Each team's CodePipeline uses a cross-account role to access source

### Use Case 4: Migrate from GitHub to CodeCommit
```bash
# Mirror an existing repo
git clone --mirror https://github.com/org/repo.git
cd repo.git
git remote add codecommit codecommit::us-east-1://NewRepo
git push codecommit --mirror
```

---

## 5. Integration Points

| Service | How CodeCommit integrates |
|---------|--------------------------|
| **CodePipeline** | Source stage: polls or uses EventBridge for changes |
| **CodeBuild** | Source provider: pulls code for build jobs |
| **CodeDeploy** | Indirectly via CodePipeline |
| **CodeGuru Reviewer** | Auto-reviews PRs for quality/security |
| **Lambda** | Via repository triggers or EventBridge |
| **SNS** | Notifications on repository events |
| **EventBridge** | Rich event routing for any repository action |
| **IAM** | Auth/authz for all repository access |
| **CloudTrail** | Audit log of all API calls |
| **KMS** | Repositories encrypted at rest (AWS managed or customer managed) |

### CodePipeline Source Stage Configuration
```yaml
# In CodePipeline CloudFormation
- Name: Source
  Actions:
    - Name: SourceAction
      ActionTypeId:
        Category: Source
        Owner: AWS
        Provider: CodeCommit
        Version: '1'
      Configuration:
        RepositoryName: MyApplication
        BranchName: main
        PollForSourceChanges: 'false'  # Use EventBridge instead!
      OutputArtifacts:
        - Name: SourceOutput
```

> **Exam trap:** `PollForSourceChanges: false` is the best practice — use EventBridge for event-driven pipeline triggers. Polling introduces latency and unnecessary API calls.

---

## 6. Exam Traps & Tips

### Trap 1: Authentication for IAM Roles
- **Wrong:** IAM roles can use SSH keys with CodeCommit
- **Right:** IAM roles must use AWS CLI credential helper or git-remote-codecommit (GRC)
- Federated identity (SSO/SAML) = same as role = must use GRC

### Trap 2: Polling vs Event-Driven
- `PollForSourceChanges: true` = CodePipeline polls every minute (slower, more API calls)
- `PollForSourceChanges: false` + EventBridge = instant pipeline trigger on push
- **Always prefer EventBridge** for new pipelines

### Trap 3: Approval Rules vs Branch Restrictions
- Approval rules prevent merging without required approvals
- IAM policies prevent unauthorized pushes to protected branches (e.g., deny `codecommit:GitPush` on `main`)
- These are **complementary**, not interchangeable

### Trap 4: Encryption
- All CodeCommit repositories are encrypted at rest by default using AWS managed KMS keys
- You CAN specify a customer-managed key (CMK) for additional control
- Data in transit is encrypted via HTTPS/SSH

### Trap 5: Trigger vs EventBridge
- Repository triggers: simpler, fewer event types, less filtering
- EventBridge: richer events (PRs, comments, approvals), better routing, recommended for new integrations

### Trap 6: CodeCommit Availability
- CodeCommit is **not available in all AWS regions**
- If the exam mentions a region where CodeCommit isn't available, the answer might involve replicating to a supported region or using a different source provider

### Tip: Notification Rules
- You can create "Notification Rules" (separate from triggers) that send to Chatbot/SNS
- These appear in the console as "Notify" settings and are backed by EventBridge under the hood

---

## 7. Practice Questions

**Q1.** A DevOps team uses CodeCommit for their Git repository. Developers use IAM roles (assumed via SSO federation) to access AWS resources. They are unable to clone the repository using SSH keys uploaded to IAM. What is the correct solution?

A) Generate HTTPS Git credentials in IAM for each federated user  
B) Use the AWS CLI credential helper with `git config --global credential.helper`  
C) Install and use git-remote-codecommit (GRC) with the `codecommit://` URL scheme  
D) Use CodeCommit's built-in OAuth integration

**Answer: C**  
*Explanation:* IAM roles and federated identities cannot use SSH keys or HTTPS Git credentials (those require IAM users). The correct approach is `git-remote-codecommit (GRC)` which uses the standard AWS credential chain (works with roles, federation, and environment credentials). Option B (credential helper) also works but GRC is the more modern and recommended approach. Both B and C are technically valid, but GRC (C) is the AWS-recommended solution for roles/federation.

---

**Q2.** A CodePipeline is configured with a CodeCommit source stage. The team notices that pipeline executions sometimes start 60-90 seconds after a git push. How should a DevOps engineer reduce this latency to near-zero?

A) Increase the polling frequency in CodePipeline settings  
B) Set `PollForSourceChanges: false` and create an EventBridge rule to trigger the pipeline  
C) Use CodeCommit repository triggers instead of CodePipeline's built-in polling  
D) Switch to CodeBuild webhooks

**Answer: B**  
*Explanation:* By default, CodePipeline polls CodeCommit every minute, causing up to 60-second delays. Setting `PollForSourceChanges: false` disables polling, and an EventBridge rule triggers the pipeline immediately on a push event. This is the AWS-recommended pattern for event-driven pipelines.

---

**Q3.** A security team requires that all code merged into the `main` branch of a CodeCommit repository must be reviewed by at least two senior engineers from the `SeniorDevs` IAM group. What is the MOST appropriate implementation?

A) Create an IAM policy that denies GitPush to main for non-senior users  
B) Create an approval rule template requiring 2 approvals from the SeniorDevs IAM group ARN, applied to the repository  
C) Use CodeGuru Reviewer to automatically approve PRs from senior engineers  
D) Create a Lambda function triggered on push that validates the commit author

**Answer: B**  
*Explanation:* CodeCommit approval rule templates allow you to define the minimum number of approvals and restrict approvers to specific IAM users/roles/groups. This directly enforces the peer review requirement. Option A prevents direct pushes but doesn't enforce the review workflow. Options C and D are workarounds that don't natively enforce the requirement.

---

**Q4.** A team wants to receive Slack notifications whenever a pull request is created or updated in CodeCommit. What is the MOST operationally efficient architecture?

A) CodeCommit Trigger → Lambda → Slack API  
B) CodeCommit → EventBridge Rule → SNS → AWS Chatbot → Slack  
C) CodeCommit → EventBridge Rule → Lambda → Slack webhook  
D) CloudTrail → CloudWatch Logs → Metric Filter → SNS → Slack

**Answer: B**  
*Explanation:* The recommended AWS-native pattern uses EventBridge to detect CodeCommit PR events, routes to SNS, and uses AWS Chatbot to deliver to Slack. This requires no custom Lambda code and is the "most operationally efficient" because it's serverless, managed, and requires minimal maintenance. Option C also works but requires maintaining Lambda code.

---

**Q5.** An organization has CodeCommit repositories in Account A (tooling) and needs Application teams in Accounts B and C to use these repositories in their CodePipeline Source stages. What is required?

A) Replicate the repositories to each account using CodeCommit mirroring  
B) Create IAM cross-account roles in Account A with CodeCommit permissions; update each pipeline's service role to assume the Account A role  
C) Make the repositories public  
D) Use S3 to export repository contents and share across accounts

**Answer: B**  
*Explanation:* For cross-account CodeCommit access, you create an IAM role in the account that owns the repository (Account A) with the necessary CodeCommit permissions, with a trust policy allowing the pipeline service roles in Accounts B and C to assume it. The CodePipeline in each application account then assumes this role to access the source. This is the standard cross-account pattern for AWS developer tools.

---

**Q6.** A CodeCommit repository contains sensitive financial code. The security team wants all repository activity audited, including who viewed, cloned, and pushed code. Which service provides this capability with NO additional configuration required?

A) CodeCommit access logs (enable in repository settings)  
B) AWS CloudTrail (automatically logs all CodeCommit API calls)  
C) VPC Flow Logs (captures network-level access)  
D) Amazon Macie (scans for sensitive data patterns)

**Answer: B**  
*Explanation:* AWS CloudTrail automatically logs all CodeCommit API calls (GitPull, GitPush, CreateRepository, etc.) to CloudTrail without any additional configuration. This provides a complete audit trail of all repository interactions. The other options either don't exist (A), operate at the wrong level (C), or serve a different purpose (D).

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CodeCommit = fully managed private Git; integrates natively with AWS CI/CD tools
- **IAM roles and federated users** must use `git-remote-codecommit (GRC)` — NOT SSH or HTTPS Git credentials
- **HTTPS Git credentials** only work for **IAM users** (not roles)
- Always use **EventBridge** (not polling) for triggering CodePipeline from CodeCommit
- **Approval rule templates** enforce PR review requirements (minimum approvals + specific approvers)
- All repositories **encrypted at rest by default** (AWS managed KMS key)
- **CloudTrail** audits all CodeCommit API calls automatically

### Decision Rules
| Scenario | Decision |
|----------|----------|
| Need to trigger pipeline immediately on push | Set `PollForSourceChanges: false` + EventBridge rule |
| Federated/SSO user needs Git access | Use git-remote-codecommit (GRC) |
| Enforce peer review on protected branch | Use approval rule templates |
| Send Slack notifications on PR events | EventBridge → SNS → AWS Chatbot |
| Audit who accessed the repository | CloudTrail (automatic, no config needed) |
| Cross-account repository access | IAM role in repo account + cross-account trust |

### Operational Best Practices
1. Disable polling; use EventBridge for all pipeline triggers
2. Apply approval rule templates to production branches
3. Use GRC for all machine/role-based access
4. Tag repositories for cost allocation and compliance
5. Enable CodeGuru Reviewer for automated PR analysis
6. Use IAM policies to prevent direct pushes to `main`/`master`
