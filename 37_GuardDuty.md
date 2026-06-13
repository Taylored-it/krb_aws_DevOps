# 37 - Amazon GuardDuty

## 1. Overview

Amazon GuardDuty is a threat detection service that continuously monitors AWS accounts and workloads for malicious activity. For DOP-C02, GuardDuty is tested as the primary threat detection layer that feeds automated incident response pipelines.

**What GuardDuty monitors (data sources):**
- CloudTrail Management Events — Suspicious API calls
- CloudTrail S3 Data Events — Anomalous S3 access patterns
- VPC Flow Logs — Network traffic anomalies
- DNS Logs — Domain lookups to known malicious domains
- EKS Audit Logs — Kubernetes API server activity
- EBS Malware Scan — Malware in EC2/EBS
- Lambda Network Activity — Suspicious Lambda network calls
- RDS Login Activity — Anomalous database login patterns

---

## 2. Deep Dive

### Finding Types and Severity

**Finding categories:**
```
Backdoor:       Established backdoor access (C2 communication)
Behavior:       Unusual API call patterns
CryptoCurrency: Mining activity
Discovery:      Reconnaissance (port scanning, bucket enumeration)
Exfiltration:   Data leaving your environment
Impact:         Active resource modification (DDoS, instance compromise)
InitialAccess:  Unauthorized access attempts
Pentest:        Pen testing tools detected
Persistence:    Creating persistence mechanisms (new IAM user, new backdoor)
PrivilegeEscalation: Attempting to gain elevated permissions
Recon:          Scanning for vulnerabilities
Stealth:        Evading detection (disabling CloudTrail, VPC Flow Logs)
Trojan:         Malware-like behavior
UnauthorizedAccess: Access from unexpected locations/IPs
```

**Severity levels:**
```
7.0 - 8.9 HIGH:  Immediate action required
4.0 - 6.9 MEDIUM: Investigate promptly  
1.0 - 3.9 LOW:   Investigate when convenient
0.1 - 0.9 INFORMATIONAL: No action required
```

**Example finding names:**
```
UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
  → EC2 instance credentials used from outside AWS (potential compromise)

CryptoCurrency:EC2/BitcoinTool.B!DNS
  → EC2 instance communicating with Bitcoin mining domain

Exfiltration:S3/AnomalousBehavior
  → S3 object downloads significantly above baseline

Backdoor:EC2/C&CActivity.B!DNS
  → EC2 instance contacting known C2 domain

PrivilegeEscalation:IAMUser/AnomalousBehavior
  → IAM policy changes suggesting privilege escalation
```

### Finding Lifecycle

```
GuardDuty detects anomaly
  → Creates finding (or updates existing finding)
  → Finding sent to EventBridge (within ~5 minutes)
  → Finding retained in GuardDuty for 90 days
  → Can export to S3 (via Kinesis Firehose) for longer retention

Finding status: ACTIVE → manually set to ARCHIVED when resolved
Finding aggregation: Same finding type repeating = updates count, doesn't create new finding
```

### GuardDuty with EventBridge for Automation

```
GuardDuty Finding → EventBridge
  → Rule: severity >= 7 → SSM Automation: isolate instance
  → Rule: S3 Exfiltration → Lambda: block bucket, notify team
  → Rule: IAM PrivEsc → Lambda: revoke credentials, alert CISO
  → Rule: Any finding → SNS: security team notification
```

**EventBridge pattern for GuardDuty:**
```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [{"numeric": [">=", 7.0]}],
    "type": [{"prefix": "UnauthorizedAccess"}]
  }
}
```

### Multi-Account GuardDuty

```
GuardDuty Administrator Account (management or delegated):
  ├── Member Account A (app)
  ├── Member Account B (data)
  └── Member Account C (security tools)

Findings from all member accounts appear in administrator account
Administrator can:
  - Enable/disable GuardDuty in member accounts
  - View all findings centrally
  - Create suppression rules across accounts
  - Export all findings to central S3

Setup:
  1. Designate administrator account via AWS Organizations
  2. Member accounts invited (auto-accepted via Organizations)
  3. Central finding aggregation enabled
```

### Trusted IP Lists and Threat Intel Feeds

```yaml
# Custom threat intelligence list (IP addresses to monitor)
ThreatIntelList:
  Type: AWS::GuardDuty::ThreatIntelSet
  Properties:
    DetectorId: !Ref GuardDutyDetector
    Name: custom-malicious-ips
    Format: TXT              # TXT, STIX, OTX_CSV, ALIEN_VAULT, PROOF_POINT, FIRE_EYE
    Location: s3://security-feeds/malicious-ips.txt
    Activate: true

# Trusted IP list (suppress findings for these IPs)
TrustedIPList:
  Type: AWS::GuardDuty::IPSet
  Properties:
    DetectorId: !Ref GuardDutyDetector
    Name: pen-tester-ips
    Format: TXT
    Location: s3://security-feeds/trusted-ips.txt
    Activate: true
```

---

## 3. Configuration & Code Examples

### CloudFormation: GuardDuty Setup

```yaml
GuardDutyDetector:
  Type: AWS::GuardDuty::Detector
  Properties:
    Enable: true
    FindingPublishingFrequency: FIFTEEN_MINUTES  # FIFTEEN_MINUTES, ONE_HOUR, SIX_HOURS
    DataSources:
      S3Logs:
        Enable: true         # Monitor S3 data events
      Kubernetes:
        AuditLogs:
          Enable: true       # Monitor EKS audit logs
      MalwareProtection:
        ScanEc2InstanceWithFindings:
          EbsVolumes:
            Enable: true     # Enable EBS malware scanning
```

### EventBridge + Lambda: Automated Incident Response

```python
import boto3
import json

ec2 = boto3.client('ec2')
iam = boto3.client('iam')
sns = boto3.client('sns')

def handler(event, context):
    """Automated GuardDuty finding response."""
    finding = event['detail']
    severity = finding['severity']
    finding_type = finding['type']
    finding_id = finding['id']
    
    print(f"GuardDuty finding: {finding_type} (severity: {severity})")
    
    if finding_type.startswith('UnauthorizedAccess:EC2'):
        handle_ec2_compromise(finding)
    elif finding_type.startswith('PrivilegeEscalation:IAMUser'):
        handle_iam_privesc(finding)
    elif finding_type.startswith('Exfiltration:S3'):
        handle_s3_exfiltration(finding)
    
    # Always create notification
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:security-alerts',
        Subject=f'GuardDuty Finding: {finding_type} (Severity {severity})',
        Message=json.dumps({
            'findingId': finding_id,
            'findingType': finding_type,
            'severity': severity,
            'description': finding['description'],
            'region': finding['region'],
            'accountId': finding['accountId']
        }, indent=2)
    )

def handle_ec2_compromise(finding):
    """Isolate potentially compromised EC2 instance."""
    resource = finding.get('resource', {})
    instance_details = resource.get('instanceDetails', {})
    instance_id = instance_details.get('instanceId')
    
    if not instance_id:
        print("No instance ID in finding")
        return
    
    # Remove from all security groups, add to isolation SG
    ec2.modify_instance_attribute(
        InstanceId=instance_id,
        Groups=['sg-0123456789abcdef0']  # Quarantine SG: no inbound/outbound
    )
    
    # Snapshot for forensics
    response = ec2.describe_instances(InstanceIds=[instance_id])
    instance = response['Reservations'][0]['Instances'][0]
    
    for block_device in instance.get('BlockDeviceMappings', []):
        volume_id = block_device['Ebs']['VolumeId']
        ec2.create_snapshot(
            VolumeId=volume_id,
            Description=f'Forensic snapshot: GuardDuty finding {finding["id"]}',
            TagSpecifications=[{
                'ResourceType': 'snapshot',
                'Tags': [{'Key': 'ForensicCapture', 'Value': 'true'}]
            }]
        )
    
    print(f"Instance {instance_id} quarantined and forensic snapshots created")

def handle_iam_privesc(finding):
    """Respond to IAM privilege escalation attempt."""
    resource = finding.get('resource', {})
    access_key = resource.get('accessKeyDetails', {})
    user_name = access_key.get('userName', '')
    
    if user_name and user_name != 'Root':
        # Deactivate access keys
        keys = iam.list_access_keys(UserName=user_name)['AccessKeyMetadata']
        for key in keys:
            iam.update_access_key(
                UserName=user_name,
                AccessKeyId=key['AccessKeyId'],
                Status='Inactive'
            )
        print(f"Deactivated {len(keys)} access keys for user {user_name}")

def handle_s3_exfiltration(finding):
    """Block S3 bucket after exfiltration detection."""
    resource = finding.get('resource', {})
    s3_details = resource.get('s3BucketDetails', [{}])[0]
    bucket_name = s3_details.get('name')
    
    if bucket_name:
        s3 = boto3.client('s3')
        # Block public access
        s3.put_public_access_block(
            Bucket=bucket_name,
            PublicAccessBlockConfiguration={
                'BlockPublicAcls': True,
                'IgnorePublicAcls': True,
                'BlockPublicPolicy': True,
                'RestrictPublicBuckets': True
            }
        )
        print(f"Blocked public access on bucket: {bucket_name}")
```

### Suppression Rules

```yaml
# Suppress findings that are expected/known-good activity
SuppressionRule:
  Type: AWS::GuardDuty::Filter
  Properties:
    DetectorId: !Ref GuardDutyDetector
    Name: suppress-ci-scanner
    Action: ARCHIVE        # Auto-archive matching findings
    Rank: 1
    FindingCriteria:
      Criterion:
        type:
          Equals:
            - Recon:EC2/PortProbeUnprotectedPort
        resource.instanceDetails.tags.key:
          Equals:
            - Name
        resource.instanceDetails.tags.value:
          Equals:
            - ci-security-scanner
```

---

## 4. DevOps Use Cases

### Use Case 1: Zero-Touch Incident Response

```
Compromised instance detected by GuardDuty:
  Finding: UnauthorizedAccess:EC2/SSHBruteForce
  
  Automated response chain:
  1. EventBridge → Lambda (response handler)
  2. Quarantine: Remove instance from production SG
  3. Forensics: Snapshot EBS volumes
  4. Notification: PagerDuty + Slack + email
  5. SSM Automation: Capture memory (if tools installed)
  6. Step Functions: Run full incident playbook
  7. Create Jira ticket with all evidence attached

Time to quarantine: < 2 minutes after detection
Without automation: 15-30 minutes of manual response
```

### Use Case 2: Credential Compromise Detection

```
GuardDuty finding: 
  InstanceCredentialExfiltration.OutsideAWS
  → EC2 instance credentials used from 203.0.113.1 (not AWS IP)

Response pipeline:
  1. Lambda: Identify which instance issued the credentials
  2. Check CloudTrail: what actions were taken with the credentials
  3. Revoke session via IAM: deny all actions from this session
     aws sts revoke-credentials (via policy condition on token issue time)
  4. EC2: Terminate/snapshot the source instance
  5. Notify security team with full timeline
```

---

## 5. Integration Points

| Service | GuardDuty Integration |
|---------|----------------------|
| **EventBridge** | Findings automatically published as events |
| **Security Hub** | Findings aggregated in Security Hub |
| **Detective** | Investigate GuardDuty findings with relationship graphs |
| **Organizations** | Delegated admin for multi-account management |
| **SNS** | Notifications for findings |
| **Lambda** | Automated remediation response |
| **SSM** | Automation documents for instance isolation |
| **S3** | Export findings for long-term retention |
| **Macie** | Macie identifies sensitive data; GuardDuty detects anomalous access |
| **Inspector** | Inspector finds vulnerabilities; GuardDuty detects active exploitation |

---

## 6. Exam Traps & Tips

### Trap 1: GuardDuty Doesn't Use Your CloudTrail/VPC Flow Logs
- GuardDuty has its own access to raw AWS service data
- It does NOT read from your CloudTrail S3 bucket or CloudWatch Logs
- You don't need to enable VPC Flow Logs for GuardDuty to work
- GuardDuty can detect threats even if you haven't enabled these services elsewhere

### Trap 2: Suppression Rules vs. Trusted IP Lists
- **Suppression rules** = auto-archive findings based on criteria (resource type, finding type, tags)
- **Trusted IP lists** = suppress findings caused by traffic FROM specific IPs
- Both reduce noise; use the right one for each scenario

### Trap 3: Finding Aggregation (Not Duplication)
- GuardDuty updates an existing finding (count++) when the same activity is detected again
- Does NOT create a new finding each time
- Fresh new finding = new type of threat or 90-day expiry reset

### Trap 4: Multi-Account = Administrator Account Pattern
- All findings flow to the GuardDuty administrator account
- Member accounts CANNOT see other members' findings
- Disable GuardDuty in member account requires administrator permission

### Trap 5: GuardDuty Severity ≥ 7 = High
- Questions often ask "what finding triggers automated response?"
- HIGH = 7.0-8.9 → immediate automated response
- Configure EventBridge rule with `numeric: [">=", 7.0]`

---

## 7. Practice Questions

**Q1.** GuardDuty generates a finding `UnauthorizedAccess:EC2/InstanceCredentialExfiltration.OutsideAWS`. What does this finding indicate and what is the appropriate first response?

A) A user is accessing EC2 from an unknown country; block their IP in Security Groups  
B) EC2 instance credentials (from instance metadata) were used from an external IP address outside AWS, suggesting the credentials may be compromised; quarantine the instance and revoke the credentials  
C) An EC2 instance is running unauthorized software; terminate the instance immediately  
D) An IAM user logged in from an unexpected location; disable the IAM user

**Answer: B**  
*Explanation:* `InstanceCredentialExfiltration.OutsideAWS` means credentials obtained from the EC2 instance metadata service (IMDS) are being used from IP addresses that are not AWS-owned. This strongly indicates the credentials were stolen and are being used by an external attacker. Immediate response: quarantine the instance (change security group), revoke the temporary credentials (add an explicit deny IAM policy with `aws:TokenIssueTime`), and snapshot for forensics.

---

**Q2.** A security team wants GuardDuty to automatically isolate EC2 instances when a HIGH severity finding (severity ≥ 7) is detected. They have a Lambda function that changes the instance's security group to a quarantine group. How should they wire this automation?

A) Configure GuardDuty to call the Lambda function directly  
B) Create an EventBridge rule with source `aws.guardduty`, detail-type `GuardDuty Finding`, filter `severity >= 7`, target the Lambda function  
C) Create a CloudWatch Alarm on GuardDuty metrics that triggers Lambda  
D) Use CloudTrail to monitor GuardDuty API calls and trigger Lambda

**Answer: B**  
*Explanation:* GuardDuty publishes all findings to Amazon EventBridge as events. An EventBridge rule with a numeric filter on the severity field (`{"numeric": [">=", 7.0]}`) matches HIGH severity findings. The rule invokes the Lambda function which performs the quarantine operation. GuardDuty cannot call Lambda directly — EventBridge is the integration point.

---

**Q3.** GuardDuty is enabled across 20 accounts in an AWS Organization. The security team in the central account wants to manage all findings from a single console. What configuration enables this?

A) Create separate GuardDuty dashboards in each member account  
B) Enable GuardDuty organizational view by designating a GuardDuty administrator account (management or delegated admin); member accounts are automatically enrolled  
C) Create cross-account IAM roles for the security team to access each account's GuardDuty  
D) Export all findings to a central S3 bucket and use Athena to query them

**Answer: B**  
*Explanation:* GuardDuty supports a multi-account management model via AWS Organizations. By designating an administrator account (the management account or a delegated admin), all member accounts' findings flow to the administrator account. The administrator can view, manage, and set suppression rules across all accounts from a single console. New accounts joining the organization can be auto-enrolled.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- GuardDuty is **agentless** — no software to install; works on all accounts automatically
- Data sources: CloudTrail, VPC Flow Logs, DNS logs (independent of your own configuration)
- Severity: **HIGH ≥ 7.0** → automated response; MEDIUM 4-6.9 → investigate
- Findings exported to EventBridge → automation pipeline
- Multi-account: designate administrator account via Organizations
- GuardDuty does NOT read from your existing CloudTrail S3 bucket
- Findings retained for 90 days; export to S3 for longer retention

### Response Automation Cheat Sheet

| Finding Type | First Automated Response |
|-------------|--------------------------|
| EC2 compromise | Quarantine SG, snapshot EBS |
| IAM credential compromise | Deactivate access keys, revoke sessions |
| S3 exfiltration | Block public access, restrict bucket policy |
| CryptoCurrency mining | Terminate instance |
| Privilege escalation | Lock user, alert CISO |
