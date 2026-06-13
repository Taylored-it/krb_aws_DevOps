# 50 - AWS Organizations for DevOps

## 1. Overview

AWS Organizations enables central management of multiple AWS accounts. For DOP-C02, Organizations is the infrastructure backbone for multi-account DevOps architectures — enabling centralized CI/CD pipelines, security controls, billing, and service enablement across accounts.

**Key Organizations capabilities for DevOps:**
- Account vending and management
- Service Control Policies (SCPs) for guardrails
- Delegated administrator for security services
- AWS Control Tower for landing zone automation
- CloudFormation StackSets for multi-account deployments
- Centralized logging and security aggregation

---

## 2. Deep Dive

### Organization Structure

```
Management Account (root)
├── Security OU
│   ├── Security-Tooling Account (GuardDuty, Security Hub, Config Aggregator)
│   ├── Log-Archive Account (centralized logs, CloudTrail)
│   └── Audit Account (read-only access for compliance team)
├── Infrastructure OU
│   ├── Shared-Services Account (Transit Gateway, DNS, AD)
│   ├── Network Account (VPCs, Direct Connect)
│   └── DevOps Account (CodePipeline, CodeArtifact, ECR)
├── Workloads OU
│   ├── Production OU
│   │   ├── Prod-App1 Account
│   │   └── Prod-App2 Account
│   ├── Staging OU
│   │   ├── Staging-App1 Account
│   │   └── Staging-App2 Account
│   └── Development OU
│       └── Dev accounts (per team or per developer)
└── Sandbox OU
    └── Experimental accounts (auto-delete after 30 days)
```

### Account Vending with AWS Service Catalog / Control Tower

```
Account Factory (Control Tower):
  ↓
Developer requests new account via Service Catalog
  ↓
Control Tower:
  1. Creates new AWS account
  2. Moves to correct OU
  3. Applies SCPs from OU
  4. Deploys baseline controls (CloudTrail, Config, GuardDuty)
  5. Creates SSO access for appropriate teams
  6. Sets up VPC from standard template
  ↓
New account ready in ~15-20 minutes
All guardrails automatically applied
```

### Delegated Administrator

```
Instead of management account managing everything:

Security account → delegated admin for:
  - GuardDuty (see all findings)
  - Security Hub (aggregate all findings)
  - AWS Config (aggregate compliance)
  - Inspector (see all findings)
  - Macie (manage for org)
  - IAM Access Analyzer (org-wide analysis)
  
DevOps account → delegated admin for:
  - CloudFormation StackSets (deploy to all accounts)
  - CodeArtifact (central artifact repository)
  
Benefits:
  - Management account not directly used for operations
  - Separation of duties
  - Security team has visibility without account-level access
```

### CloudFormation StackSets for Multi-Account Deployment

```
Use cases:
  1. Security baseline: deploy Config rules, CloudTrail, GuardDuty to all accounts
  2. Networking: VPC endpoints, security groups
  3. Monitoring: CloudWatch Log Groups, alarms
  4. Compliance: IAM password policy, root MFA check

Permission models:
  Self-managed: manually create AWSCloudFormationStackSetAdministrationRole
                and AWSCloudFormationStackSetExecutionRole in each account
  
  Service-managed: Organizations handles permissions automatically
                   AutoDeployment: auto-deploy to new accounts when they join OU
```

**Service-managed StackSet:**
```yaml
SecurityBaselineStackSet:
  Type: AWS::CloudFormation::StackSet
  Properties:
    StackSetName: security-baseline
    PermissionModel: SERVICE_MANAGED
    AutoDeployment:
      Enabled: true
      RetainStacksOnAccountRemoval: false  # Clean up if account removed from OU
    OrganizationalUnitIds:
      - !Ref ProductionOU
      - !Ref StagingOU
    OperationPreferences:
      RegionConcurrencyType: PARALLEL
      FailureTolerancePercentage: 20
      MaxConcurrentPercentage: 25
    TemplateBody: |
      Resources:
        GuardDutyDetector:
          Type: AWS::GuardDuty::Detector
          Properties:
            Enable: true
        ConfigRecorder:
          Type: AWS::Config::ConfigurationRecorder
          Properties:
            RoleARN: !Sub 'arn:aws:iam::${AWS::AccountId}:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig'
            RecordingGroup:
              AllSupported: true
```

### Trusted Access for AWS Services

```
Enable trusted access for services to work across accounts:

aws organizations enable-aws-service-access \
  --service-principal guardduty.amazonaws.com

aws organizations enable-aws-service-access \
  --service-principal config.amazonaws.com

aws organizations enable-aws-service-access \
  --service-principal cloudformation.stacksets.amazonaws.com

When enabled: service can create service-linked roles in member accounts
              without manual setup in each account
```

---

## 3. Configuration & Code Examples

### Python: Multi-Account Security Baseline Deployment

```python
import boto3
import json

org = boto3.client('organizations')
cfn = boto3.client('cloudformation')

def get_all_accounts_in_ou(ou_id):
    """Recursively get all accounts in an OU and its children."""
    accounts = []
    
    # Get direct accounts
    paginator = org.get_paginator('list_accounts_for_parent')
    for page in paginator.paginate(ParentId=ou_id):
        accounts.extend(page['Accounts'])
    
    # Get child OUs and recurse
    child_paginator = org.get_paginator('list_children')
    for page in child_paginator.paginate(ParentId=ou_id, ChildType='ORGANIZATIONAL_UNIT'):
        for child_ou in page['Children']:
            accounts.extend(get_all_accounts_in_ou(child_ou['Id']))
    
    return accounts

def deploy_security_baseline_stackset():
    """Deploy security baseline to all workload accounts."""
    
    # Get workload OU IDs
    workload_ou_id = 'ou-xxxx-xxxxxxxx'  # Production OU
    
    # Create or update StackSet
    try:
        cfn.create_stack_set(
            StackSetName='security-baseline',
            Description='Security baseline for all workload accounts',
            PermissionModel='SERVICE_MANAGED',
            AutoDeployment={
                'Enabled': True,
                'RetainStacksOnAccountRemoval': False
            },
            TemplateBody=SECURITY_BASELINE_TEMPLATE,
            Capabilities=['CAPABILITY_IAM']
        )
    except cfn.exceptions.NameAlreadyExistsException:
        cfn.update_stack_set(
            StackSetName='security-baseline',
            TemplateBody=SECURITY_BASELINE_TEMPLATE,
            Capabilities=['CAPABILITY_IAM']
        )
    
    # Deploy to OU
    cfn.create_stack_instances(
        StackSetName='security-baseline',
        DeploymentTargets={
            'OrganizationalUnitIds': [workload_ou_id]
        },
        Regions=['us-east-1', 'eu-west-1'],
        OperationPreferences={
            'RegionConcurrencyType': 'PARALLEL',
            'FailureToleranceCount': 5,
            'MaxConcurrentCount': 10
        }
    )
```

### EventBridge: React to New Account in Organization

```yaml
# Alert when new account is created in organization
NewAccountRule:
  Type: AWS::Events::Rule
  Properties:
    Name: org-new-account-created
    State: ENABLED
    EventPattern:
      source:
        - aws.organizations
      detail-type:
        - AWS API Call via CloudTrail
      detail:
        eventName:
          - CreateAccount
          - InviteAccountToOrganization
    Targets:
      - Id: AccountOnboardingFunction
        Arn: !GetAtt AccountOnboardingFunction.Arn
```

```python
def account_onboarding_handler(event, context):
    """Triggered when new account joins organization."""
    
    detail = event['detail']
    account_id = detail['responseElements']['createAccountStatus']['accountId']
    account_name = detail['requestParameters'].get('accountName', 'Unknown')
    
    # 1. Add to appropriate OU
    org = boto3.client('organizations')
    root_id = org.list_roots()['Roots'][0]['Id']
    dev_ou_id = 'ou-xxxx-xxxxxxxx'  # Development OU
    
    org.move_account(
        AccountId=account_id,
        SourceParentId=root_id,  # New accounts start at root
        DestinationParentId=dev_ou_id
    )
    
    # 2. StackSet will auto-deploy baseline (via AutoDeployment)
    
    # 3. Enable GuardDuty membership
    # (handled by GuardDuty org auto-enrollment)
    
    # 4. Notify platform team
    sns = boto3.client('sns')
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:MGMT_ACCOUNT:platform-notifications',
        Subject=f'New Account Created: {account_name}',
        Message=f'Account {account_id} ({account_name}) created and moved to Development OU. Baseline deployment in progress.'
    )
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Account CI/CD Pipeline

```
DevOps Account:
  CodePipeline with stages:
    Source → Build → [Manual Approval] → Deploy Dev → Deploy Staging → Deploy Prod

Deploy Dev stage:
  Cross-account assume role → Dev Account deploy role

Deploy Staging stage:
  Cross-account assume role → Staging Account deploy role

Deploy Prod stage:
  Manual approval required
  Cross-account assume role → Prod Account deploy role
    → Prod Account deploy role is restrictive: ECS update only

Key: Each environment in its own account → blast radius isolation
     Pipeline in separate DevOps account → pipeline not affected by env issues
```

### Use Case 2: Security Posture Across Organization

```
Security Account as delegated admin:
  - GuardDuty: all member account findings visible
  - Config Aggregator: org-wide compliance view
  - Security Hub: aggregated posture score
  
Security team's workflow:
  - Dashboard: Security Hub score by OU/account
  - Alerts: GuardDuty HIGH findings → auto-response pipeline
  - Compliance: Config findings → StackSets deploy fixes
  - Reporting: Monthly compliance score for each business unit
  
New account joining org:
  - GuardDuty auto-enabled via organization auto-enrollment
  - Config auto-enabled via trusted access
  - Security Hub auto-enabled
  - CloudTrail auto-covered by org trail
```

---

## 5. Integration Points

| Service | Organizations Integration |
|---------|--------------------------|
| **SCPs** | Attached to roots/OUs/accounts for guardrails |
| **CloudFormation StackSets** | Service-managed StackSets use Organizations |
| **GuardDuty** | Admin account for all member findings |
| **Config** | Aggregator collects all accounts' data |
| **Security Hub** | Aggregates findings across org |
| **CloudTrail** | Organization trail covers all accounts |
| **SSO (IAM Identity Center)** | Centralized access management |
| **AWS Control Tower** | Landing zone automation using Organizations |
| **RAM** | Share resources across org accounts |

---

## 6. Exam Traps & Tips

### Trap 1: Management Account Billing
- Even if you use separate workload accounts, charges go to management account
- Use AWS Cost Allocation Tags + Cost Explorer for per-account tracking
- Each account has its own billing isolated in the management account's bill

### Trap 2: StackSet Service-Managed vs. Self-Managed
- **Service-managed**: Organizations handles role creation, auto-deploys to new accounts in OU
- **Self-managed**: You must create roles in each account manually; no auto-deployment
- For most DevOps use cases → service-managed

### Trap 3: Trusted Access Enabling
- Must enable trusted access BEFORE deploying service-managed StackSets
- `cloudformation.stacksets.amazonaws.com` trusted access required
- Also enable for each security service: guardduty, config, securityhub, macie

### Trap 4: SCP Don't Grant Permissions
- Adding SCP is not the same as granting access
- SCPs restrict what IAM can do — they don't add permissions
- Still need IAM policies in each account for actual access

---

## 7. Practice Questions

**Q1.** A company wants to ensure that every new AWS account created in their organization automatically has GuardDuty, Config, and CloudTrail enabled within minutes of creation. What is the most automated approach?

A) Create runbooks for manual account setup  
B) Enable trusted access for each service + designate administrator accounts + enable auto-enrollment for GuardDuty/Security Hub + deploy a service-managed StackSet with Config/CloudTrail to the Workloads OU with AutoDeployment enabled  
C) Create an EventBridge rule that detects new accounts and sends email to the platform team  
D) Use AWS Config to detect new accounts without security controls

**Answer: B**  
*Explanation:* The combination of: (1) GuardDuty organization auto-enrollment (new member accounts automatically have GuardDuty enabled), (2) Config trusted access with auto-enrollment, and (3) Service-managed StackSet with `AutoDeployment.Enabled: true` deploying to the Workloads OU ensures all security services are enabled automatically when new accounts join the target OU.

---

**Q2.** A company wants to deploy a CloudFormation template to all 100 accounts in their organization simultaneously across 3 regions. Which service and configuration achieves this most efficiently?

A) Create IAM roles manually in each account and use self-managed StackSets  
B) Use service-managed StackSets targeting the organization root with `RegionConcurrencyType: PARALLEL` and `MaxConcurrentPercentage: 100`  
C) Create a CodePipeline that deploys to each account sequentially  
D) Use AWS Config remediation to deploy the template

**Answer: B**  
*Explanation:* Service-managed StackSets use Organizations for permissions (no manual role creation). Targeting the organization root covers all accounts. `RegionConcurrencyType: PARALLEL` deploys to all 3 regions simultaneously per account. `MaxConcurrentPercentage: 100` deploys to all accounts at the same time (or use a lower % for controlled rollout). This is the most efficient approach for organization-wide deployments.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- SCPs restrict ALL principals in account (except management account)
- Service-managed StackSets: Organizations handles permissions + AutoDeployment
- GuardDuty/Security Hub/Config: designate administrator account (not management account)
- Trusted access must be enabled before service-managed StackSets work
- New account lands at root; must move to target OU for SCPs to apply
- EventBridge captures organization events (new account, account moved)
- `AutoDeployment: Enabled: true` = new accounts in OU get stack automatically

### Account Hierarchy Reference

```
Management Account → can manage everything but shouldn't host workloads
Security Account → GuardDuty admin, Security Hub admin, Config aggregator
Log Archive Account → centralized CloudTrail, VPC Flow Logs, Config snapshots
DevOps Account → CodePipeline, ECR, CodeArtifact
Workload Accounts → actual applications (per environment, per team)
```
