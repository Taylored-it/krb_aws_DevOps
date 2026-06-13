# 10 - CloudFormation Fundamentals

## 1. Overview

AWS CloudFormation is the native **Infrastructure as Code (IaC) service** for AWS. It lets you define and provision AWS resources using JSON or YAML templates, enabling repeatable, automated, and version-controlled infrastructure management.

**Where it fits:**
```
[CloudFormation Template (YAML/JSON)]
        |
        v
[CloudFormation Service]
        |
        +--→ Creates/Updates/Deletes AWS Resources
        +--→ Tracks state in Stack
        +--→ Handles dependencies automatically
        +--→ Rollback on failure
```

**Key exam facts:**
- Declarative: describe WHAT you want, not HOW to create it
- CloudFormation determines the creation order (dependency resolution)
- Manages resources as a unit (stack)
- Free to use (pay only for resources created)
- Supports drift detection, change sets, stack policies

---

## 2. Deep Dive

### Template Structure

```yaml
AWSTemplateFormatVersion: '2010-09-09'  # Always this value if used

Description: >
  My application stack description.
  Multi-line descriptions supported.

Metadata:
  # Arbitrary key-value data for template metadata
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: "Network Configuration"
        Parameters:
          - VpcCidr
          - SubnetCidr
    ParameterLabels:
      VpcCidr:
        default: "VPC CIDR Block"

Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod
    Description: Deployment environment

  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t3.small
      - t3.medium
    ConstraintDescription: Must be a valid T3 instance type

  DBPassword:
    Type: String
    NoEcho: true  # Hides value in console and API responses
    MinLength: 8
    MaxLength: 41
    AllowedPattern: '[a-zA-Z0-9]*'
    Description: Database password

  KeyPairName:
    Type: AWS::EC2::KeyPair::KeyName  # SSM-backed parameter type

Mappings:
  RegionToAMI:
    us-east-1:
      AMI: ami-0c02fb55956c7d316
    us-west-2:
      AMI: ami-0892d3c7ee96c0bf7
    eu-west-1:
      AMI: ami-0d71ea30463e0ff49
  
  EnvironmentConfig:
    dev:
      InstanceType: t3.micro
      MinSize: 1
      MaxSize: 2
    prod:
      InstanceType: t3.large
      MinSize: 3
      MaxSize: 10

Conditions:
  IsProd: !Equals [!Ref Environment, prod]
  IsNotProd: !Not [!Condition IsProd]
  CreateProdResources: !And
    - !Condition IsProd
    - !Equals [!Ref AWS::Region, us-east-1]

Resources:
  # Required section — at least one resource must be defined
  
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: !Sub '${AWS::StackName}-vpc'
        - Key: Environment
          Value: !Ref Environment

  MyEC2Instance:
    Type: AWS::EC2::Instance
    DependsOn: MyVPC  # Explicit dependency (usually not needed if using Ref/GetAtt)
    Condition: IsNotProd  # Only create if NOT prod
    Properties:
      ImageId: !FindInMap [RegionToAMI, !Ref AWS::Region, AMI]
      InstanceType: !FindInMap [EnvironmentConfig, !Ref Environment, InstanceType]
      KeyName: !Ref KeyPairName
      Tags:
        - Key: Name
          Value: !Sub '${AWS::StackName}-instance'
    CreationPolicy:
      ResourceSignal:
        Count: 1
        Timeout: PT15M  # Wait up to 15 minutes for cfn-signal
    UpdatePolicy:
      AutoScalingRollingUpdate:
        MinInstancesInService: 1

  # Conditional resource — only created in prod
  MyProdS3Bucket:
    Type: AWS::S3::Bucket
    Condition: IsProd
    DeletionPolicy: Retain  # Keep bucket even if stack is deleted
    UpdateReplacePolicy: Retain  # Keep old bucket when replaced
    Properties:
      BucketName: !Sub '${AWS::StackName}-prod-data'
      VersioningConfiguration:
        Status: Enabled

Outputs:
  VpcId:
    Description: VPC ID
    Value: !Ref MyVPC
    Export:
      Name: !Sub '${AWS::StackName}-VpcId'  # Cross-stack reference
  
  InstanceId:
    Description: EC2 Instance ID
    Value: !Ref MyEC2Instance
    Condition: IsNotProd  # Conditional output
```

### Intrinsic Functions (Essential Knowledge)

| Function | Shorthand | Description |
|----------|-----------|-------------|
| `Ref` | `!Ref` | Returns resource ID or parameter value |
| `Fn::GetAtt` | `!GetAtt` | Returns attribute of resource |
| `Fn::Sub` | `!Sub` | String substitution |
| `Fn::Join` | `!Join` | Join strings with delimiter |
| `Fn::Select` | `!Select` | Select item from list by index |
| `Fn::Split` | `!Split` | Split string into list |
| `Fn::FindInMap` | `!FindInMap` | Look up value in Mappings |
| `Fn::If` | `!If` | Conditional value based on condition |
| `Fn::Equals` | `!Equals` | Compare two values |
| `Fn::Not` | `!Not` | Negate a condition |
| `Fn::And` | `!And` | Logical AND of conditions |
| `Fn::Or` | `!Or` | Logical OR of conditions |
| `Fn::Base64` | `!Base64` | Encode string to Base64 |
| `Fn::Cidr` | `!Cidr` | Generate CIDR blocks |
| `Fn::ImportValue` | `!ImportValue` | Import cross-stack output |
| `Fn::Transform` | - | Apply macro or transform |
| `Fn::Length` | `!Length` | Get list length |
| `Fn::ToJsonString` | - | Convert to JSON string |

### Resource Attributes

```yaml
MyResource:
  Type: AWS::SomeService::Resource
  
  # Explicit dependency (use when Ref/GetAtt doesn't capture dependency)
  DependsOn: AnotherResource
  
  # What happens when stack is deleted
  DeletionPolicy: Delete       # Delete the resource (default)
  DeletionPolicy: Retain       # Keep the resource after stack deletion
  DeletionPolicy: Snapshot     # Take snapshot before deleting (RDS, EBS)
  
  # What happens when resource needs replacement
  UpdateReplacePolicy: Delete  # Delete old resource (default)
  UpdateReplacePolicy: Retain  # Keep old resource (orphaned)
  UpdateReplacePolicy: Snapshot # Snapshot before replacing
  
  # Metadata for CloudFormation-specific behavior
  Metadata:
    AWS::CloudFormation::Init:
      config:
        packages:
          yum:
            httpd: []
        files:
          /etc/httpd/conf.d/myapp.conf:
            content: "..."
        services:
          sysvinit:
            httpd:
              enabled: true
              ensureRunning: true
  
  Properties:
    # Resource-specific properties
```

### Pseudo-Parameters

Built-in parameters always available:

| Pseudo-Parameter | Value |
|-----------------|-------|
| `AWS::AccountId` | AWS account ID (e.g., 123456789012) |
| `AWS::Region` | Current region (e.g., us-east-1) |
| `AWS::StackId` | Full stack ARN |
| `AWS::StackName` | Stack name |
| `AWS::NoValue` | Remove a property |
| `AWS::Partition` | `aws`, `aws-cn`, or `aws-us-gov` |
| `AWS::URLSuffix` | `amazonaws.com` or `.cn` |

### Change Sets

Before applying a stack update, create a change set to preview changes:

```bash
# Create change set
aws cloudformation create-change-set \
  --stack-name MyStack \
  --change-set-name MyChangeSet \
  --template-body file://template.yaml \
  --parameters ParameterKey=Environment,ParameterValue=prod

# View change set
aws cloudformation describe-change-set \
  --stack-name MyStack \
  --change-set-name MyChangeSet

# Execute change set
aws cloudformation execute-change-set \
  --stack-name MyStack \
  --change-set-name MyChangeSet
```

**Change types:**
- `Add` — New resource being created
- `Modify` — Resource being updated
- `Remove` — Resource being deleted

**Replacement policy in change set:**
- `True` — Resource WILL be replaced (deleted + recreated) → **potentially destructive**
- `False` — Resource will be modified in-place
- `Conditional` — Replacement depends on specific property values

> **Exam trap:** A change to a resource property that requires replacement (like changing EC2 instance type from a non-resizable type, or changing a DynamoDB table name) will show `Replacement: True` in the change set. This deletes and recreates the resource — data loss risk!

### Stack Policies

Protect stack resources from unintended updates:

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "Update:*",
      "Principal": "*",
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": "Update:Replace",
      "Principal": "*",
      "Resource": "LogicalResourceId/ProductionDatabase"
    }
  ]
}
```

- Stack policy prevents updates to specific resources
- Once set, can only be changed via API/CLI (not console)
- Temporary override: `--stack-policy-during-update-body` to allow update once

### Drift Detection

Detects when actual resource configuration differs from CloudFormation template:

```bash
# Start drift detection
aws cloudformation detect-stack-drift --stack-name MyStack

# Get drift status
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id <id>

# Get drifted resources
aws cloudformation describe-stack-resource-drifts \
  --stack-name MyStack \
  --stack-resource-drift-status-filters MODIFIED DELETED
```

**Drift status per resource:**
- `IN_SYNC` — Matches template
- `MODIFIED` — Config differs from template
- `DELETED` — Resource no longer exists but still in stack
- `NOT_CHECKED` — Resource type doesn't support drift detection

> **Important:** Drift detection is a READ operation — it does not remediate drift. To remediate, you must reconcile the changes (import the resource into CloudFormation, or update the template).

### CloudFormation Helper Scripts (cfn-hup, cfn-init, cfn-signal)

For EC2 instances bootstrapped via CloudFormation:

**cfn-init:** Reads `AWS::CloudFormation::Init` metadata and applies configuration
```bash
/opt/aws/bin/cfn-init -v \
  --stack MyStack \
  --resource MyEC2Instance \
  --region us-east-1
```

**cfn-signal:** Signals CloudFormation that the resource is ready (for CreationPolicy)
```bash
/opt/aws/bin/cfn-signal -e $? \
  --stack MyStack \
  --resource MyEC2Instance \
  --region us-east-1
```

**cfn-hup:** Daemon that listens for CloudFormation metadata changes and re-runs cfn-init
```
# /etc/cfn/cfn-hup.conf
[main]
stack=MyStack
region=us-east-1
interval=5  # Check every 5 minutes
```

### Stack Creation Policies

```yaml
Resources:
  MyASG:
    Type: AWS::AutoScaling::AutoScalingGroup
    CreationPolicy:
      AutoScalingCreationPolicy:
        MinSuccessfulInstancesPercent: 100
      ResourceSignal:
        Count: 3     # Wait for 3 signals
        Timeout: PT15M
    Properties:
      # ...
```

---

## 3. Configuration & Code Examples

### Complete VPC with Subnets

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Parameters:
  Environment:
    Type: String

Mappings:
  EnvCIDRs:
    dev:
      VPC: 10.0.0.0/16
      PublicSubnet1: 10.0.1.0/24
      PrivateSubnet1: 10.0.10.0/24
    prod:
      VPC: 10.1.0.0/16
      PublicSubnet1: 10.1.1.0/24
      PrivateSubnet1: 10.1.10.0/24

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !FindInMap [EnvCIDRs, !Ref Environment, VPC]

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !FindInMap [EnvCIDRs, !Ref Environment, PublicSubnet1]
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  PrivateSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !FindInMap [EnvCIDRs, !Ref Environment, PrivateSubnet1]
      AvailabilityZone: !Select [0, !GetAZs '']

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  VPCGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

Outputs:
  VPCId:
    Value: !Ref VPC
    Export:
      Name: !Sub '${AWS::StackName}-VPC'
  PublicSubnetId:
    Value: !Ref PublicSubnet
    Export:
      Name: !Sub '${AWS::StackName}-PublicSubnet'
```

---

## 4. DevOps Use Cases

### Use Case 1: Environment Provisioning
```
New environment needed:
  1. Parameters: Environment=staging
  2. CloudFormation creates: VPC, Subnets, RDS, ECS, ALB
  3. All resources tagged with environment name
  4. Outputs exported for use by application stacks
  5. New environment ready in ~15 minutes
```

### Use Case 2: Safe Production Updates with Change Sets
```
Before updating production:
  1. Create change set on prod stack
  2. Review changes: Add/Modify/Remove
  3. Check for Replacement: True (data loss risk!)
  4. If safe: execute change set
  5. If risky: modify template, re-create change set
```

### Use Case 3: Compliance via Stack Policies
```
Protect production database:
  - Stack policy denies Update:Replace on MyRDSInstance
  - No one can accidentally delete/replace the database via CloudFormation
  - Must explicitly override with --stack-policy-during-update-body for planned changes
```

---

## 5. Integration Points

| Service | CloudFormation Integration |
|---------|--------------------------|
| **CodePipeline** | Deploy stage: CREATE_UPDATE, CREATE_REPLACE_ON_FAILURE |
| **Systems Manager** | Parameter Store values as CloudFormation parameters |
| **Secrets Manager** | Dynamic references `{{resolve:secretsmanager:secret-arn}}` |
| **Service Catalog** | Products backed by CloudFormation templates |
| **Config** | Detect stack drift; remediate with CloudFormation |
| **Lambda** | Custom Resources for unsupported resource types |
| **SNS** | Stack notifications on events |
| **CloudTrail** | Audit all CloudFormation API calls |

### Dynamic References in CloudFormation

```yaml
# SSM Parameter Store reference
DBPassword:
  Type: AWS::RDS::DBInstance
  Properties:
    MasterUserPassword: '{{resolve:ssm-secure:/myapp/db-password:1}}'

# Secrets Manager reference
MySecret:
  Type: AWS::RDS::DBInstance
  Properties:
    MasterUserPassword: '{{resolve:secretsmanager:my-secret:SecretString:password}}'
```

---

## 6. Exam Traps & Tips

### Trap 1: DeletionPolicy vs. UpdateReplacePolicy
- `DeletionPolicy: Retain` = Keep resource when STACK IS DELETED
- `UpdateReplacePolicy: Retain` = Keep OLD resource when it's REPLACED during update
- These are independent settings! You often want both.

### Trap 2: Fn::Sub vs Fn::Join
- `!Sub` is cleaner for string interpolation: `!Sub '${AWS::StackName}-bucket'`
- `!Join` for explicit delimiter joining: `!Join ['-', [!Ref AWS::StackName, 'bucket']]`
- Use `!Sub` by preference — more readable

### Trap 3: Circular Dependencies
- `DependsOn` should only be used when there's no `Ref`/`GetAtt` relationship
- If you `Ref` a resource, CloudFormation automatically creates the dependency
- Adding `DependsOn` pointing to a resource that also depends on you = circular dependency

### Trap 4: cfn-signal and WaitCondition
- Without cfn-signal, CloudFormation considers EC2 "CREATE_COMPLETE" when the API call succeeds (instance launching), NOT when the application is ready
- Use `CreationPolicy` + cfn-signal to wait for application readiness
- Timeout must be in ISO 8601 duration format: `PT15M` (15 minutes)

### Trap 5: Stack Output Cross-Stack References
- `Fn::ImportValue` imports outputs from another stack
- The exporting stack CANNOT be deleted if another stack is importing its values
- To delete, first remove the import, then delete the exporting stack

### Trap 6: CloudFormation Doesn't Rollback on All Failures
- By default, stack creation rollback if any resource fails
- Stack update can be configured with: `--on-failure ROLLBACK|DO_NOTHING|DELETE`
- Successful stack updates don't rollback just because a deployment after it fails

### Tip: Template Limits
- Max template size: 51,200 bytes (direct upload) or 460,800 bytes (via S3)
- Max resources per stack: 500
- Max stacks per account per region: 2,000
- For large templates, use nested stacks or S3-based templates

---

## 7. Practice Questions

**Q1.** A DevOps engineer wants to update a CloudFormation stack in production that includes a DynamoDB table. Before executing the update, they want to preview all the changes and ensure no resources will be deleted. Which feature should they use?

A) Stack drift detection  
B) CloudFormation change sets  
C) CloudFormation stack policies  
D) AWS Config CloudFormation rules

**Answer: B**  
*Explanation:* Change sets preview all changes (Add/Modify/Remove) before execution. They show whether any resources will be replaced (`Replacement: True`), which could mean data loss. The engineer can review the change set, check for `Remove` or `Replacement: True` actions, and decide whether to proceed or modify the template.

---

**Q2.** A CloudFormation stack includes an RDS database with `DeletionPolicy: Delete`. A new team member deletes the stack to clean up a staging environment, accidentally deleting the production database. How should this be prevented?

A) Set `DeletionPolicy: Retain` on the RDS resource  
B) Create a stack policy denying the Update:Delete action on the RDS resource  
C) Enable stack termination protection on the stack  
D) Both A and C

**Answer: D**  
*Explanation:* Multiple layers of protection: (A) `DeletionPolicy: Retain` keeps the RDS instance even if someone deletes the stack; (C) Stack termination protection prevents the stack itself from being deleted via console/CLI (must be explicitly disabled). Together these provide defense in depth.

---

**Q3.** An EC2 instance is bootstrapped using `cfn-init`. The instance starts successfully but the application isn't configured correctly. CloudFormation marks the stack as CREATE_COMPLETE without waiting for the application to be ready. What is the solution?

A) Add a `WaitCondition` resource to the template  
B) Add a `CreationPolicy` with `ResourceSignal` to the EC2 resource, and call `cfn-signal` at the end of the init script  
C) Increase the stack creation timeout  
D) Use an AWS Lambda custom resource to verify the application health

**Answer: B**  
*Explanation:* `CreationPolicy` with `ResourceSignal` tells CloudFormation to wait for a signal from the instance (via `cfn-signal`) before marking the resource as complete. The init script ends with `cfn-signal -e $?` which sends a success/failure signal. If cfn-signal returns failure, CloudFormation rolls back the stack.

---

**Q4.** A CloudFormation stack output exports a VPC ID. Another stack imports this value using `Fn::ImportValue`. The team wants to delete the exporting stack. What happens?

A) The exporting stack is deleted; the importing stack continues using the cached VPC ID  
B) Both stacks are deleted in order  
C) CloudFormation prevents deletion of the exporting stack as long as another stack imports its output  
D) The import is automatically updated to use the next available stack output

**Answer: C**  
*Explanation:* CloudFormation enforces export/import relationships. If a stack exports a value and another stack imports it, you cannot delete the exporting stack. You must first update or delete the importing stack to remove the import reference before deleting the exporting stack.

---

**Q5.** A CloudFormation template uses the following: `!Sub 'arn:${AWS::Partition}:s3:::${BucketName}'`. If deployed in the AWS GovCloud US region, what does `${AWS::Partition}` resolve to?

A) `aws`  
B) `aws-cn`  
C) `aws-us-gov`  
D) `govcloud`

**Answer: C**  
*Explanation:* `AWS::Partition` resolves to `aws` in standard regions, `aws-cn` in China regions, and `aws-us-gov` in GovCloud regions. Using `${AWS::Partition}` instead of hardcoding `aws` makes templates portable across all partitions.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Template sections: AWSTemplateFormatVersion, Description, Metadata, Parameters, Mappings, Conditions, Resources (required), Outputs
- `DeletionPolicy: Retain` = keep resource on stack deletion
- `UpdateReplacePolicy: Retain` = keep old resource on stack update replacement
- Change sets preview changes before execution; check for `Replacement: True`
- Stack policies protect resources from CloudFormation updates
- `cfn-signal` + `CreationPolicy` = wait for app readiness on EC2
- Cross-stack: `Export` in one stack → `!ImportValue` in another; can't delete exporting stack while imported
- Max template size: 51,200 bytes direct, 460,800 bytes via S3
- `AWS::Partition` = `aws` | `aws-cn` | `aws-us-gov`

### Key Intrinsic Functions

```yaml
!Ref Resource        → Resource logical ID or parameter value
!GetAtt Resource.Att → Attribute of resource
!Sub '${Var}'        → String substitution
!FindInMap [Map,K1,K2] → Lookup in Mappings
!If [Cond, Val1, Val2] → Conditional value
!ImportValue 'Name'  → Import cross-stack output
!Select [0, !GetAZs ''] → Get first AZ in current region
```

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Preview changes before production update | Create and review change set |
| Protect against accidental resource deletion | DeletionPolicy: Retain + Stack termination protection |
| Wait for EC2 app readiness | CreationPolicy + cfn-signal |
| Share resources between stacks | Outputs with Export + Fn::ImportValue |
| Environment-specific config | Parameters + Conditions + Mappings |
| Reference SSM/Secrets in template | Dynamic references `{{resolve:ssm:...}}` |
