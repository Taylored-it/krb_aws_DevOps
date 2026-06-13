# 17 - Systems Manager: Parameter Store and Patch Manager

## 1. Overview

This file covers two critical SSM subsystems:
1. **Parameter Store** — Centralized configuration and secrets storage
2. **Patch Manager** — Automated OS patching across EC2 fleets

Both are **heavily tested on DOP-C02** and appear in pipeline, security, and operational scenarios.

---

## 2. Deep Dive: Parameter Store

### What Is Parameter Store?

SSM Parameter Store is a **secure, hierarchical storage** for configuration data and secrets. It integrates natively with AWS services (Lambda, EC2, CodeBuild, ECS, etc.).

**Parameter types:**

| Type | Description | Encryption | Cost |
|------|-------------|-----------|------|
| String | Plain text value | No | Free |
| StringList | Comma-separated values | No | Free |
| SecureString | Encrypted with KMS | YES (KMS) | Free (standard tier) |

**Standard vs. Advanced Parameters:**

| Feature | Standard | Advanced |
|---------|----------|---------|
| Max value size | 4 KB | 8 KB |
| Parameter policies | No | Yes (expiration, notifications) |
| Max parameters/account | 10,000 | Unlimited |
| Cost | Free | $0.05/10,000 API interactions |

### Parameter Hierarchy

Parameters are organized hierarchically using `/path/to/parameter`:

```
/myapp/prod/database/url
/myapp/prod/database/username
/myapp/prod/database/password
/myapp/prod/api/stripe-key
/myapp/staging/database/url
/myapp/staging/database/password
/shared/certificates/wildcard-cert
/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2  (AWS managed)
```

**Benefits of hierarchy:**
- Get all parameters for an environment with a single API call
- Apply IAM policies at path level
- Clear organization

```bash
# Get all parameters for prod environment
aws ssm get-parameters-by-path \
  --path "/myapp/prod/" \
  --recursive \
  --with-decryption

# Get single parameter
aws ssm get-parameter \
  --name "/myapp/prod/database/password" \
  --with-decryption

# Put parameter
aws ssm put-parameter \
  --name "/myapp/prod/database/password" \
  --value "MySecurePassword123!" \
  --type SecureString \
  --key-id "arn:aws:kms:us-east-1:123456789012:key/my-key" \
  --overwrite
```

### CloudFormation Dynamic References

Reference Parameter Store values in CloudFormation without Lambda:

```yaml
# Reference String parameter
DatabaseEndpoint:
  Type: AWS::RDS::DBInstance
  Properties:
    MasterUsername: '{{resolve:ssm:/myapp/prod/database/username}}'
    # Cannot use SSM reference for SecureString in all resource properties

# Reference specific version
OldValue: '{{resolve:ssm:/myapp/prod/api-key:5}}'  # Version 5

# Reference SecureString (for most resource properties)
DBPassword: '{{resolve:ssm-secure:/myapp/prod/database/password}}'
```

> **Exam trap:** `{{resolve:ssm-secure:...}}` only works with specific CloudFormation resource properties. Not all properties support SecureString resolution.

### Parameter Store Integration with CodeBuild

```yaml
# In buildspec.yml
env:
  parameter-store:
    DB_PASSWORD: /myapp/prod/database/password  # Path only (no ARN needed)
    API_KEY: /myapp/prod/stripe/key
  secrets-manager:
    GITHUB_TOKEN: arn:aws:secretsmanager:us-east-1:123456789012:secret:github-token
```

**Required IAM permissions:**
```json
{
  "Effect": "Allow",
  "Action": ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath"],
  "Resource": "arn:aws:ssm:us-east-1:123456789012:parameter/myapp/prod/*"
}
```

### Parameter Store Versioning

- Each put creates a new version
- Maximum 100 versions per parameter (older versions deleted automatically for standard tier)
- Reference specific version: `/my/param:5`
- Reference latest: `/my/param` (no version = latest)

### Advanced Parameter Policies

With Advanced tier, you can add policies to parameters:

```json
[
  {
    "Type": "Expiration",
    "Version": "1.0",
    "Attributes": {
      "Timestamp": "2025-12-31T23:59:59.000Z"
    }
  },
  {
    "Type": "ExpirationNotification",
    "Version": "1.0",
    "Attributes": {
      "Before": "15",
      "Unit": "Days"
    }
  },
  {
    "Type": "NoChangeNotification",
    "Version": "1.0",
    "Attributes": {
      "After": "30",
      "Unit": "Days"
    }
  }
]
```

- `Expiration` — Delete parameter on date
- `ExpirationNotification` — Notify via EventBridge N days before expiration
- `NoChangeNotification` — Notify via EventBridge if parameter unchanged for N days

### Parameter Store vs. Secrets Manager

| Feature | Parameter Store | Secrets Manager |
|---------|----------------|----------------|
| Cost | Free (standard) | $0.40/secret/month |
| Automatic rotation | No | YES (built-in for RDS, Redshift, etc.) |
| Secret rotation Lambda | No built-in | Yes (AWS-managed Lambda) |
| Cross-account access | Limited | Yes (resource-based policy) |
| Max secret size | 4 KB (8 KB advanced) | 65 KB |
| Automatic versioning | Basic (100 max) | Full (AWSCURRENT, AWSPREVIOUS) |
| RDS native integration | No | YES |
| Use case | Configuration, non-rotating secrets | Database passwords, API keys with rotation |

> **Exam trap — most common:** Use **Secrets Manager** for anything requiring **automatic rotation** (database passwords, API keys). Use **Parameter Store** for static configuration values and non-rotating secrets (free tier sufficient).

---

## 3. Deep Dive: Patch Manager

### What Is Patch Manager?

SSM Patch Manager automates OS and application patching for EC2 instances and on-premises servers. It's the AWS-recommended solution for fleet patching at scale.

### Key Concepts

**Patch Baseline:**
- Defines which patches are approved for installation
- AWS provides pre-configured baselines per OS (AmazonLinux2017.09, Windows Server 2019, Ubuntu, etc.)
- You can create custom baselines

**Patch Group:**
- Tag-based grouping of instances
- Instances tagged `Patch Group: WebServers` form a patch group
- Each patch group uses a specific baseline

**Maintenance Window:**
- Scheduled time for patching (and other operations)
- Example: Sundays 2:00 AM - 4:00 AM
- Can include tasks: Run Command, Automation, Step Functions invocations
- Cutoff: operations stop N minutes before window ends (to allow safe completion)

```
Maintenance Window
├── Target: Instances (by tag or explicit list)
├── Schedule: cron(0 2 ? * SUN *)
├── Duration: 2 hours
├── Cutoff: 30 minutes
└── Tasks:
    ├── Pre-patch task (backup, drain from LB)
    ├── Patch task (AWS-RunPatchBaseline)
    └── Post-patch task (health check, re-add to LB)
```

**Patch Compliance:**
- Tracks which instances are compliant with their baseline
- States: `Compliant`, `NonCompliant`, `Unknown`
- Visible in SSM Compliance dashboard and AWS Config

### Patch Approval Methods

**Auto-approval rules:**
```json
{
  "PatchRules": [
    {
      "PatchFilterGroup": {
        "PatchFilters": [
          {"Key": "CLASSIFICATION", "Values": ["SecurityUpdates", "BugFixes"]},
          {"Key": "SEVERITY", "Values": ["Critical", "Important"]}
        ]
      },
      "ApproveAfterDays": 7,  // Auto-approve 7 days after release
      "EnableNonSecurity": false,
      "ComplianceLevel": "HIGH"
    }
  ]
}
```

**Explicit approval list:**
- Specific patch IDs that are explicitly approved
- Useful for patch-by-patch control

**Explicit rejection list:**
- Specific patch IDs that should NEVER be installed
- Used to block patches that cause issues

### Patch Baseline Hierarchy

```
Predefined Baseline (AWS-managed) 
  → Cannot be modified
  → Used if no custom baseline is associated

Custom Baseline
  → Created by customer
  → Associated with Patch Group(s)
  → Overrides predefined for those groups
```

### Patch Manager CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CustomPatchBaseline:
    Type: AWS::SSM::PatchBaseline
    Properties:
      Name: AmazonLinux2SecurityBaseline
      Description: "Security patches for Amazon Linux 2"
      OperatingSystem: AMAZON_LINUX_2
      ApprovalRules:
        PatchRules:
          - PatchFilterGroup:
              PatchFilters:
                - Key: CLASSIFICATION
                  Values:
                    - SecurityUpdates
                - Key: SEVERITY
                  Values:
                    - Critical
                    - Important
            ApproveAfterDays: 3
            ComplianceLevel: HIGH
          - PatchFilterGroup:
              PatchFilters:
                - Key: CLASSIFICATION
                  Values:
                    - BugFixes
            ApproveAfterDays: 14
            ComplianceLevel: LOW
      ApprovedPatchesComplianceLevel: CRITICAL
      RejectedPatches:
        - 'kernel-4.14.151'  # Block specific problematic patch

  ProdMaintenanceWindow:
    Type: AWS::SSM::MaintenanceWindow
    Properties:
      Name: ProductionPatchWindow
      Description: "Weekly patching for production"
      Schedule: 'cron(0 2 ? * SUN *)'
      Duration: 3
      Cutoff: 1
      AllowUnassociatedTargets: false

  ProdMaintenanceWindowTarget:
    Type: AWS::SSM::MaintenanceWindowTarget
    Properties:
      WindowId: !Ref ProdMaintenanceWindow
      ResourceType: INSTANCE
      Targets:
        - Key: tag:PatchGroup
          Values:
            - Production

  PatchTask:
    Type: AWS::SSM::MaintenanceWindowTask
    Properties:
      WindowId: !Ref ProdMaintenanceWindow
      Targets:
        - Key: WindowTargetIds
          Values:
            - !Ref ProdMaintenanceWindowTarget
      TaskType: RUN_COMMAND
      TaskArn: AWS-RunPatchBaseline
      Priority: 1
      MaxConcurrency: '25%'   # Patch 25% of instances at a time
      MaxErrors: '20%'         # Allow 20% error rate before stopping
      TaskInvocationParameters:
        MaintenanceWindowRunCommandParameters:
          Parameters:
            Operation:
              - Install
            RebootOption:
              - RebootIfNeeded
```

### Patch Scan vs. Patch Install

```bash
# Scan only (check compliance, don't install)
aws ssm send-command \
  --document-name "AWS-RunPatchBaseline" \
  --parameters '{"Operation":["Scan"]}'

# Install patches
aws ssm send-command \
  --document-name "AWS-RunPatchBaseline" \
  --parameters '{"Operation":["Install"],"RebootOption":["RebootIfNeeded"]}'
```

---

## 4. DevOps Use Cases

### Use Case 1: Environment-Specific Configuration
```
/myapp/dev/database/host     → dev-rds.cluster.local
/myapp/staging/database/host → staging-rds.cluster.local
/myapp/prod/database/host    → prod-rds.cluster.local

Lambda reads parameter based on STAGE env var:
  param_path = f"/myapp/{os.environ['STAGE']}/database/host"
  host = ssm.get_parameter(Name=param_path)['Parameter']['Value']
```

### Use Case 2: Secrets Rotation Notification
```
Advanced parameter policy: ExpirationNotification (15 days before)
  → EventBridge receives notification event
  → Lambda triggered to rotate the value
  → Lambda updates /myapp/prod/database/password
  → Lambda updates RDS password to match
  → Notification sent to security team
```

### Use Case 3: Zero-Downtime Patch Management
```
Maintenance Window: Sunday 2-4 AM
Pre-patch task: Lambda removes instances from ALB target group
Patch task: AWS-RunPatchBaseline (Install, RebootIfNeeded)
Post-patch task: Lambda re-adds instances to ALB + health check
MaxConcurrency: 25% (never patch more than 25% at once)
MaxErrors: 5% (stop if >5% fail)
```

---

## 5. Integration Points

| Feature | Integration |
|---------|-------------|
| **Parameter Store** | CodeBuild (`env.parameter-store`), Lambda, CloudFormation |
| **Parameter Store** | EventBridge (parameter changed events) |
| **Parameter Store** | KMS (SecureString encryption) |
| **Patch Manager** | Maintenance Windows (scheduling) |
| **Patch Manager** | EventBridge (patch compliance events) |
| **Patch Manager** | AWS Config (compliance reporting) |
| **Patch Manager** | SNS (maintenance window notifications) |

---

## 6. Exam Traps & Tips

### Trap 1: Secrets Manager vs. Parameter Store (Most Important)
- **Need automatic rotation?** → Secrets Manager
- **Static config, free?** → Parameter Store
- **Database password for RDS?** → Secrets Manager (native integration)
- **Application settings, API endpoints?** → Parameter Store
- **Both store secrets** — the question is rotation and cost

### Trap 2: Parameter Store Tiers
- Standard = free, 4 KB, no policies
- Advanced = $0.05/10k API calls, 8 KB, parameter policies
- Upgrading standard to advanced is easy; downgrading requires no policies first

### Trap 3: Patch Group Tag
- Instances must be tagged with `Patch Group: <name>` (exact case!)
- The maintenance window target uses this tag
- Missing or misspelled tag = instance not patched in maintenance window

### Trap 4: MaxConcurrency vs. MaxErrors
- `MaxConcurrency` = how many instances to patch simultaneously (%, count, or "unlimited")
- `MaxErrors` = how many errors before the task stops
- `MaxConcurrency: 1` = patches one instance at a time (safe but slow)
- `MaxErrors: 0` = stop at first failure

### Trap 5: Scan vs. Install
- `Scan` = check which patches are missing, report compliance, don't install
- `Install` = actually install patches
- Many pipelines scan first (for compliance reporting), then install in maintenance window

### Tip: AWS-Managed Patch Baselines
AWS provides default baselines:
- `AWS-AmazonLinux2DefaultPatchBaseline`
- `AWS-WindowsServerDefaultPatchBaseline`
- `AWS-UbuntuDefaultPatchBaseline`
- `AWS-CentOSDefaultPatchBaseline`

Custom baselines can reference these as the parent baseline.

---

## 7. Practice Questions

**Q1.** A Lambda function needs to retrieve database credentials at runtime. The credentials require automatic rotation every 90 days. Which service should store these credentials?

A) SSM Parameter Store (Standard tier) with a manual rotation Lambda  
B) AWS Secrets Manager with RDS native integration and automatic rotation  
C) SSM Parameter Store (Advanced tier) with expiration policy  
D) S3 bucket with encryption and pre-signed URLs

**Answer: B**  
*Explanation:* AWS Secrets Manager is purpose-built for secrets requiring automatic rotation. It has native integration with RDS, Redshift, and DocumentDB to update both the secret value and the database password simultaneously. The rotation is handled by an AWS-managed Lambda function. Parameter Store doesn't have built-in rotation capability.

---

**Q2.** A company wants to apply different OS patches to production servers (security patches only, approved after 7 days) versus development servers (all patches, approved immediately). How should this be configured in Patch Manager?

A) Create one patch baseline with conditional logic based on instance tags  
B) Create two separate patch baselines with different approval rules, and associate each baseline with the corresponding patch group via tags  
C) Use a single maintenance window with different patch commands per environment  
D) Apply patches manually in dev and use Patch Manager only for production

**Answer: B**  
*Explanation:* Create two custom patch baselines with different approval rules. Prod baseline: security updates only with 7-day auto-approval. Dev baseline: all patches with immediate approval. Tag prod instances with `Patch Group: Production` and dev instances with `Patch Group: Development`. Associate each baseline with the corresponding patch group.

---

**Q3.** A maintenance window is configured to patch 200 production EC2 instances starting Sunday at 2 AM. The window duration is 3 hours with a 30-minute cutoff. `MaxConcurrency` is set to `25%` and `MaxErrors` to `10%`. What does this mean?

A) 25% of instances are patched per hour; 10% can fail per hour before stopping  
B) At any point, only 25% (50) instances are being patched simultaneously; if more than 10% (20) fail, the task stops  
C) 25 instances are patched first; if 10 fail in the first batch, the rest are skipped  
D) Patches are applied to 25% of instances, with 10% of patches being optional

**Answer: B**  
*Explanation:* `MaxConcurrency: 25%` means at any given time, up to 50 (25% of 200) instances are being patched simultaneously. `MaxErrors: 10%` means if more than 20 (10% of 200) instances fail to patch successfully, the task stops and remaining instances are not patched. The 30-minute cutoff means no new patch operations start within 30 minutes of the window end.

---

**Q4.** An application deployed on EC2 uses configuration stored in SSM Parameter Store at the path `/myapp/prod/config`. A new team member accidentally updates the parameter with an incorrect value. How can the previous correct value be restored?

A) Roll back the parameter using the SSM console's "Undo" button  
B) Retrieve a previous version of the parameter using its version number and restore it  
C) Restore the parameter from an automatic S3 backup  
D) Use CloudTrail to find the previous value and manually re-enter it

**Answer: B**  
*Explanation:* SSM Parameter Store keeps a version history of parameters (up to 100 versions for standard tier). The previous correct version can be retrieved using `aws ssm get-parameter --name "/myapp/prod/config" --version 5` (for example) and then restored by putting that value back. CloudTrail records the API call that changed the parameter but may not capture the value if it's a SecureString.

---

**Q5.** A team wants EC2 instances in a private VPC to retrieve SSM Parameter Store values without internet access. The VPC has no NAT Gateway. What is the minimum configuration required?

A) Configure an internet-facing ALB to proxy Parameter Store requests  
B) Create a VPC endpoint for `ssm` and `ec2messages` services  
C) Create a VPC interface endpoint for the `ssm` service  
D) Create a VPC interface endpoint for the `ssm` service and enable private DNS

**Answer: D**  
*Explanation:* For EC2 instances in a private VPC to call the SSM API (including Parameter Store), a VPC interface endpoint for the `ssm` service is required. Private DNS must be enabled so that `ssm.us-east-1.amazonaws.com` resolves to the private endpoint IP. Without private DNS, the instance would still try to resolve to a public IP. For full SSM functionality (Run Command, Session Manager), you also need `ec2messages` and `ssmmessages` endpoints.

---

## 8. Summary / Key Operational Rules

### Parameter Store Key Facts
- Hierarchy: `/app/env/component/setting`
- Types: String, StringList, SecureString (KMS encrypted)
- Standard: Free, 4 KB, no policies; Advanced: $0.05/10k, 8 KB, policies
- Versioning: max 100 versions (standard); older versions auto-deleted
- CloudFormation: `{{resolve:ssm:/path}}` or `{{resolve:ssm-secure:/path}}`
- CodeBuild: `env.parameter-store: {VAR: /path/to/param}`

### Patch Manager Key Facts
- Patch Baseline = what to install/approve
- Patch Group = which instances (via `Patch Group` tag)
- Maintenance Window = when to patch (schedule + duration + cutoff)
- `MaxConcurrency` = how many instances at once
- `MaxErrors` = when to stop
- `Scan` = assess only; `Install` = actually patch
- AWS provides default baselines per OS

### Decision: Parameter Store vs. Secrets Manager

| Need | Service |
|------|---------|
| Auto rotation (DB passwords) | Secrets Manager |
| Static config (endpoints, flags) | Parameter Store |
| RDS/Redshift password rotation | Secrets Manager |
| Free storage (4 KB limit OK) | Parameter Store |
| Cross-account secret sharing | Secrets Manager |
| Advanced parameter policies | Parameter Store Advanced |
| AWS-native pipeline integration | Parameter Store |
