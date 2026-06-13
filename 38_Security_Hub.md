# 38 - AWS Security Hub

## 1. Overview

AWS Security Hub provides a comprehensive view of security posture across AWS accounts by aggregating findings from multiple security services and running continuous security standard checks. For DOP-C02, Security Hub is the central security aggregation layer that feeds unified dashboards, automated workflows, and compliance reporting.

**What Security Hub does:**
- Aggregates findings from GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, Systems Manager Patch Manager, and third-party tools
- Evaluates resources against security standards (CIS, PCI DSS, NIST, AWS Foundational)
- Provides a normalized finding format (ASFF — AWS Security Finding Format)
- Integrates with EventBridge for automated response workflows

---

## 2. Deep Dive

### Security Hub Architecture

```
Finding Sources:
  GuardDuty findings ──────┐
  Inspector findings ───────┤
  Macie findings ───────────┤
  IAM Access Analyzer ──────┤──→ Security Hub ──→ EventBridge ──→ Automation
  Firewall Manager ─────────┤                  └──→ Custom Actions
  Config Rules ─────────────┤                  └──→ Insights
  SSM Patch Manager ────────┤                  └──→ Console Dashboard
  Third-party tools ────────┘

Standards (Continuous Checks):
  AWS Foundational Security Best Practices (FSBP) ─┐
  CIS AWS Foundations Benchmark ────────────────────┤──→ Controls/Findings
  PCI DSS v3.2.1 ────────────────────────────────────┤
  NIST SP 800-53 ────────────────────────────────────┘
```

### AWS Security Finding Format (ASFF)

All findings normalized to the same format:
```json
{
  "SchemaVersion": "2018-10-08",
  "Id": "arn:aws:securityhub:us-east-1:123456789012:finding/abc123",
  "ProductArn": "arn:aws:securityhub:us-east-1::product/aws/guardduty",
  "GeneratorId": "arn:aws:guardduty:us-east-1:123456789012:detector/...",
  "AwsAccountId": "123456789012",
  "Types": ["TTPs/Initial Access/UnauthorizedAccess"],
  "CreatedAt": "2024-01-15T14:30:00Z",
  "UpdatedAt": "2024-01-15T14:45:00Z",
  "Severity": {
    "Label": "HIGH",
    "Normalized": 70
  },
  "Title": "EC2 instance credentials used from external IP",
  "Description": "EC2 instance credentials were used from an IP address outside AWS.",
  "Resources": [
    {
      "Type": "AwsEc2Instance",
      "Id": "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0"
    }
  ],
  "Compliance": {
    "Status": "FAILED"
  },
  "WorkflowState": "NEW",
  "RecordState": "ACTIVE"
}
```

### Security Standards and Controls

**How standards work:**
```
Enable standard → Security Hub runs automated checks
  Every 12 hours (or on resource change): evaluate control
  Control result: PASSED | FAILED | NOT_AVAILABLE | ERROR

Control failure = Security Hub finding created
  → Aggregated in findings view
  → EventBridge event on compliance status change

Security score = % of controls PASSED / (PASSED + FAILED)
```

**AWS Foundational Security Best Practices (FSBP):**
```
Key controls:
  [IAM.1]  IAM root credentials should not be used
  [IAM.4]  IAM root access key should not exist
  [S3.1]   S3 buckets should prohibit public read access
  [EC2.2]  VPC default security group should not allow traffic
  [CW.1]   CloudTrail should be enabled and configured
  [RDS.3]  RDS instances should have encryption at rest
  [Lambda.1] Lambda should prohibit public access
  
Each control maps to a Config managed rule
```

### Multi-Account Security Hub

```
Organization Setup:
  Management Account → delegates Security Hub admin to Security Account

Security Account (Hub Admin):
  ├── Views all member accounts' findings
  ├── Enables standards on member accounts
  ├── Creates cross-account Insights
  └── Sets up cross-account automation

Member Accounts:
  - Security Hub auto-enabled (via Organizations)
  - Cannot disable without admin permission
  - Findings flow to security account automatically
```

### Custom Actions for Manual Response Workflows

```
Security analyst sees finding in Security Hub console
  ↓
Selects finding → "Actions" → "Assign to Jira"
  ↓
Custom Action triggers EventBridge event
  ↓
Lambda: creates Jira ticket with finding details
  ↓
Jira ticket linked back to finding ID
```

```yaml
# CloudFormation: Security Hub Custom Action
JiraCustomAction:
  Type: AWS::SecurityHub::AutomationRule
  # OR use custom actions:

JiraAction:
  Type: Custom::SecurityHubCustomAction
  # Note: Custom Actions created via API, not CloudFormation directly
```

---

## 3. Configuration & Code Examples

### Enable Security Hub with Standards

```python
import boto3

sh = boto3.client('securityhub')

# Enable Security Hub
sh.enable_security_hub(
    EnableDefaultStandards=False    # Don't auto-enable standards
)

# Enable specific standards
standards = sh.describe_standards()
for standard in standards['Standards']:
    if standard['Name'] in [
        'AWS Foundational Security Best Practices v1.0.0',
        'CIS AWS Foundations Benchmark v1.2.0'
    ]:
        sh.batch_enable_standards(
            StandardsSubscriptionRequests=[
                {'StandardsArn': standard['StandardsArn']}
            ]
        )
```

### CloudFormation: Security Hub EventBridge Integration

```yaml
# Alert on HIGH/CRITICAL Security Hub findings
SecurityHubHighFindingRule:
  Type: AWS::Events::Rule
  Properties:
    Name: securityhub-high-severity
    State: ENABLED
    EventPattern:
      source:
        - aws.securityhub
      detail-type:
        - Security Hub Findings - Imported
      detail:
        findings:
          Severity:
            Label:
              - HIGH
              - CRITICAL
          RecordState:
            - ACTIVE
          WorkflowState:
            - NEW
    Targets:
      - Id: SecurityAlert
        Arn: !Ref SecurityAlertTopic
        InputTransformer:
          InputPathsMap:
            findingTitle: "$.detail.findings[0].Title"
            severity: "$.detail.findings[0].Severity.Label"
            resourceId: "$.detail.findings[0].Resources[0].Id"
            accountId: "$.detail.findings[0].AwsAccountId"
          InputTemplate: |
            "<severity>: <findingTitle> - Resource: <resourceId> in Account: <accountId>"

# Auto-remediate specific findings
AutoRemediateRule:
  Type: AWS::Events::Rule
  Properties:
    Name: securityhub-auto-remediate-s3-public
    State: ENABLED
    EventPattern:
      source:
        - aws.securityhub
      detail-type:
        - Security Hub Findings - Imported
      detail:
        findings:
          Title:
            - prefix: "S3.2"   # Matches S3 public read control
          Compliance:
            Status:
              - FAILED
          RecordState:
            - ACTIVE
    Targets:
      - Id: RemediationFunction
        Arn: !GetAtt S3RemediationFunction.Arn
```

### Security Hub Insights

```python
import boto3

sh = boto3.client('securityhub')

# Create insight: HIGH findings by account
sh.create_insight(
    Name='High Severity Findings by Account',
    Filters={
        'SeverityLabel': [{'Value': 'HIGH', 'Comparison': 'EQUALS'},
                          {'Value': 'CRITICAL', 'Comparison': 'EQUALS'}],
        'RecordState': [{'Value': 'ACTIVE', 'Comparison': 'EQUALS'}],
        'WorkflowStatus': [{'Value': 'NEW', 'Comparison': 'EQUALS'}]
    },
    GroupByAttribute='AwsAccountId'
)

# Get insight results
insights = sh.get_insights()
for insight in insights['Insights']:
    results = sh.get_insight_results(InsightArn=insight['InsightArn'])
    for result in results['InsightResults']['ResultItems']:
        print(f"Account {result['GroupByAttributeValue']}: {result['Count']} findings")
```

### Automating Finding Suppression

```python
import boto3

sh = boto3.client('securityhub')

def suppress_finding(finding_id, product_arn, note="Expected behavior - suppressed"):
    """Suppress a Security Hub finding by archiving it."""
    sh.batch_update_findings(
        FindingIdentifiers=[{
            'Id': finding_id,
            'ProductArn': product_arn
        }],
        Workflow={'Status': 'SUPPRESSED'},
        Note={
            'Text': note,
            'UpdatedBy': 'automation'
        }
    )

# Automation rule for bulk suppression (Security Hub native feature)
sh.create_automation_rule(
    RuleName='suppress-dev-findings',
    RuleOrder=10,
    IsTerminal=False,
    Description='Suppress LOW/INFORMATIONAL findings in dev accounts',
    Criteria={
        'SeverityLabel': [
            {'Value': 'LOW', 'Comparison': 'EQUALS'},
            {'Value': 'INFORMATIONAL', 'Comparison': 'EQUALS'}
        ],
        'AwsAccountId': [
            {'Value': '111111111111', 'Comparison': 'EQUALS'}  # Dev account
        ]
    },
    Actions=[{
        'Type': 'FINDING_FIELDS_UPDATE',
        'FindingFieldsUpdate': {
            'Workflow': {'Status': 'SUPPRESSED'},
            'Note': {
                'Text': 'Auto-suppressed: low severity finding in development account',
                'UpdatedBy': 'automation-rule'
            }
        }
    }]
)
```

---

## 4. DevOps Use Cases

### Use Case 1: Security Posture Dashboard

```
Security Hub enables:
  - AWS Foundational Security Best Practices
  - CIS AWS Foundations Benchmark
  
Daily review:
  Security Score: 87% (target: 95%)
  Failed Controls:
    [HIGH] IAM.4: Root access key still exists (2 accounts)
    [HIGH] S3.1: 3 buckets with public read (account 333333333333)
    [MEDIUM] EC2.2: Default VPC in use (6 accounts)
  
Action:
  - Critical findings → auto-remediated
  - Remaining → Jira tickets with SLA tracking
  - Weekly trend report to CISO
```

### Use Case 2: Compliance Evidence Collection

```
PCI DSS audit requirement: demonstrate continuous monitoring

Security Hub PCI DSS standard:
  - Evaluate 40+ controls against all accounts
  - Historical compliance data available
  - Export findings as evidence to S3
  
Audit deliverable:
  - Security Hub score: 95% over 12 months
  - Failed controls documented with remediation dates
  - Custom report via Lambda → PDF → S3 → shared with auditors
```

---

## 5. Integration Points

| Service | Security Hub Integration |
|---------|------------------------|
| **GuardDuty** | Threat detection findings ingested |
| **Inspector** | Vulnerability findings ingested |
| **Macie** | Sensitive data findings ingested |
| **IAM Access Analyzer** | Policy findings ingested |
| **Config** | Config rules results mapped to controls |
| **Firewall Manager** | WAF/Shield policy compliance |
| **EventBridge** | Findings trigger automated workflows |
| **Organizations** | Multi-account management with delegated admin |
| **Chatbot** | Security findings to Slack/Chime |

---

## 6. Exam Traps & Tips

### Trap 1: Security Hub ≠ Detection Service
- Security Hub does NOT detect threats itself
- It aggregates findings FROM other detection services (GuardDuty, Inspector, Macie)
- Think of it as a finding aggregator and posture management tool

### Trap 2: Security Standards ≠ Config Rules (but overlap)
- Security Hub standards use Config managed rules under the hood for many checks
- But Security Hub provides a unified compliance score and finding view
- AWS Config → Security Hub via the integration (Config rules can generate Security Hub findings)

### Trap 3: ASFF Normalization
- All sources normalize to ASFF
- `Severity.Label`: INFORMATIONAL, LOW, MEDIUM, HIGH, CRITICAL
- `RecordState`: ACTIVE (in scope) / ARCHIVED (resolved)
- `WorkflowState`/`WorkflowStatus`: NEW, NOTIFIED, IN_PROGRESS, SUPPRESSED, RESOLVED

### Trap 4: Custom Actions vs. Automation Rules
- **Custom Actions** = manual trigger from console (analyst-initiated)
- **Automation Rules** = automatic execution based on finding criteria
- Use automation rules for hands-off remediation; custom actions for analyst workflows

---

## 7. Practice Questions

**Q1.** A company uses GuardDuty, Inspector, and Macie. They want a single dashboard showing all security findings across all services and all accounts in their organization. Which service provides this?

A) Amazon Detective  
B) AWS CloudTrail Lake  
C) AWS Security Hub with multi-account aggregation  
D) AWS Config with Aggregator

**Answer: C**  
*Explanation:* AWS Security Hub aggregates findings from GuardDuty, Inspector, Macie, and other services into a single normalized format (ASFF). With multi-account configuration via Organizations and a delegated administrator account, all findings from all accounts appear in one dashboard. Detective is for investigation, Config is for configuration compliance, and CloudTrail Lake is for API audit analysis.

---

**Q2.** A security team wants Security Hub to automatically create a Jira ticket when a CRITICAL finding appears. No Lambda functions should be used. What is the most appropriate approach?

A) Configure Security Hub to directly integrate with Jira via native connector  
B) Use a Security Hub Custom Action connected to EventBridge, which triggers a Step Functions workflow with an HTTP task calling the Jira API  
C) Create a Security Hub Automation Rule that calls the Jira API  
D) Use AWS Chatbot to forward findings to a channel that creates Jira tickets

**Answer: B**  
*Explanation:* Security Hub doesn't natively connect to Jira. Without Lambda, Step Functions with an HTTP endpoint task (using `aws-sdk:states:startExecution`) can call external APIs. Alternatively, EventBridge API Destinations can call the Jira REST API directly. Automation Rules can update finding fields but cannot call external APIs directly.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Security Hub = **aggregator**, not a detector (it receives from GuardDuty, Inspector, Macie, etc.)
- ASFF = normalized finding format for all integrated services
- Security standards run continuous Config-based checks → compliance score
- Multi-account: delegated admin via Organizations
- `WorkflowStatus: SUPPRESSED` = suppress a finding (vs. RecordState: ARCHIVED = false positive)
- Automation Rules = automatic; Custom Actions = manual analyst trigger
- EventBridge: `detail-type: Security Hub Findings - Imported` for rule matching

### Integration Hierarchy

```
Detection Services → Security Hub → Aggregated View
  GuardDuty          Normalize     EventBridge → Automation
  Inspector          Standards     Dashboard
  Macie              Score         Insights
  IAM Analyzer       Suppress      Reports
```
