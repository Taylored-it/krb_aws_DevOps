# 11 - CloudFormation Advanced: StackSets and Nested Stacks

## 1. Overview

This file covers two major advanced CloudFormation features:
1. **Nested Stacks** — Breaking large templates into reusable modules
2. **StackSets** — Deploying stacks to multiple accounts and regions simultaneously

These are among the most heavily tested CloudFormation topics on DOP-C02.

---

## 2. Deep Dive

### Part 1: Nested Stacks

#### What and Why

A **nested stack** is a CloudFormation stack created as a resource within another stack (the "parent" or "root" stack). Use nested stacks to:
- Break large templates into manageable modules
- Reuse common patterns (e.g., standard VPC, standard security groups)
- Stay under the 500-resource limit per stack
- Separate concerns (networking, compute, data)

```
Root Stack (master)
├── VPC Stack (nested) → creates VPC, subnets, route tables
├── Database Stack (nested) → creates RDS with VPC outputs
├── Application Stack (nested) → creates ECS/EC2 with VPC + DB outputs
└── Monitoring Stack (nested) → creates CloudWatch dashboards/alarms
```

#### Creating Nested Stacks

```yaml
# Parent stack (master.yaml)
AWSTemplateFormatVersion: '2010-09-09'
Parameters:
  Environment:
    Type: String

Resources:
  VPCStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://s3.amazonaws.com/my-templates/vpc.yaml
      Parameters:
        Environment: !Ref Environment
        VpcCidr: 10.0.0.0/16
      TimeoutInMinutes: 15
      NotificationARNs:
        - !Ref MySNSTopic
      Tags:
        - Key: NestedStack
          Value: VPC

  DatabaseStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: VPCStack
    Properties:
      TemplateURL: https://s3.amazonaws.com/my-templates/database.yaml
      Parameters:
        VpcId: !GetAtt VPCStack.Outputs.VpcId           # Reference nested stack output
        SubnetIds: !GetAtt VPCStack.Outputs.PrivateSubnets
        Environment: !Ref Environment

  ApplicationStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: DatabaseStack
    Properties:
      TemplateURL: https://s3.amazonaws.com/my-templates/application.yaml
      Parameters:
        VpcId: !GetAtt VPCStack.Outputs.VpcId
        PublicSubnets: !GetAtt VPCStack.Outputs.PublicSubnets
        DatabaseEndpoint: !GetAtt DatabaseStack.Outputs.Endpoint
        Environment: !Ref Environment
```

#### Accessing Nested Stack Outputs

```yaml
# From parent stack, access child stack outputs:
DatabaseEndpoint: !GetAtt DatabaseStack.Outputs.Endpoint
#                          ↑                    ↑
#                   Logical resource ID    Output key in nested template
```

#### Nested Stack Update Behavior

- Updating parent stack → CloudFormation checks if nested stack's parameters changed
- If nested stack parameters changed → child stack is updated
- If template URL changed → child stack is updated with new template
- `DependsOn` in parent controls execution order

#### Nested Stack Best Practices

1. **Template storage:** Always store nested templates in S3 (not inline)
2. **Versioning:** Use S3 versioning or date-stamped paths for template versioning
3. **Package command:** Use `aws cloudformation package` to upload local templates to S3 and generate packaged template with S3 URLs

```bash
# Package nested stacks (uploads to S3, generates URLs)
aws cloudformation package \
  --template-file master.yaml \
  --s3-bucket my-cf-templates \
  --s3-prefix my-app/2024-01/ \
  --output-template-file packaged-master.yaml

# Deploy packaged template
aws cloudformation deploy \
  --template-file packaged-master.yaml \
  --stack-name MyAppStack \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM CAPABILITY_AUTO_EXPAND
```

---

### Part 2: CloudFormation StackSets

#### What and Why

**CloudFormation StackSets** extend stack functionality to deploy to multiple AWS accounts and/or regions with a single operation. Use StackSets for:
- Deploying security baselines across all accounts in an AWS Organization
- Provisioning mandatory logging/monitoring in all regions
- Enforcing compliance (IAM roles, SCPs, Config rules) org-wide
- Creating foundational network infrastructure across accounts

```
Management Account
        |
        v
  StackSet (master template)
        |
    ┌───┼───┐
    ↓   ↓   ↓
Acct A  Acct B  Acct C   (Account Targets)
us-east-1  us-east-1  us-east-1
eu-west-1  eu-west-1  eu-west-1   (Region Targets)
```

#### StackSet Permission Models

**Self-Managed Permissions:**
- You create IAM roles manually in each target account
- `AWSCloudFormationStackSetAdministrationRole` in admin account
- `AWSCloudFormationStackSetExecutionRole` in each target account
- Works for accounts NOT in an AWS Organization

**Service-Managed Permissions (Recommended for Organizations):**
- Uses AWS Organizations delegated admin
- Automatic role creation in target accounts
- Can deploy to entire OU or all accounts in org
- No manual IAM role setup required

```
Organization Root
├── Management Account (StackSet admin)
│   └── AWSCloudFormationStackSetAdministrationRole (if self-managed)
│
├── OU: Production
│   ├── Account 111 → Stack instance
│   │   └── AWSCloudFormationStackSetExecutionRole
│   └── Account 222 → Stack instance
│
└── OU: Development
    ├── Account 333 → Stack instance
    └── Account 444 → Stack instance
```

#### StackSet Operations

```yaml
# CloudFormation: Create StackSet (self-managed)
MyStackSet:
  Type: AWS::CloudFormation::StackSet
  Properties:
    StackSetName: SecurityBaseline
    Description: "Deploy security baseline to all accounts"
    PermissionModel: SELF_MANAGED
    AdministrationRoleARN: !Sub 'arn:aws:iam::${AWS::AccountId}:role/AWSCloudFormationStackSetAdministrationRole'
    ExecutionRoleName: AWSCloudFormationStackSetExecutionRole
    TemplateBody: |
      Resources:
        # Security baseline resources
        CloudTrailBucket:
          Type: AWS::S3::Bucket
    Parameters:
      - ParameterKey: Environment
        ParameterValue: production
    Capabilities:
      - CAPABILITY_NAMED_IAM
    Tags:
      - Key: ManagedBy
        Value: StackSet
    StackInstancesGroup:
      - DeploymentTargets:
          Accounts:
            - '111111111111'
            - '222222222222'
          OrganizationalUnitIds:
            - ou-xxxx-yyyyyyy
        Regions:
          - us-east-1
          - eu-west-1
    OperationPreferences:
      RegionConcurrencyType: PARALLEL
      FailureToleranceCount: 1
      MaxConcurrentCount: 5
```

#### Operation Preferences

```yaml
OperationPreferences:
  RegionConcurrencyType: PARALLEL  # or SEQUENTIAL
  FailureToleranceCount: 1         # How many accounts can fail before the operation stops
  # OR
  FailureTolerancePercentage: 10   # Percentage of accounts that can fail
  MaxConcurrentCount: 5            # How many accounts to deploy to simultaneously
  # OR
  MaxConcurrentPercentage: 20      # % of accounts to deploy to simultaneously
```

**RegionConcurrencyType:**
- `SEQUENTIAL` — Deploy to each region one at a time (safer)
- `PARALLEL` — Deploy to all regions simultaneously (faster)

> **Exam trap:** `FailureToleranceCount: 0` means the operation stops immediately if ONE account fails. `MaxConcurrentCount: 1` means accounts are deployed one at a time.

#### StackSet with AWS Organizations

```yaml
# Service-managed StackSet (Organizations)
MyOrgStackSet:
  Type: AWS::CloudFormation::StackSet
  Properties:
    StackSetName: OrgSecurityBaseline
    PermissionModel: SERVICE_MANAGED
    AutoDeployment:
      Enabled: true          # Auto-deploy to new accounts that join the OU
      RetainStacksOnAccountRemoval: false  # Delete stacks from removed accounts
    TemplateURL: https://s3.amazonaws.com/templates/security-baseline.yaml
    StackInstancesGroup:
      - DeploymentTargets:
          OrganizationalUnitIds:
            - ou-xxxx-yyyyyyy  # Target entire OU
        Regions:
          - us-east-1
          - us-west-2
```

**AutoDeployment** = When enabled, stacks are automatically deployed to new accounts joining the OU, and removed from accounts leaving the OU.

#### StackSet Stack Instances

- Each deployed stack in a target account/region = a **stack instance**
- Stack instances can be in different states: CURRENT, OUTDATED, INOPERABLE
- OUTDATED = the account's stack differs from the StackSet template
- Update a StackSet → creates new operation to update all instances

#### Drift Detection for StackSets

```bash
# Detect drift across all stack instances in a StackSet
aws cloudformation detect-stack-set-drift \
  --stack-set-name SecurityBaseline \
  --operation-preferences MaxConcurrentCount=5
```

---

### Part 3: CloudFormation Registry and Modules

#### CloudFormation Registry

Allows publishing and using:
- **Private resource types** — custom resources available only in your account/org
- **Public resource types** — third-party resources from AWS Marketplace
- **Private modules** — reusable template fragments

#### Modules

A CloudFormation module is a template fragment that can be reused across stacks:
```yaml
# Using a module in a template
Resources:
  MyS3Bucket:
    Type: MyCompany::S3::EncryptedBucket::MODULE
    Properties:
      BucketName: my-bucket
      KMSKeyArn: !GetAtt EncryptionKey.Arn
```

Modules define opinionated resource configurations that standardize across teams.

---

## 3. Configuration & Code Examples

### Nested Stack Pattern: Reusable VPC Module

```yaml
# vpc.yaml (child template, stored in S3)
AWSTemplateFormatVersion: '2010-09-09'
Parameters:
  VpcCidr:
    Type: String
  Environment:
    Type: String

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      Tags:
        - Key: Name
          Value: !Sub '${Environment}-vpc'

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !Select [0, !Cidr [!Ref VpcCidr, 4, 8]]
      AvailabilityZone: !Select [0, !GetAZs '']

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !Select [1, !Cidr [!Ref VpcCidr, 4, 8]]
      AvailabilityZone: !Select [1, !GetAZs '']

Outputs:
  VpcId:
    Value: !Ref VPC
    Export:
      Name: !Sub '${AWS::StackName}-VpcId'
  PublicSubnets:
    Value: !Join [',', [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub '${AWS::StackName}-PublicSubnets'
```

### StackSet for Organization-Wide CloudTrail

```yaml
# Template to deploy CloudTrail in every account
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CloudTrailBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      BucketName: !Sub 'cloudtrail-${AWS::AccountId}-${AWS::Region}'
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256

  CloudTrailBucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref CloudTrailBucket
      PolicyDocument:
        Statement:
          - Sid: AWSCloudTrailAclCheck
            Effect: Allow
            Principal:
              Service: cloudtrail.amazonaws.com
            Action: s3:GetBucketAcl
            Resource: !GetAtt CloudTrailBucket.Arn
          - Sid: AWSCloudTrailWrite
            Effect: Allow
            Principal:
              Service: cloudtrail.amazonaws.com
            Action: s3:PutObject
            Resource: !Sub '${CloudTrailBucket.Arn}/AWSLogs/${AWS::AccountId}/*'
            Condition:
              StringEquals:
                s3:x-amz-acl: bucket-owner-full-control

  OrgCloudTrail:
    Type: AWS::CloudTrail::Trail
    DependsOn: CloudTrailBucketPolicy
    Properties:
      TrailName: org-baseline-trail
      S3BucketName: !Ref CloudTrailBucket
      IsLogging: true
      IsMultiRegionTrail: true
      EnableLogFileValidation: true
      IncludeGlobalServiceEvents: true
```

---

## 4. DevOps Use Cases

### Use Case 1: Organizational Security Baseline
```
AWS Organizations OU: All-Accounts
  StackSet: SecurityBaseline
    ↓ Auto-deployed to all accounts (including new ones)
    Creates:
      - CloudTrail (multi-region logging)
      - AWS Config (all regions)
      - GuardDuty (enabled in all regions)
      - SecurityHub (enabled)
      - Required IAM roles
```

### Use Case 2: Reusable Infrastructure Modules
```
Platform Team creates:
  - vpc.yaml (standardized VPC with 2 AZs, NAT gateways)
  - rds.yaml (RDS with encryption, backup, Multi-AZ)
  - ecs-cluster.yaml (ECS with Fargate, auto-scaling)
  
Application Teams use nested stacks:
  master.yaml uses vpc.yaml, rds.yaml, ecs-cluster.yaml
  All teams get consistent, platform-approved infrastructure
```

### Use Case 3: Phased Multi-Region Rollout
```
StackSet deployment with sequential regions:
  - Operation: Deploy v2 of security policy
  - First: us-east-1 (low traffic, canary)
  - If no failures after 30 min: us-west-2, eu-west-1
  - Finally: all remaining regions
  - FailureToleranceCount: 0 (stop on any failure)
```

---

## 5. Integration Points

| Feature | Integration |
|---------|-------------|
| **Nested Stacks** | S3 (template storage), CodePipeline (`cfn package`) |
| **StackSets** | AWS Organizations (OU targeting, AutoDeployment) |
| **StackSets** | IAM (AdminRole + ExecutionRole) |
| **StackSets** | EventBridge (stack set operation events) |
| **StackSets** | Service Catalog (standardized stacks per OU) |
| **Registry** | Lambda (backing resource type handlers) |

---

## 6. Exam Traps & Tips

### Trap 1: Nested Stack Updates
- Changing a nested stack's `TemplateURL` causes CloudFormation to update the child stack
- If nested stack is in a different region than parent → not directly possible; use cross-account pattern

### Trap 2: StackSet Self-Managed vs. Service-Managed
- **Self-Managed:** Manual IAM role setup, works outside Organizations, target specific accounts
- **Service-Managed:** Requires Organizations, auto IAM setup, target OUs, supports AutoDeployment
- Key difference: AutoDeployment (auto-deploy to new accounts) = **Service-Managed only**

### Trap 3: StackSet Concurrent Deployment
- `MaxConcurrentCount: 1` = Deploy to accounts one at a time (slow but safe)
- `MaxConcurrentPercentage: 100` = Deploy to all accounts simultaneously
- `FailureToleranceCount: 0` = Stop immediately on first failure
- These control rollout speed and blast radius

### Trap 4: Stack Instance vs. StackSet
- StackSet = the definition/template
- Stack Instance = the actual deployed stack in a specific account/region
- Updating a StackSet doesn't automatically update instances in some configurations

### Trap 5: Nested Stack Package Command
- Local file references (`TemplateFile: ./nested/vpc.yaml`) must be packaged before deployment
- `aws cloudformation package` uploads and replaces local paths with S3 URLs
- Without packaging, `TemplateURL` must already be an S3 URL

### Tip: CAPABILITY_AUTO_EXPAND
- When deploying templates that use macros or transforms (including nested stacks), you must pass `CAPABILITY_AUTO_EXPAND`
- `CAPABILITY_IAM` — allows CloudFormation to create IAM resources
- `CAPABILITY_NAMED_IAM` — allows CloudFormation to create named IAM resources
- `CAPABILITY_AUTO_EXPAND` — required for templates using transforms/macros

---

## 7. Practice Questions

**Q1.** A DevOps team wants to deploy the same CloudFormation template to all 50 AWS accounts in their organization (in 3 regions each) while ensuring that new accounts joining the organization automatically get the template deployed. Which CloudFormation feature should they use?

A) Nested stacks with cross-account deployments  
B) CloudFormation StackSets with service-managed permissions and AutoDeployment enabled  
C) CloudFormation StackSets with self-managed permissions  
D) AWS Service Catalog with a portfolio deployed to the organization

**Answer: B**  
*Explanation:* Service-managed StackSets integrate with AWS Organizations and support `AutoDeployment: true`, which automatically deploys to new accounts joining targeted OUs. Self-managed permissions (C) don't support AutoDeployment. Nested stacks (A) don't support multi-account deployments.

---

**Q2.** A company has a 1,200-line CloudFormation template that is hitting the 500-resource limit. The team wants to break it into modules. Which approach should they use?

A) Create separate CloudFormation stacks for each module and use cross-stack references  
B) Use AWS CloudFormation nested stacks (AWS::CloudFormation::Stack resources in a parent template)  
C) Split the template and deploy each part separately with no connections  
D) Use CloudFormation macros to dynamically generate the template

**Answer: B**  
*Explanation:* Nested stacks allow a parent stack to reference child stacks as resources. Each child stack manages a subset of resources (VPC, database, application, etc.). The parent can pass parameters to children and reference child outputs. This keeps each template under the 500-resource limit while maintaining the logical structure as a single managed deployment.

---

**Q3.** A StackSet deployment operation to 20 accounts sets `FailureToleranceCount: 2` and `MaxConcurrentCount: 5`. The deployment fails in 3 accounts. What happens?

A) The operation continues deploying to remaining accounts  
B) The operation stops immediately after the 3rd failure exceeds the tolerance of 2  
C) The operation retries the 3 failed accounts before stopping  
D) CloudFormation notifies the admin but continues the operation

**Answer: B**  
*Explanation:* `FailureToleranceCount: 2` means the operation can tolerate up to 2 failures before stopping. When the 3rd failure occurs, the total exceeds the tolerance count, and the operation stops. Accounts that haven't been deployed to yet will not receive the stack. CloudFormation does not automatically retry failed instances.

---

**Q4.** A parent CloudFormation stack references a child stack output using `!GetAtt ChildStack.Outputs.VpcId`. The child stack is updated to rename the output from `VpcId` to `VPCIdentifier`. What happens when the parent stack is next updated?

A) CloudFormation automatically updates the reference to use the new output name  
B) The parent stack update fails because the output `VpcId` no longer exists in the child stack  
C) The parent stack uses a cached version of the old output value  
D) CloudFormation creates a new output alias mapping

**Answer: B**  
*Explanation:* When a nested stack's output is renamed, parent stacks that reference the old output name will fail during their next update (or during the child stack update itself if the parent is also being updated). Output names in nested stacks are part of the API contract between parent and child. Renaming requires updating both the child template and all parent references simultaneously.

---

**Q5.** An organization wants to deploy a VPC template to 3 regions simultaneously (not sequentially) across 10 accounts. Which OperationPreferences configuration achieves this?

A) `RegionConcurrencyType: SEQUENTIAL, MaxConcurrentCount: 3`  
B) `RegionConcurrencyType: PARALLEL, MaxConcurrentCount: 10`  
C) `RegionConcurrencyType: PARALLEL, MaxConcurrentPercentage: 100`  
D) `RegionConcurrencyType: SEQUENTIAL, FailureToleranceCount: 3`

**Answer: B or C**  
*Explanation:* `RegionConcurrencyType: PARALLEL` deploys to all regions simultaneously. `MaxConcurrentCount: 10` means deploy to all 10 accounts at once. `MaxConcurrentPercentage: 100` achieves the same. Option C is also correct. B is more explicit about the intent. The key is `PARALLEL` region concurrency.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts

**Nested Stacks:**
- Access child outputs: `!GetAtt ChildStackLogicalID.Outputs.OutputKey`
- Templates must be in S3 (use `cfn package` for local file paths)
- `CAPABILITY_AUTO_EXPAND` required for transforms/macros
- Parent stack controls child stack lifecycle

**StackSets:**
- **Self-Managed:** Manual IAM roles, works outside Organizations
- **Service-Managed:** Uses Organizations, AutoDeployment, targets OUs
- `AutoDeployment: true` = new accounts get stack automatically
- `FailureToleranceCount` controls when the operation stops
- `MaxConcurrentCount` controls deployment parallelism
- `PARALLEL` region concurrency = all regions at once

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Large template → 500 resource limit | Use nested stacks |
| Reusable infrastructure modules | Nested stacks stored in S3 |
| Deploy to all org accounts + auto new accounts | StackSet, service-managed, AutoDeployment: true |
| Deploy to specific accounts (no org) | StackSet, self-managed permissions |
| Deploy all regions simultaneously | StackSet, RegionConcurrencyType: PARALLEL |
| Safe sequential regional rollout | StackSet, RegionConcurrencyType: SEQUENTIAL |
| Reference child stack output in parent | `!GetAtt ChildStack.Outputs.OutputKey` |
