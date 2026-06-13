# 49 - SCPs and Permission Boundaries

## 1. Overview

Service Control Policies (SCPs) and Permission Boundaries are the two primary mechanisms for enforcing maximum permission limits in AWS. For DOP-C02, understand how these controls work together in multi-account environments to prevent privilege escalation and enforce organizational security policies.

**Key distinction:**
- **SCPs** — Organization-wide guardrails; limit ALL principals in an account or OU
- **Permission Boundaries** — Per-principal guardrails; limit a specific IAM user or role

---

## 2. Deep Dive

### Service Control Policies (SCPs)

**SCP fundamentals:**
```
SCPs apply to:
  - All IAM users in the account
  - All IAM roles in the account (including cross-account assumed roles)
  - The root user of the account
  
SCPs do NOT apply to:
  - The management account (root account of the organization)
  - Service-linked roles
  - AWS service resource-based policies (separate IAM evaluation)

SCP must ALLOW + IAM policy must ALLOW = Access granted
SCP denies override all IAM policies (even AdministratorAccess)
```

**SCP evaluation:**
```
For a principal in a member account:

Check SCPs inherited from all levels:
  Organization root SCP → OU SCP → Account SCP

Principal's IAM policy must allow action
AND all SCPs in the path must allow (or not deny)

If any SCP has an explicit Deny → BLOCKED
If no SCP allows the action → BLOCKED
If SCP allows AND IAM policy allows → PERMITTED
```

### SCP Strategy: Allow-list vs. Deny-list

```
Deny-list (default AWS approach):
  - AWS attaches FullAWSAccess SCP to root (allows everything)
  - You ADD deny policies to restrict specific actions
  - Simpler: start permissive, restrict as needed
  - Risk: accidental omissions are allowed

Allow-list:
  - Remove FullAWSAccess SCP
  - Create explicit allow for only what's needed
  - Stricter: start restrictive, explicitly allow
  - Better security but more operationally complex
```

### Common SCP Use Cases

```json
// 1. Prevent leaving AWS Organizations
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "organizations:LeaveOrganization",
    "Resource": "*"
  }]
}

// 2. Restrict to specific AWS regions
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "NotAction": [
      "iam:*",
      "organizations:*",
      "sts:*",
      "cloudfront:*",
      "route53:*",
      "support:*",
      "trustedadvisor:*",
      "waf:*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
      }
    }
  }]
}

// 3. Prevent disabling security services
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": [
      "guardduty:DeleteDetector",
      "guardduty:DisassociateFromMasterAccount",
      "guardduty:UpdateDetector",
      "config:DeleteConfigurationRecorder",
      "config:DeleteDeliveryChannel",
      "config:StopConfigurationRecorder",
      "cloudtrail:DeleteTrail",
      "cloudtrail:StopLogging",
      "cloudtrail:UpdateTrail"
    ],
    "Resource": "*"
  }]
}

// 4. Require MFA for sensitive actions
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": [
      "iam:CreateUser",
      "iam:CreateRole",
      "iam:AttachRolePolicy"
    ],
    "Resource": "*",
    "Condition": {
      "BoolIfExists": {
        "aws:MultiFactorAuthPresent": "false"
      }
    }
  }]
}

// 5. Prevent creation of public S3 buckets
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": [
      "s3:PutBucketPublicAccessBlock"
    ],
    "Resource": "*",
    "Condition": {
      "StringEquals": {
        "s3:PublicAccessBlockConfiguration/BlockPublicAcls": "false"
      }
    }
  }]
}

// 6. Require specific tags on EC2 resources
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": ["ec2:RunInstances"],
    "Resource": "arn:aws:ec2:*:*:instance/*",
    "Condition": {
      "Null": {
        "aws:RequestTag/CostCenter": "true"
      }
    }
  }]
}

// 7. Protect production accounts: require approval pattern
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": [
      "rds:DeleteDBInstance",
      "rds:DeleteDBCluster",
      "dynamodb:DeleteTable",
      "s3:DeleteBucket"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotLike": {
        "aws:PrincipalArn": "arn:aws:iam::*:role/ApprovedDestructiveOpsRole"
      }
    }
  }]
}
```

### Permission Boundaries in Depth

```
Permission boundary = policy attached to IAM principal
  that acts as an upper bound on effective permissions

Use case: Delegated administration
  - DevOps team can create IAM roles for applications
  - BUT the roles they create cannot exceed DevOps team's own permissions
  - Prevents privilege escalation through role creation

How it works:
  DevOps team has:
    - Identity policy: allows iam:CreateRole, iam:AttachRolePolicy
    - Permission boundary: allows only s3:*, ec2:*

  DevOps creates application role:
    - Attaches AdministratorAccess to the role
    - BUT must also attach the permission boundary
    - SCP can enforce this: Deny iam:CreateRole unless 
      aws:RequestTag/BoundaryApplied = "app-boundary-arn"

  Result: Application role has AdministratorAccess attached,
          but effective permissions are only s3:*, ec2:*
```

**Enforce permission boundary use via SCP:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "iam:CreateRole",
        "iam:PutRolePolicy",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy",
        "iam:DeleteRolePolicy"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::123456789012:policy/AppRoleBoundary"
        }
      }
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:DeleteRolePermissionsBoundary"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## 3. Configuration & Code Examples

### CloudFormation: SCP Deployment via AWS Organizations

```python
import boto3

org = boto3.client('organizations')

def deploy_security_scps():
    """Deploy security SCPs to organization OUs."""
    
    # Create SCP: prevent disabling security services
    security_scp = {
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Deny",
            "Action": [
                "guardduty:DeleteDetector",
                "config:StopConfigurationRecorder",
                "cloudtrail:StopLogging",
                "securityhub:DisableSecurityHub"
            ],
            "Resource": "*"
        }]
    }
    
    policy_response = org.create_policy(
        Name='PreventDisablingSecurityServices',
        Description='Prevents any principal from disabling key security services',
        Content=json.dumps(security_scp),
        Type='SERVICE_CONTROL_POLICY'
    )
    policy_id = policy_response['Policy']['PolicySummary']['Id']
    
    # Attach to root (applies to all accounts in org)
    root_id = org.list_roots()['Roots'][0]['Id']
    org.attach_policy(PolicyId=policy_id, TargetId=root_id)
    
    print(f"Deployed SCP {policy_id} to organization root")
    return policy_id
```

### OU Structure with SCP Inheritance

```
AWS Organizations:
  Root
  ├── Management OU (management account — SCPs don't apply)
  ├── Security OU
  │   └── Accounts: SecurityHub, CloudTrail, Config
  │   └── SCP: ReadOnly for most services (security team)
  ├── Production OU
  │   ├── SCP: AllowedRegions (us-east-1, eu-west-1 only)
  │   ├── SCP: NoDestructiveActions (require approval role)
  │   └── SCP: RequireTags (CostCenter, Owner required)
  ├── Staging OU
  │   └── SCP: AllowedRegions (us-east-1 only)
  └── Development OU
      └── SCP: AllowedRegions + budget limits
      └── Accounts: Dev team accounts

SCP Inheritance: Production OU inherits root SCPs + adds its own
Every account in Production OU: Root SCPs ∩ Production OU SCPs
```

---

## 4. DevOps Use Cases

### Use Case 1: Data Residency Enforcement

```
GDPR requirement: EU user data must stay in EU

SCP on EUData OU:
  Deny all services except eu-west-1 and eu-central-1
  Exception: IAM, STS (global services)
  
Result: Even if developer tries to create EU data resources 
  in us-east-1, SCP blocks it at the organization level
  No IAM policy can override this

CloudFormation StackSets still works:
  Management account deploys cross-account
  BUT: StackSet deploy to EU accounts can only create resources
       in allowed EU regions
```

### Use Case 2: Prevent Production Account Misuse

```
Production OU SCP stack:
  1. Require MFA for sensitive actions (delete DB, terminate instance)
  2. Prevent leaving the organization
  3. No disabling CloudTrail/GuardDuty/Config
  4. Require Owner and CostCenter tags on all resources
  5. No EC2 instance types larger than r5.4xlarge without approval role
  6. No public S3 buckets

Result: Even AdministratorAccess in production account
  cannot perform these blocked actions
```

---

## 5. Integration Points

| Service | SCP/PB Integration |
|---------|-------------------|
| **Organizations** | SCPs attached to root/OUs/accounts |
| **IAM** | Permission boundaries on users/roles |
| **CloudFormation StackSets** | StackSets respect SCPs in target accounts |
| **Config** | `iam-policy-no-statements-with-admin-access` rule |
| **Access Analyzer** | Validates policies against SCPs |
| **CloudTrail** | SCP violations logged as AccessDenied |
| **Security Hub** | SCP status via Config rules |

---

## 6. Exam Traps & Tips

### Trap 1: SCPs Don't Apply to Management Account
- The management account is NEVER affected by SCPs
- This is a design choice: ensures org management can always recover
- For prod workloads: use separate member accounts, not the management account

### Trap 2: SCPs Don't Grant Permissions
- SCPs only restrict (or allow if using allow-list approach)
- Even if SCP allows everything, the IAM identity policy still needs to grant access
- SCP = guardrails; IAM = actual grants

### Trap 3: Service-Linked Roles Bypass SCPs
- Service-linked roles are AWS-managed roles for specific AWS services
- SCPs do NOT apply to service-linked roles
- Example: ECS service-linked role, Auto Scaling service-linked role
- These are created automatically by AWS services and cannot be restricted via SCP

### Trap 4: NotAction Pattern for Regional Restriction
- Regional restriction SCP must use `NotAction` for global services
- Without `NotAction`: SCP blocks IAM, STS, CloudFront (globally available)
- Global services (IAM, STS, route53, cloudfront, support) must be excluded

### Trap 5: Permission Boundary vs. SCP Scope
- **SCP**: affects ALL principals in the account (users, roles, root)
- **Permission boundary**: affects ONLY the specific IAM principal it's attached to
- Use SCP for org-wide policy; PB for per-team/per-role restrictions

---

## 7. Practice Questions

**Q1.** An organization requires all EC2 instances to have a `CostCenter` tag. Without the tag, instance creation should fail regardless of the user's IAM permissions. Which mechanism achieves this?

A) IAM policy requiring tags on all users  
B) SCP with Deny on `ec2:RunInstances` when `aws:RequestTag/CostCenter` is null  
C) AWS Config rule that terminates non-tagged instances  
D) CloudFormation stack policy requiring tags

**Answer: B**  
*Explanation:* An SCP Deny condition on `ec2:RunInstances` with `"Null": {"aws:RequestTag/CostCenter": "true"}` blocks instance creation across ALL accounts in the OU without CostCenter tag. Even AdministratorAccess cannot override an SCP Deny. Config (C) detects after the fact but doesn't prevent creation. IAM policies (A) can be bypassed by users with IAM rights.

---

**Q2.** A DevOps team should be able to create IAM roles for applications, but the roles they create should not have more permissions than the team itself. Which mechanism prevents privilege escalation through role creation?

A) SCPs on the DevOps team's OU restricting iam:CreateRole  
B) Permission boundaries: require DevOps team to attach a specific permission boundary when creating roles (enforced via SCP condition on iam:PermissionsBoundary)  
C) Config rule that evaluates IAM role policies daily  
D) CloudTrail monitoring of iam:CreateRole calls

**Answer: B**  
*Explanation:* Permission boundaries prevent privilege escalation. By attaching a permission boundary to roles the DevOps team creates, those roles cannot exceed the boundary's allowed actions. To enforce this, an SCP with `Deny iam:CreateRole` when `iam:PermissionsBoundary` doesn't equal the specified boundary ARN forces the team to always apply the boundary. Without the SCP enforcement, the team could create roles without boundaries.

---

**Q3.** A company's SCP restricts all accounts to us-east-1 and eu-west-1 only. An engineer with AdministratorAccess in a member account tries to create an IAM user. The operation is denied. Why?

A) IAM is not available in eu-west-1  
B) The SCP regional restriction is incorrectly blocking IAM, which is a global service  
C) AdministratorAccess doesn't include iam:CreateUser  
D) The member account is the management account

**Answer: B**  
*Explanation:* A naive regional restriction SCP that blocks all services except us-east-1/eu-west-1 will accidentally block IAM, STS, and other global services. These services don't have a region in their API calls, so `aws:RequestedRegion` may not match the allowed regions. The SCP must use `NotAction` to exclude global services: IAM, STS, CloudFront, Route 53, Support, WAF (regional restrictions should use `NotAction`, not `Action`).

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **SCPs** don't grant permissions — they restrict what IAM can grant
- **SCPs** do NOT apply to management account or service-linked roles
- **Permission boundaries**: effective permissions = identity policy ∩ boundary ∩ SCPs
- Regional SCP restriction must use `NotAction` to exclude global services (IAM, STS, Route53)
- Explicit SCP Deny overrides all IAM Allows (even root / AdministratorAccess)
- Permission boundaries used for delegated admin (prevent privilege escalation)

### SCP vs. Permission Boundary

| | SCP | Permission Boundary |
|--|-----|---------------------|
| **Scope** | All principals in account/OU | Specific IAM user or role |
| **Purpose** | Org-wide guardrails | Per-principal maximum limit |
| **Attachment** | Account/OU/Root | IAM user/role |
| **Prevents** | Account-wide restriction | Privilege escalation |
| **Applied by** | Org management/delegated admin | IAM admin in account |
