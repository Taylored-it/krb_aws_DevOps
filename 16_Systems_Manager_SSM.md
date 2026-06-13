# 16 - AWS Systems Manager (SSM)

## 1. Overview

AWS Systems Manager (SSM) is a **comprehensive operational management service** for AWS and hybrid cloud environments. It provides a unified interface for viewing operational data, automating actions, managing configurations, and maintaining compliance across your EC2 instances and on-premises servers.

**SSM is one of the most tested topics on DOP-C02** — know it deeply.

**Core capabilities:**
```
SSM
├── Operations Management
│   ├── Explorer (ops dashboard)
│   ├── OpsCenter (operational issues)
│   └── Incident Manager
├── Application Management
│   ├── Parameter Store (config/secrets)
│   └── AppConfig (feature flags, runtime config)
├── Change Management
│   ├── Change Manager
│   ├── Automation (runbooks)
│   └── Change Calendar
├── Node Management
│   ├── Fleet Manager
│   ├── Session Manager (SSH replacement)
│   ├── Run Command (bulk script execution)
│   ├── State Manager (configuration compliance)
│   ├── Inventory (metadata collection)
│   └── Patch Manager
└── Shared Resources
    ├── Documents (SSM Documents)
    └── Parameter Store
```

---

## 2. Deep Dive

### SSM Agent

The SSM Agent is the **prerequisite** for most SSM features on EC2 and on-premises servers:
- Pre-installed on: Amazon Linux 2/2023, Windows Server 2016+, Amazon ECS optimized AMIs
- For other OS: must be installed manually
- Communicates outbound (HTTPS 443) to SSM endpoints — no inbound ports required
- Requires an IAM instance profile with `AmazonSSMManagedInstanceCore` policy

```
EC2 Instance
  └── SSM Agent
        |
        | HTTPS outbound (no inbound ports needed!)
        v
SSM Endpoints (via VPC Interface Endpoint or internet)
        |
        v
SSM Service
```

> **Exam trap:** SSM Session Manager requires no SSH port (22) open. All communication is outbound HTTPS from the agent. This replaces the need for bastion hosts.

### SSM Managed Instances

For an EC2 instance to be "managed" by SSM:
1. SSM Agent must be running
2. Instance must have IAM instance profile with `AmazonSSMManagedInstanceCore`
3. Instance must reach SSM endpoints (VPC endpoint or internet)
4. Port 443 outbound must be open

**For on-premises servers (hybrid activation):**
```bash
# Create hybrid activation
aws ssm create-activation \
  --iam-role SSMServiceRole \
  --registration-limit 5 \
  --default-instance-name my-server

# Returns ActivationId and ActivationCode
# Install agent on on-prem server, then:
amazon-ssm-agent -register -code "activation-code" -id "activation-id" -region "us-east-1"
```

### Run Command

Execute scripts/commands on one or many managed instances without SSH:

```bash
# Run command on instances with specific tag
aws ssm send-command \
  --document-name "AWS-RunShellScript" \
  --targets '[{"Key":"tag:Environment","Values":["prod"]}]' \
  --parameters '{"commands":["echo hello", "uptime", "df -h"]}' \
  --output-s3-bucket-name my-ssm-output \
  --output-s3-key-prefix run-command-outputs/

# Run PowerShell on Windows
aws ssm send-command \
  --document-name "AWS-RunPowerShellScript" \
  --targets '[{"Key":"InstanceIds","Values":["i-1234567890abcdef0"]}]' \
  --parameters '{"commands":["Get-Service | Where-Object {$_.Status -eq \"Running\"}"]}' 
```

**Run Command in CloudFormation (automation):**
```yaml
RunCommandDocument:
  Type: AWS::SSM::Document
  Properties:
    DocumentType: Command
    Name: InstallApacheHTTPD
    Content:
      schemaVersion: '2.2'
      description: "Install Apache HTTPD"
      parameters:
        Port:
          type: String
          default: '80'
      mainSteps:
        - name: InstallHTTPD
          action: aws:runShellScript
          inputs:
            runCommand:
              - yum install -y httpd
              - sed -i "s/Listen 80/Listen {{Port}}/" /etc/httpd/conf/httpd.conf
              - systemctl start httpd
              - systemctl enable httpd
```

### Session Manager

Secure browser-based and CLI shell access to EC2 instances:

**Benefits over SSH:**
- No need for SSH keys
- No inbound ports (22) required
- No bastion host needed
- Sessions logged to CloudTrail and S3/CloudWatch
- Supports port forwarding

```bash
# Start session (like SSH)
aws ssm start-session --target i-1234567890abcdef0

# Port forwarding (forward remote port to local)
aws ssm start-session \
  --target i-1234567890abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["3306"],"localPortNumber":["13306"]}'

# SSH via Session Manager (use as ProxyCommand in SSH config)
Host i-*
  ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"
```

**IAM policy for Session Manager access:**
```json
{
  "Effect": "Allow",
  "Action": [
    "ssm:StartSession",
    "ssm:TerminateSession",
    "ssm:ResumeSession",
    "ssm:DescribeSessions",
    "ssm:GetConnectionStatus"
  ],
  "Resource": [
    "arn:aws:ec2:us-east-1:123456789012:instance/i-*"
  ],
  "Condition": {
    "StringLike": {
      "ssm:resourceTag/Environment": "dev"
    }
  }
}
```

**Session logging configuration:**
```yaml
# Enable session logging in SSM Session Manager preferences
SessionPreferences:
  S3BucketName: my-session-logs-bucket
  S3EncryptionEnabled: true
  CloudWatchLogGroupName: /ssm/sessions
  CloudWatchEncryptionEnabled: true
```

### State Manager

Ensures instances maintain a desired configuration state (idempotent):

```bash
# Create association (ensures httpd is always running)
aws ssm create-association \
  --name "AWS-RunShellScript" \
  --targets '[{"Key":"tag:Role","Values":["WebServer"]}]' \
  --parameters '{"commands":["systemctl start httpd"]}' \
  --schedule-expression "rate(30 minutes)"
```

**SSM State Manager Association in CloudFormation:**
```yaml
EnsureHTTPDRunning:
  Type: AWS::SSM::Association
  Properties:
    Name: AWS-RunShellScript
    Targets:
      - Key: tag:Role
        Values:
          - WebServer
    Parameters:
      commands:
        - systemctl start httpd
        - systemctl enable httpd
    ScheduleExpression: "rate(30 minutes)"
    ComplianceSeverity: HIGH
    OutputLocation:
      S3Location:
        OutputS3BucketName: !Ref SSMOutputBucket
        OutputS3KeyPrefix: state-manager/
```

### Inventory

Collects metadata from managed instances:
- Installed applications
- Network configuration
- Windows registry (Windows)
- Running services
- AWS components
- Custom inventory (define your own)

```bash
# View inventory data
aws ssm list-inventory-entries \
  --instance-id i-1234567890abcdef0 \
  --type-name "AWS:Application"

# Create custom inventory
cat > /var/lib/amazon/ssm/instance-id/document/orchestration/custom-inventory.json << EOF
{
  "SchemaVersion": "1.0",
  "TypeName": "Custom:Software",
  "Content": {
    "Name": "MyApp",
    "Version": "1.2.3",
    "Environment": "production"
  }
}
EOF
```

### Automation

SSM Automation runs operational runbooks:

**AWS-provided automation documents:**
- `AWS-RestartEC2Instance` — Safe restart with ASG deregistration
- `AWS-StopEC2Instance` — Stop instance
- `AWS-CreateImage` — Create AMI
- `AWS-ConfigureS3BucketVersioning` — Enable S3 versioning
- `AWS-PatchInstanceWithRollback` — Patch with rollback capability
- `AWS-UpdateLinuxAmi` — Update AMI with latest patches

**Custom Automation document:**
```yaml
# SSM Automation Document
description: "Create patched AMI and update Launch Template"
schemaVersion: '0.3'
assumeRole: '{{AutomationAssumeRole}}'
parameters:
  InstanceId:
    type: String
    description: "EC2 instance to create image from"
  AutomationAssumeRole:
    type: String
    description: "IAM role for automation"

mainSteps:
  - name: StopInstance
    action: aws:changeInstanceState
    inputs:
      InstanceIds:
        - '{{InstanceId}}'
      DesiredState: stopped

  - name: CreateImage
    action: aws:createImage
    inputs:
      InstanceId: '{{InstanceId}}'
      ImageName: 'PatchedAMI-{{global:DATE_TIME}}'
      NoReboot: false

  - name: StartInstance
    action: aws:changeInstanceState
    inputs:
      InstanceIds:
        - '{{InstanceId}}'
      DesiredState: running

  - name: UpdateLaunchTemplate
    action: aws:executeScript
    inputs:
      Runtime: python3.8
      Handler: script_handler
      InputPayload:
        AmiId: '{{CreateImage.ImageId}}'
      Script: |
        import boto3
        def script_handler(events, context):
            ec2 = boto3.client('ec2')
            ec2.create_launch_template_version(
                LaunchTemplateId='lt-12345678',
                SourceVersion='$Latest',
                LaunchTemplateData={'ImageId': events['AmiId']}
            )
```

### Change Manager

Structured change approval process:
- Request changes via Change Requests
- Route for approval via Change Templates
- Approvers review and approve/reject
- Automation runs after approval
- Integration with ITSM tools (ServiceNow)

### AppConfig

Feature flags and runtime configuration management:
```
Application
  └── Environment (dev, staging, prod)
        └── Configuration Profile (feature flags, app config)
              └── Deployment Strategy (Linear20PercentEvery1Minute, etc.)
```

```json
// AppConfig configuration (feature flags)
{
  "features": {
    "new-checkout-flow": {
      "enabled": true,
      "percentage": 10
    },
    "dark-mode": {
      "enabled": false
    }
  }
}
```

```python
# Application code retrieving AppConfig
import boto3

appconfig = boto3.client('appconfigdata')

session = appconfig.start_configuration_session(
    ApplicationIdentifier='my-app',
    EnvironmentIdentifier='prod',
    ConfigurationProfileIdentifier='feature-flags',
    RequiredMinimumPollIntervalInSeconds=15
)

response = appconfig.get_latest_configuration(
    ConfigurationToken=session['InitialConfigurationToken']
)
config = json.loads(response['Configuration'].read())
```

---

## 3. Configuration & Code Examples

### VPC Endpoints for SSM (No Internet Required)

For private subnets without internet access:
```yaml
# Required VPC endpoints for SSM
SSMEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssm'
    VpcId: !Ref VPC
    VpcEndpointType: Interface
    SubnetIds: [!Ref PrivateSubnet1]
    SecurityGroupIds: [!Ref EndpointSG]
    PrivateDnsEnabled: true

EC2MessagesEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ec2messages'
    VpcId: !Ref VPC
    VpcEndpointType: Interface
    SubnetIds: [!Ref PrivateSubnet1]
    SecurityGroupIds: [!Ref EndpointSG]
    PrivateDnsEnabled: true

SSMMessagesEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssmmessages'
    VpcId: !Ref VPC
    VpcEndpointType: Interface
    SubnetIds: [!Ref PrivateSubnet1]
    SecurityGroupIds: [!Ref EndpointSG]
    PrivateDnsEnabled: true
```

> **Exam trap:** For SSM to work in private VPCs (no internet), you need THREE VPC endpoints:
> - `ssm` — SSM API calls
> - `ec2messages` — Run Command and Session Manager
> - `ssmmessages` — Session Manager communication

---

## 4. DevOps Use Cases

### Use Case 1: Bastion Host Replacement
```
Before: SSH via bastion host (port 22 open, key management)
After:  Session Manager (no ports, no keys, audited sessions)

Benefits:
- All sessions logged to S3 + CloudWatch Logs
- CloudTrail records who accessed what instance
- MFA can be required for sensitive instances
- Access controlled by IAM policies
```

### Use Case 2: Fleet-Wide Patching
```
1. Patch Manager: Define maintenance window (Sundays 2 AM)
2. Patch baseline: auto-approve security patches after 7 days
3. Patch group: tag instances with PatchGroup=Prod
4. SSM runs patches on all instances in maintenance window
5. Non-compliant instances visible in Patch Manager compliance
6. Custom notification: EventBridge → SNS on patch failures
```

### Use Case 3: Configuration Drift Prevention
```
State Manager association:
  - Checks every 30 minutes: is nginx running?
  - If not: starts nginx, reports non-compliance
  - ComplianceSeverity: MEDIUM
  - Non-compliant instances visible in Explorer dashboard
```

---

## 5. Integration Points

| Service | SSM Integration |
|---------|----------------|
| **EC2** | Managed instances via SSM Agent |
| **CloudWatch** | Logs from Run Command, Session Manager |
| **CloudTrail** | Audit all SSM API calls |
| **EventBridge** | Trigger Automation on events |
| **S3** | Store Run Command output, session logs |
| **IAM** | Instance profiles for agent; user policies for access |
| **KMS** | Encrypt session data, Parameter Store SecureStrings |
| **SNS** | Notify on maintenance window completion, patch failures |
| **VPC Endpoints** | Private SSM access without internet |

---

## 6. Exam Traps & Tips

### Trap 1: Three VPC Endpoints for SSM
- `ssm`, `ec2messages`, `ssmmessages` — ALL three required for private subnet SSM
- Missing any one = Session Manager or Run Command fails
- Also need S3 VPC endpoint if using output buckets (optional but recommended)

### Trap 2: Session Manager vs. SSH
- Session Manager = no port 22, no keys, fully audited
- Session Manager requires: SSM Agent + instance profile + SSM endpoints
- You CAN use SSH through Session Manager (ProxyCommand) — then you need SSH key but still no port 22

### Trap 3: Run Command vs. Automation
- Run Command = execute commands NOW on instances
- Automation = orchestrated runbook with multiple steps, approval workflows, scheduling

### Trap 4: Managed Instances vs. In-Console Registration
- EC2 instances: need SSM Agent + instance profile
- On-premises: need SSM Agent + hybrid activation (managed instance ID starts with `mi-`)
- Both appear in Systems Manager Fleet Manager

### Trap 5: State Manager Compliance
- State Manager associations have compliance reporting
- Non-compliant resources appear in SSM compliance dashboard
- ComplianceSeverity: CRITICAL, HIGH, MEDIUM, LOW, INFORMATIONAL, UNSPECIFIED

### Tip: Instance Profile Minimum Permissions
```
AmazonSSMManagedInstanceCore policy grants:
  - ssm:DescribeAssociation, GetDocument, ListAssociations
  - ssmmessages: (Session Manager)
  - ec2messages: (Run Command)
  - s3:GetObject (public SSM bucket for agent updates)
  - logs:CreateLogGroup, PutLogEvents (CloudWatch Logs)
```

---

## 7. Practice Questions

**Q1.** A security team wants to eliminate all SSH bastion hosts and replace them with a secure, audited alternative for developers to access EC2 instances in private subnets. There must be no inbound firewall rules opened. What is the correct solution?

A) Enable EC2 Instance Connect for browser-based SSH access  
B) Use AWS Systems Manager Session Manager with the SSM Agent and an appropriate instance IAM profile  
C) Set up a VPN connection and allow SSH through the VPN  
D) Use AWS CloudShell connected to the VPC

**Answer: B**  
*Explanation:* SSM Session Manager provides secure shell access without requiring any inbound ports (no port 22). Communication is outbound HTTPS from the SSM Agent to SSM endpoints. Sessions are logged to CloudTrail, S3, and CloudWatch Logs. Access is controlled via IAM policies. This is the AWS-recommended replacement for bastion hosts.

---

**Q2.** EC2 instances in a private subnet without internet access need to be managed by SSM. Which VPC endpoints are required?

A) `ssm` only  
B) `ssm` and `ec2messages`  
C) `ssm`, `ec2messages`, and `ssmmessages`  
D) `ssm`, `ssmmessages`, `ec2messages`, and `s3` (gateway endpoint)

**Answer: C**  
*Explanation:* Three VPC interface endpoints are required: `ssm` (for SSM API calls), `ec2messages` (for Run Command and agent polling), and `ssmmessages` (for Session Manager communication). Adding an S3 gateway endpoint (D) is recommended for Run Command output storage but not required for basic SSM functionality.

---

**Q3.** A team wants to ensure that all EC2 instances tagged `Role=WebServer` always have the nginx service running. If nginx stops, it should be automatically restarted within 10 minutes. Which SSM feature addresses this?

A) SSM Run Command with a scheduled EventBridge rule  
B) SSM State Manager association with a schedule expression  
C) SSM Patch Manager with a maintenance window  
D) SSM Automation document triggered by CloudWatch Alarm

**Answer: B**  
*Explanation:* SSM State Manager associations define desired configuration states and apply them on a schedule. Creating an association that runs `systemctl start nginx` on instances tagged `Role=WebServer` every 10 minutes ensures nginx is always running. If it stopped, the next association run (within 10 minutes) would restart it and report the instance as compliant.

---

**Q4.** A DevOps engineer needs to run a set of shell commands on 200 EC2 instances simultaneously and collect the output from each instance. Which SSM feature is most appropriate?

A) SSM Automation with parallel invocations  
B) SSM Run Command targeting instances by tag  
C) SSM Session Manager with a batch connection script  
D) SSM State Manager with an immediate association run

**Answer: B**  
*Explanation:* SSM Run Command is designed for executing commands on multiple instances simultaneously. Using `--targets` with tag-based selectors, it can run on all 200 instances at once. Output can be directed to an S3 bucket, allowing individual instance results to be collected and reviewed. Run Command provides per-instance output, status, and error information.

---

**Q5.** An application requires feature flags that can be changed at runtime without redeploying the application. Different environments (dev, staging, prod) need different flag values. Which AWS service provides this capability?

A) SSM Parameter Store with environment-specific paths  
B) AWS AppConfig (part of Systems Manager)  
C) AWS Config with custom rules  
D) DynamoDB with environment-specific tables

**Answer: B**  
*Explanation:* AWS AppConfig (part of Systems Manager) is specifically designed for feature flags and runtime application configuration. It supports environments (dev, staging, prod), deployment strategies with validation, and instant rollback. Applications poll AppConfig for configuration changes without requiring redeployment. SSM Parameter Store (A) works but lacks AppConfig's deployment strategies, validation, and rollback features.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- SSM Agent required for EC2/on-premises management
- Session Manager = no SSH port, no keys, full audit trail
- THREE VPC endpoints for private subnet SSM: `ssm`, `ec2messages`, `ssmmessages`
- Run Command = NOW; State Manager = ongoing compliance; Automation = runbooks
- On-premises: requires hybrid activation (managed instance ID = `mi-xxxx`)
- `AmazonSSMManagedInstanceCore` = minimum IAM policy for SSM managed instance
- AppConfig = feature flags + runtime configuration with deployment strategies

### SSM Feature Decision Guide

| Need | SSM Feature |
|------|-------------|
| Execute scripts on instances | Run Command |
| Secure shell access | Session Manager |
| Enforce configuration state | State Manager |
| Operational runbooks | Automation |
| Parameter values / secrets | Parameter Store |
| Runtime config / feature flags | AppConfig |
| Instance metadata collection | Inventory |
| OS patching | Patch Manager |
| Change approval workflow | Change Manager |
| Operational dashboard | Explorer / OpsCenter |
