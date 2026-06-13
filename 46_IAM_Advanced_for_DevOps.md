# 46 - IAM Advanced for DevOps

## 1. Overview

IAM is foundational to every AWS DevOps pattern. For DOP-C02, the focus is on advanced IAM patterns: cross-account access, permission boundaries, role chaining, OIDC federation for CI/CD, and the principle of least privilege applied to DevOps pipelines.

**Advanced IAM topics for DOP-C02:**
- Cross-account role assumption patterns
- Permission boundaries (limit maximum effective permissions)
- Resource-based policies vs. identity-based policies
- OIDC federation for CI/CD (GitHub Actions, GitLab CI)
- Service control policies (SCPs) — covered in depth in file 49
- IAM conditions for fine-grained access control
- Session policies and role chaining

---

## 2. Deep Dive

### Cross-Account Role Assumption

```
Account A (developer)          Account B (production)
  ├── Developer IAM User         ├── DeployRole
  │   └── Policy: sts:AssumeRole │   ├── Trust: Account A
  │       Resource: DeployRole   │   └── Policy: deploy permissions
  └── Developer assumes role ──→ ──→ API calls with DeployRole

Policy in Account A (allow assuming the role):
{
  "Effect": "Allow",
  "Action": "sts:AssumeRole",
  "Resource": "arn:aws:iam::ACCOUNT_B:role/DeployRole"
}

Trust policy in Account B (allow Account A to assume):
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT_A:root"},
  "Action": "sts:AssumeRole"
}
```

### Permission Boundaries

Permission boundaries limit the maximum permissions a principal can have, even if their identity-based policies grant more:

```
Effective permissions = 
  Identity policy ∩ Permission boundary ∩ SCPs

Example:
  Identity policy: allows s3:*, ec2:*, rds:*
  Permission boundary: allows only s3:GetObject, s3:PutObject
  Effective permissions: s3:GetObject, s3:PutObject ONLY

Use case: Allow teams to create IAM roles, but prevent privilege escalation
  - DevOps team can create roles for their applications
  - But created roles cannot have permissions the DevOps team doesn't have
  - Permission boundary on created role = DevOps team's own boundaries
```

```json
// Permission boundary: application role cannot exceed this
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "dynamodb:GetItem",
        "dynamodb:PutItem"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": ["iam:*", "sts:AssumeRole"],
      "Resource": "*"
    }
  ]
}
```

### IAM Conditions for Fine-Grained Access

```json
// Allow EC2 actions only in specific region
{
  "Effect": "Allow",
  "Action": "ec2:*",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": "us-east-1"
    }
  }
}

// Allow only if MFA is present
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {
      "aws:MultiFactorAuthPresent": "true"
    }
  }
}

// Deny if credentials are older than 4 hours
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "NumericGreaterThan": {
      "aws:MultiFactorAuthAge": 14400
    }
  }
}

// Allow S3 write only to paths matching the user's username
{
  "Effect": "Allow",
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::my-bucket/${aws:username}/*"
}

// Allow tagging only with owner tag matching their user identity
{
  "Effect": "Allow",
  "Action": "ec2:RunInstances",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:RequestTag/Owner": "${aws:username}"
    }
  }
}
```

### OIDC Federation for CI/CD

**GitHub Actions → AWS without long-lived credentials:**

```
GitHub Actions Workflow
  ↓
GitHub generates OIDC token (JWT)
  → Contains: repo name, branch, workflow, actor
  ↓
GitHub Actions AWS Credentials Action
  → Calls AWS STS: AssumeRoleWithWebIdentity
  → Sends OIDC token to AWS
  ↓
AWS IAM verifies token with GitHub's OIDC endpoint
  → Checks trust policy conditions
  ↓
Returns temporary credentials (1 hour max)
  ↓
Workflow uses temporary credentials for AWS calls
```

```yaml
# GitHub Actions workflow
name: Deploy to AWS
on:
  push:
    branches: [main]

permissions:
  id-token: write    # Required for OIDC
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeployRole
          aws-region: us-east-1
      
      - name: Deploy to ECS
        run: aws ecs update-service --cluster prod --service my-app --force-new-deployment
```

```json
// IAM Role trust policy for GitHub Actions OIDC
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:*"
        }
      }
    }
  ]
}
```

**More specific conditions (restrict by branch):**
```json
// Only allow from main branch
"StringEquals": {
  "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
}

// Only allow for specific environment
"StringEquals": {
  "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:environment:production"
}
```

### Role Chaining

```
Account A: CodePipeline Role
  Assumes → Account B: Deployment Role
  Assumes → Account C: Database Migration Role

Maximum chain: 1 hour per link
Maximum combined: still 1 hour from original AssumeRole
Role chaining uses temporary credentials from previous role

Use case:
  CI/CD in Account A → deploy to Account B → migrate DB in Account C
```

### IAM Access Analyzer

```
Analyzes resource policies to find external access:
  - S3 bucket policies allowing external accounts
  - IAM roles with external trust relationships
  - KMS keys accessible externally
  - Lambda with public resource policy
  - SQS queues accessible externally

Generates findings for review:
  - External access: accessible from outside your organization
  - Unused access: permissions granted but never used (last 90 days)
  
Integration: findings flow to Security Hub
EventBridge: findings trigger automated review/remediation
```

---

## 3. Configuration & Code Examples

### CloudFormation: OIDC Provider and GitHub Role

```yaml
# Create OIDC provider for GitHub Actions
GitHubOIDCProvider:
  Type: AWS::IAM::OIDCProvider
  Properties:
    Url: https://token.actions.githubusercontent.com
    ClientIdList:
      - sts.amazonaws.com
    ThumbprintList:
      - 6938fd4d98bab03faadb97b34396831e3780aea1

# IAM Role for GitHub Actions
GitHubActionsRole:
  Type: AWS::IAM::Role
  Properties:
    RoleName: GitHubActions-Deploy-Role
    AssumeRolePolicyDocument:
      Version: '2012-10-17'
      Statement:
        - Effect: Allow
          Principal:
            Federated: !Sub 'arn:aws:iam::${AWS::AccountId}:oidc-provider/token.actions.githubusercontent.com'
          Action: sts:AssumeRoleWithWebIdentity
          Condition:
            StringEquals:
              'token.actions.githubusercontent.com:aud': sts.amazonaws.com
            StringLike:
              'token.actions.githubusercontent.com:sub': 'repo:my-org/my-repo:*'
    Policies:
      - PolicyName: DeployPolicy
        PolicyDocument:
          Version: '2012-10-17'
          Statement:
            - Effect: Allow
              Action:
                - ecr:GetAuthorizationToken
                - ecr:BatchCheckLayerAvailability
                - ecr:PutImage
                - ecr:InitiateLayerUpload
                - ecr:UploadLayerPart
                - ecr:CompleteLayerUpload
              Resource: '*'
            - Effect: Allow
              Action:
                - ecs:UpdateService
                - ecs:DescribeServices
              Resource: !Sub 'arn:aws:ecs:${AWS::Region}:${AWS::AccountId}:service/production/*'
```

### Least Privilege Policy for CodePipeline

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ArtifactBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-codepipeline-artifacts/*"
    },
    {
      "Sid": "CodeBuildAccess",
      "Effect": "Allow",
      "Action": [
        "codebuild:BatchGetBuilds",
        "codebuild:StartBuild"
      ],
      "Resource": "arn:aws:codebuild:us-east-1:123456789012:project/my-*"
    },
    {
      "Sid": "KMSForArtifacts",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:123456789012:key/KEY_ID"
    }
  ]
}
```

### Delegate IAM with Permission Boundary

```python
import boto3
import json

iam = boto3.client('iam')

# Create an application role with permission boundary
# Teams can create roles but can't escape the boundary
def create_app_role(role_name, service_trust, permission_boundary_arn):
    """Create an IAM role with permission boundary to prevent privilege escalation."""
    
    trust_policy = json.dumps({
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": service_trust},
            "Action": "sts:AssumeRole"
        }]
    })
    
    role = iam.create_role(
        RoleName=role_name,
        AssumeRolePolicyDocument=trust_policy,
        PermissionsBoundary=permission_boundary_arn,  # Limits max permissions
        Description=f'Application role with boundary {permission_boundary_arn}'
    )
    
    return role['Role']['Arn']

# DevOps team can create app roles, but any role they create
# is bounded by APP_ROLE_BOUNDARY which prevents IAM/STS actions
```

---

## 4. DevOps Use Cases

### Use Case 1: Secure CI/CD Without Long-Lived Credentials

```
Before (insecure):
  GitHub Actions uses IAM user with access key stored as secret
  Long-lived credentials → if leaked, perpetual access
  Access keys can be forgotten/rotated infrequently

After (secure with OIDC):
  GitHub Actions → OIDC token → AssumeRoleWithWebIdentity
  Credentials valid for 1 hour only (auto-expire)
  No static secrets stored in GitHub
  Trust restricted to specific repo/branch/environment
  IAM Access Analyzer detects if trust is too broad
```

### Use Case 2: Multi-Account Pipeline Access

```
Pipeline account (CodePipeline):
  CodePipeline role assumes cross-account roles:
    → Dev account: DevDeployRole (dev deploy permissions)
    → Staging account: StagingDeployRole
    → Production account: ProdDeployRole (more restrictive)

Production role has MFA condition:
  AssumeRole condition: aws:MultiFactorAuthPresent = true
  Forces human with MFA for production deployments
  
Permission boundary on prod role:
  Can deploy ECS, update Lambda versions
  Cannot modify IAM, cannot change KMS policies
  Cannot create/delete production databases
```

---

## 5. Integration Points

| Service | IAM Integration |
|---------|----------------|
| **STS** | Cross-account role assumption, OIDC federation |
| **CodePipeline** | Service roles for each stage, cross-account actions |
| **CodeBuild** | Service role for build environment |
| **Lambda** | Execution role (what Lambda can do) |
| **ECS** | Task execution role + task role separation |
| **Access Analyzer** | Finds external access in resource policies |
| **Config** | Rules for IAM compliance (MFA, password policy, key rotation) |
| **Organizations** | SCPs limit maximum permissions across accounts |

---

## 6. Exam Traps & Tips

### Trap 1: Permission Boundary ≠ SCP
- **Permission boundary**: limits maximum permissions for a specific IAM principal
- **SCP**: limits maximum permissions for all principals in an account/OU
- Permission boundaries are identity-based; SCPs are organizational
- Both use intersection logic: effective = identity policy ∩ boundary ∩ SCP

### Trap 2: Resource Policy AND Identity Policy = Union? No!
- For actions on the SAME account: IAM identity policy OR resource policy can grant access
- For CROSS-ACCOUNT: BOTH identity policy AND resource policy must allow
- This is a common trap: cross-account S3 access needs both the user's policy AND the bucket policy

### Trap 3: OIDC Token Claims vs. Role ARN
- Trust policy conditions match against JWT claims from the OIDC provider
- GitHub: `sub` claim = `repo:org/repo:ref:refs/heads/main`
- Too broad: `"StringLike": {"sub": "repo:my-org/*"}` — any repo in org can assume role
- Too narrow: won't work if claim format differs from expected

### Trap 4: Role Chaining Maximum Duration
- Each `AssumeRole` starts a new session, maximum 1 hour per link in the chain
- You cannot create 3-hop chain to extend to 3 hours
- For long-running processes: use Lambda (up to 15 min) + SFN (unlimited with Lambda tasks)

### Trap 5: IAM is Eventually Consistent
- IAM changes may take several seconds to propagate globally
- After creating/updating a policy, there may be a brief window before it's effective
- In automated scripts: add short delay after IAM changes before testing

---

## 7. Practice Questions

**Q1.** A DevOps team uses GitHub Actions for CI/CD. They currently store AWS access keys as GitHub secrets to authenticate. Security team flagged this as a risk. What is the recommended solution?

A) Encrypt the access keys before storing them as GitHub secrets  
B) Configure AWS IAM OIDC provider for GitHub Actions and create an IAM role with trust conditions restricted to the specific repository; GitHub Actions uses OIDC to get temporary credentials  
C) Use a shorter AWS access key rotation policy (monthly)  
D) Store access keys in AWS Secrets Manager and retrieve them in workflows

**Answer: B**  
*Explanation:* OIDC federation for GitHub Actions eliminates the need for long-lived AWS access keys entirely. GitHub generates a short-lived OIDC token (JWT) per workflow run. The IAM role's trust policy verifies this token with conditions on the repository and branch. AWS returns temporary credentials valid for ~1 hour. No static secrets are stored anywhere. This is the AWS-recommended best practice for GitHub Actions → AWS authentication.

---

**Q2.** A developer with `AdministratorAccess` attached to their IAM user cannot perform `iam:CreateRole` due to a permission error. What is the most likely cause?

A) `iam:CreateRole` requires root account access  
B) A permission boundary on the developer's IAM user excludes `iam:CreateRole`  
C) `iam:CreateRole` is blocked by the S3 bucket policy  
D) The IAM service is temporarily unavailable

**Answer: B**  
*Explanation:* Even with `AdministratorAccess` policy attached, a permission boundary overrides it for the intersection. If the permission boundary attached to the user doesn't include `iam:CreateRole`, the effective permissions don't include it despite AdministratorAccess granting it. Effective permissions = identity policy ∩ permission boundary.

---

**Q3.** A Lambda function in Account A needs to access an S3 bucket in Account B. The S3 bucket policy in Account B allows `s3:GetObject` for the Lambda function's execution role ARN. The Lambda's execution role policy also allows `s3:GetObject` on the bucket. Yet access is denied. What is missing?

A) Nothing is missing — this configuration should work  
B) The Lambda function needs to be in the same VPC as the S3 bucket  
C) This description is already correct for cross-account — both the identity policy AND bucket policy must allow; since both do, it should work. If still failing, check for explicit Deny in SCPs  
D) The S3 bucket needs to enable cross-region replication

**Answer: C**  
*Explanation:* For cross-account S3 access, BOTH the identity-based policy (Lambda's execution role) AND the resource-based policy (S3 bucket policy) must grant access. The question states both do, so theoretically it should work. If access is still denied, check for explicit Deny statements in SCPs in Account B that might override the bucket policy grant. An explicit Deny anywhere always wins.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Cross-account access: BOTH identity policy AND resource policy must allow
- Permission boundary: limits maximum permissions (identity policy ∩ boundary)
- OIDC for CI/CD: no static credentials; trust conditions restrict to specific repo/branch
- Role chaining: each link max 1 hour; chain doesn't extend total
- IAM Access Analyzer: finds external access in resource-based policies
- Explicit Deny always wins over any Allow

### Policy Evaluation Logic

```
Is there an explicit Deny? → DENY
Is there an Allow in SCP? → No → DENY
Is there an Allow in Permission Boundary? → No → DENY
Is there an Allow in identity policy OR resource policy? 
  → Same account: either one suffices
  → Cross-account: BOTH required
→ ALLOW
```
