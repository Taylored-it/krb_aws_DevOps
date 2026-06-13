# 41 - Amazon Detective

## 1. Overview

Amazon Detective automatically collects log data from AWS services and uses machine learning and graph analysis to help security teams investigate and understand the root cause of security incidents. For DOP-C02, Detective is the investigation tool that works alongside GuardDuty, Security Hub, and CloudTrail.

**Detective's role in the security stack:**
```
GuardDuty → DETECTS threats (what happened)
Inspector → FINDS vulnerabilities (what could happen)
Macie    → DISCOVERS sensitive data exposure
Detective → INVESTIGATES root cause (why/how/scope)
```

---

## 2. Deep Dive

### What Detective Analyzes

```
Data sources Detective automatically ingests:
  - CloudTrail management events
  - VPC Flow Logs
  - EKS Audit Logs
  - GuardDuty findings
  - Security Hub findings

Correlation engine:
  - Builds a behavior graph over time (90-day rolling baseline)
  - Correlates events across sources using:
    - IAM entities (users, roles, instances)
    - IP addresses
    - AWS resources
    - Time-based patterns

Result: Relationship graph showing WHAT connected to WHAT and WHEN
```

### Investigation Workflow

```
Scenario: GuardDuty finding: UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration

Detective investigation:
  1. Click "Investigate in Detective" from GuardDuty finding
  2. Entity profile: IAM role i-1234567890abcdef0/my-instance-role
     - What APIs did this entity call?
     - From which IP addresses?
     - At what times?
     - Is this behavior normal vs. baseline?
  3. IP geography: Which geographic location was the source IP?
     - Is this IP in known malicious range?
     - First time seen? Or recurring?
  4. Timeline: 
     - When did abnormal activity start?
     - What was the sequence of events?
  5. Related entities:
     - Which other resources did the compromised role access?
     - Were any new IAM users/roles created?
     - What data was accessed?
```

### Entity Profiles

Detective builds profiles for:
```
IAM users:
  - API calls made over time
  - Failed API calls (AccessDenied pattern)
  - Geographic login locations
  - Normal vs. anomalous behavior score

EC2 instances:
  - VPC flow logs (which IPs communicated)
  - Which IAM role it used
  - What APIs were called via instance profile

IP addresses:
  - Which entities used this IP?
  - Is it an AWS IP range or external?
  - Known threat intel association

Finding groups:
  - Related findings that share entities or timing
  - Helps identify coordinated attacks
```

---

## 3. Configuration & Code Examples

### Enable Detective for Organization

```python
import boto3

detective = boto3.client('detective')

# Enable Detective (creates behavior graph)
graph = detective.create_graph(
    Tags={'Purpose': 'SecurityInvestigation'}
)
graph_arn = graph['Graph']['Arn']

# Invite member accounts
detective.create_members(
    GraphArn=graph_arn,
    Message='Please accept the invitation to join Detective',
    Members=[
        {'AccountId': '111111111111', 'EmailAddress': 'admin@account1.com'},
        {'AccountId': '222222222222', 'EmailAddress': 'admin@account2.com'}
    ]
)
```

### Investigate GuardDuty Finding via API

```python
import boto3

detective = boto3.client('detective')
guardduty = boto3.client('guardduty')

def investigate_finding(detector_id, finding_id):
    """Get Detective investigation details for a GuardDuty finding."""
    
    # Get the finding details
    finding_response = guardduty.get_findings(
        DetectorId=detector_id,
        FindingIds=[finding_id]
    )
    finding = finding_response['Findings'][0]
    
    # Get associated entities in Detective
    # Detective ARN format for GuardDuty finding
    finding_arn = finding['Arn']
    
    # Search Detective behavior graph for this entity
    resource = finding['Resource']
    
    if 'InstanceDetails' in resource:
        instance_id = resource['InstanceDetails']['InstanceId']
        # Query Detective for this instance's activity
        response = detective.list_investigations(
            GraphArn='arn:aws:detective:us-east-1:123456789012:graph:GRAPH_ID',
        )
        
    return response
```

---

## 4. DevOps Use Cases

### Use Case: Post-Incident Root Cause Analysis

```
Incident: Production database was dropped at 2:00 AM

Step 1: Security Hub shows critical finding
Step 2: Open Detective investigation
Step 3: Entity profile for IAM user "ci-pipeline-role"
  - Activity at 2:00 AM: unusual (typically only runs 9-5)
  - Called: DropDatabase, DescribeDBInstances
  - Source IP: 203.0.113.1 (not CI/CD server range)
Step 4: IP investigation
  - First time this IP appeared
  - Not in trusted ranges
Step 5: Conclusion: CI/CD credentials were compromised
  - Credentials used from external IP during off-hours
  - Root cause: CI/CD env variable with long-lived access key

Action:
  - Rotate credentials
  - Switch to IRSA/IAM roles for CI/CD
  - Add conditional MFA for sensitive operations
```

---

## 5. Integration Points

| Service | Detective Integration |
|---------|---------------------|
| **GuardDuty** | "Investigate in Detective" button; findings enriched |
| **Security Hub** | Direct pivot from Security Hub findings |
| **CloudTrail** | Auto-ingested for API call analysis |
| **VPC Flow Logs** | Auto-ingested for network analysis |
| **Organizations** | Multi-account behavior graph |
| **EKS** | EKS Audit Logs for container investigation |

---

## 6. Exam Traps & Tips

### Trap 1: Detective = Investigation, Not Detection
- Detective does NOT detect threats (GuardDuty does)
- Detective helps INVESTIGATE existing findings/incidents
- "How did this happen?" → Detective
- "Something bad is happening" → GuardDuty

### Trap 2: 90-Day Behavior Baseline
- Detective builds behavior profiles over time
- First 2 weeks: establishing baseline
- Meaningful anomaly detection after ~2 weeks of data

### Trap 3: Detective Cost Model
- Charged per GB of log data ingested
- Primarily used by security teams for investigation, not always-on automation
- Typically used to investigate HIGH/CRITICAL GuardDuty findings

---

## 7. Practice Questions

**Q1.** After GuardDuty detects suspicious IAM activity, a security analyst needs to understand: which resources were accessed using the compromised credentials, from which IP addresses, and at what times. Which service provides this investigation capability?

A) CloudTrail Lake with SQL queries  
B) Amazon Detective with entity profiles and behavior graph analysis  
C) VPC Flow Logs analyzed with Athena  
D) CloudWatch Logs Insights with correlation queries

**Answer: B**  
*Explanation:* Amazon Detective automatically ingests CloudTrail, VPC Flow Logs, and GuardDuty findings into a behavior graph. Entity profiles show all activity associated with an IAM entity including which resources were accessed, from which IPs, and time patterns. The "Investigate in Detective" button from GuardDuty provides direct pivot to the relevant entity profile. While CloudTrail Lake (A) can answer these questions via SQL, Detective provides pre-built visualizations and correlations.

---

**Q2.** What is the primary difference between GuardDuty and Amazon Detective?

A) GuardDuty analyzes past events; Detective detects current threats  
B) GuardDuty detects threats in real-time; Detective investigates the scope, timeline, and root cause of detected threats  
C) GuardDuty is for EC2; Detective is for IAM  
D) They are the same service with different UIs

**Answer: B**  
*Explanation:* GuardDuty continuously monitors and generates alerts when it detects threats (real-time detection). Amazon Detective helps security analysts investigate those findings by providing relationship graphs, entity profiles, and behavioral analysis to answer "what happened, when, who, and what was the impact?" They are complementary services used in sequence: detect (GuardDuty) then investigate (Detective).

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Detective = **investigation tool** (not detection)
- Automatically ingests: CloudTrail, VPC Flow Logs, GuardDuty findings
- 90-day rolling behavior graph for baseline analysis
- Access via "Investigate in Detective" from GuardDuty or Security Hub
- Multi-account: behavior graph spans all member accounts
- Use Detective for: incident scope analysis, root cause determination, blast radius assessment

### Security Investigation Flow

```
Detection: GuardDuty finding
    ↓
Triage: Security Hub severity + enrichment
    ↓
Investigation: Detective
  - Who did it (entity profile)
  - What they accessed (resource relationships)
  - When it started (timeline)
  - How they got in (entry point analysis)
    ↓
Remediation: Lambda automation / manual response
```
