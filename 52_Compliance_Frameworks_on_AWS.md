# 52 - Compliance Frameworks on AWS

## 1. Overview

AWS provides tools and services to help meet regulatory compliance requirements. For DOP-C02, understand how to map compliance frameworks (PCI DSS, HIPAA, SOC 2, CIS) to AWS services and implement automated compliance monitoring.

**Key compliance tools:**
- **AWS Config Conformance Packs** — Pre-packaged compliance rule sets
- **Security Hub Standards** — CIS, PCI DSS, NIST standards with scoring
- **Artifact** — On-demand access to AWS compliance reports
- **Audit Manager** — Continuous evidence collection for audits

---

## 2. Deep Dive

### Compliance Framework Mapping

| Framework | Key Controls | AWS Services |
|-----------|-------------|--------------|
| **PCI DSS** | Encrypt cardholder data, access control, audit logs | KMS, CloudTrail, VPC, WAF, Inspector |
| **HIPAA** | PHI protection, audit controls, integrity | KMS, CloudTrail, S3 encryption, RDS encryption |
| **SOC 2** | Security, availability, confidentiality | Most AWS security services |
| **CIS Benchmarks** | Configuration standards | Config, Security Hub CIS standard |
| **NIST 800-53** | Comprehensive control framework | Config, CloudTrail, IAM, GuardDuty |
| **ISO 27001** | Information security management | AWS Artifact for ISO certs |
| **FedRAMP** | US government requirements | GovCloud, approved services |

### AWS Config Conformance Packs

```yaml
# Deploy PCI DSS conformance pack
PCIDSSConformancePack:
  Type: AWS::Config::ConformancePack
  Properties:
    ConformancePackName: pci-dss-operational-best-practices
    TemplateS3Uri: s3://aws-configservice-us-east-1/conformance-packs/Operational-Best-Practices-for-PCI-DSS.yaml
    ConformancePackInputParameters:
      - ParameterName: S3TargetBucketNameForEnableLogging
        ParameterValue: !Ref ComplianceBucket
```

**Available conformance packs:**
```
AWS-PCI-DSS-v321
  → 40+ Config rules aligned to PCI DSS v3.2.1

AWS-HIPAA-Security
  → 50+ Config rules for HIPAA Security Rule

AWS-CIS-Level-1 / AWS-CIS-Level-2
  → CIS AWS Foundations Benchmark controls

Operational-Best-Practices-for-*
  → Service-specific: EC2, S3, RDS, IAM, Lambda, etc.
  → Hundreds of rules covering AWS best practices
```

### Security Hub Standards for Compliance

```
Enable standards in Security Hub:
  → AWS Foundational Security Best Practices (FSBP)
  → CIS AWS Foundations Benchmark v1.2.0 / v1.4.0
  → PCI DSS v3.2.1
  → NIST SP 800-53 Rev 5

Each standard has controls (Config rule evaluations)
Overall score: % of controls PASSING

Example compliance dashboard:
  FSBP: 94% (failing: 3 IAM controls, 2 EC2 controls)
  CIS Level 2: 89% (failing: 7 controls)
  
Action: Fix failing controls, rescan, achieve 100% score
Evidence: Export compliance report for auditors
```

### AWS Audit Manager

```
Audit Manager continuously collects evidence:
  - CloudTrail API logs as evidence
  - Config resource configurations as evidence
  - Security Hub findings as evidence
  - Custom evidence from your own data

Framework support:
  - PCI DSS
  - HIPAA
  - SOC 2
  - CIS Benchmarks
  - Custom frameworks

Assessment:
  Create assessment → select framework + AWS accounts/services
  Audit Manager automatically:
    → Maps controls to AWS evidence
    → Collects evidence daily
    → Generates assessment reports
    
Result: When auditor asks "prove you comply with PCI DSS",
        export Audit Manager assessment report with evidence
```

### AWS Artifact

```
AWS Artifact provides:
  - AWS compliance reports: SOC 1, SOC 2, SOC 3
  - ISO certificates: ISO 27001, 27017, 27018, 9001
  - PCI DSS Attestation of Compliance (AoC)
  - CSA STAR certification
  - And many more...

Access: AWS Console → Artifact → Reports
Agreements: NDA, BAA (Business Associate Agreement for HIPAA)

Use case: Auditor asks for AWS ISO 27001 certificate
          → Download from Artifact (not from AWS website)
          → Customer responsible for their own compliance on AWS
```

---

## 3. Configuration & Code Examples

### Automated Compliance Reporting

```python
import boto3
import json
from datetime import datetime, timedelta

def generate_compliance_report():
    """Generate compliance summary report from Security Hub and Config."""
    
    sh = boto3.client('securityhub')
    config = boto3.client('config')
    
    report = {
        'generatedAt': datetime.utcnow().isoformat(),
        'standards': [],
        'topFailingControls': [],
        'accountSummary': []
    }
    
    # Get Security Hub compliance scores
    standards = sh.get_enabled_standards()['StandardsSubscriptions']
    
    for standard in standards:
        controls = sh.describe_standards_controls(
            StandardsSubscriptionArn=standard['StandardsSubscriptionArn']
        )['Controls']
        
        total = len(controls)
        passed = sum(1 for c in controls if c.get('ControlStatus') == 'ENABLED' 
                    and c.get('ComplianceStatus') == 'PASSED')
        failed = sum(1 for c in controls if c.get('ComplianceStatus') == 'FAILED')
        
        report['standards'].append({
            'name': standard['StandardsArn'].split('/')[-2],
            'totalControls': total,
            'passed': passed,
            'failed': failed,
            'score': round(passed / total * 100, 1) if total > 0 else 0
        })
        
        # Collect top failing controls
        for control in controls:
            if control.get('ComplianceStatus') == 'FAILED':
                report['topFailingControls'].append({
                    'controlId': control['ControlId'],
                    'title': control['Title'],
                    'severity': control['SeverityRating'],
                    'standard': standard['StandardsArn'].split('/')[-2]
                })
    
    # Sort by severity
    report['topFailingControls'].sort(
        key=lambda x: {'CRITICAL': 0, 'HIGH': 1, 'MEDIUM': 2, 'LOW': 3}
                      .get(x.get('severity', 'LOW'), 4)
    )
    
    # Store report in S3
    s3 = boto3.client('s3')
    report_key = f"compliance-reports/{datetime.utcnow().strftime('%Y/%m/%d')}/compliance-report.json"
    s3.put_object(
        Bucket='compliance-reports-bucket',
        Key=report_key,
        Body=json.dumps(report, indent=2),
        ContentType='application/json'
    )
    
    return report

# Schedule this via EventBridge Scheduler:
# cron(0 6 1 * ? *) = First day of each month at 6 AM UTC
```

### CloudFormation: Compliance Controls Stack

```yaml
# Baseline compliance controls for all accounts
# Deploy via StackSet to all production accounts

Resources:
  # CloudTrail for audit evidence
  ComplianceTrail:
    Type: AWS::CloudTrail::Trail
    Properties:
      IsLogging: true
      S3BucketName: !Sub 'org-cloudtrail-${AuditAccountId}'
      IsMultiRegionTrail: true
      IncludeGlobalServiceEvents: true
      EnableLogFileValidation: true
      CloudWatchLogsLogGroupArn: !GetAtt CloudTrailLogGroup.Arn
      CloudWatchLogsRoleArn: !GetAtt CloudTrailLogsRole.Arn

  # Config for configuration compliance
  ConfigRecorder:
    Type: AWS::Config::ConfigurationRecorder
    Properties:
      RoleARN: !Sub 'arn:aws:iam::${AWS::AccountId}:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig'
      RecordingGroup:
        AllSupported: true
        IncludeGlobalResourceTypes: true

  # Key compliance Config rules
  EncryptedVolumeRule:
    Type: AWS::Config::ConfigRule
    DependsOn: ConfigRecorder
    Properties:
      ConfigRuleName: encrypted-volumes
      Source:
        Owner: AWS
        SourceIdentifier: ENCRYPTED_VOLUMES

  S3PublicRule:
    Type: AWS::Config::ConfigRule
    DependsOn: ConfigRecorder
    Properties:
      ConfigRuleName: s3-bucket-public-access-prohibited
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_LEVEL_PUBLIC_ACCESS_PROHIBITED

  MFAEnabledRule:
    Type: AWS::Config::ConfigRule
    DependsOn: ConfigRecorder
    Properties:
      ConfigRuleName: mfa-enabled-for-iam-console-access
      Source:
        Owner: AWS
        SourceIdentifier: MFA_ENABLED_FOR_IAM_CONSOLE_ACCESS

  # VPC Flow Logs for network audit trail
  VPCFlowLogs:
    Type: AWS::EC2::FlowLog
    Properties:
      DeliverLogsPermissionArn: !GetAtt FlowLogsRole.Arn
      LogGroupName: /aws/vpc/flowlogs
      ResourceId: !Ref ProductionVPC
      ResourceType: VPC
      TrafficType: ALL
```

---

## 4. DevOps Use Cases

### Use Case: Automated PCI DSS Compliance

```
PCI DSS scope: Applications processing credit card data

Continuous monitoring:
  AWS Config Conformance Pack: PCI DSS
    → 40+ automated checks running continuously
    → Non-compliant resources flagged immediately

  Security Hub PCI DSS standard:
    → Control scores tracked
    → Trends over time

  CloudTrail + Config:
    → All changes to PCI-scoped resources logged
    → Audit trail for Requirement 10

  Encryption:
    → KMS CMK for all PCI-scoped data stores (Req 3)
    → TLS 1.2+ for data in transit (Req 4)

  GuardDuty + Inspector:
    → Continuous threat monitoring (Req 11)
    → Vulnerability scanning (Req 11.2)

Audit deliverables:
  → Audit Manager assessment report
  → Security Hub compliance score
  → AWS Artifact: PCI DSS Attestation of Compliance (for AWS infrastructure)
  → QSA reviews: evidence from all above
```

---

## 5. Integration Points

| Service | Compliance Role |
|---------|----------------|
| **AWS Config** | Continuous resource evaluation + remediation |
| **Security Hub** | Aggregate compliance scores + findings |
| **Audit Manager** | Evidence collection + assessment reports |
| **Artifact** | AWS compliance certifications/reports |
| **CloudTrail** | Audit log evidence |
| **GuardDuty** | Threat detection evidence |
| **Inspector** | Vulnerability scan evidence |
| **Macie** | PII/data classification evidence |
| **KMS** | Encryption compliance |

---

## 6. Exam Traps & Tips

### Trap 1: AWS Compliance ≠ Customer Compliance
- AWS is compliant with PCI DSS for AWS infrastructure
- YOU must be compliant for your application running on AWS (shared responsibility)
- AWS Artifact provides AWS's compliance certificates; you need your own audits

### Trap 2: Conformance Pack vs. Individual Rules
- Individual Config rules: created one by one, managed independently
- Conformance packs: bundle of rules deployed together, can have score
- For compliance frameworks: use conformance packs (simpler, aligned to standards)

### Trap 3: Audit Manager vs. Security Hub
- **Security Hub**: near-real-time security posture with scoring
- **Audit Manager**: collects audit evidence, maps to frameworks, generates reports
- Both valuable for compliance; Audit Manager specifically designed for auditor deliverables

---

## 7. Practice Questions

**Q1.** A company is preparing for a PCI DSS audit. The QSA asks for continuous evidence that encrypted EBS volumes have been maintained across all production accounts. What provides this evidence most efficiently?

A) Manual screenshots of the AWS console taken monthly  
B) AWS Audit Manager assessment for PCI DSS framework, which continuously collects Config compliance data as evidence mapped to PCI DSS controls  
C) Weekly Athena queries against CloudTrail logs  
D) GuardDuty findings exported to S3

**Answer: B**  
*Explanation:* AWS Audit Manager maps AWS evidence sources (Config, CloudTrail, Security Hub) to compliance framework controls. For PCI DSS, it continuously collects evidence that EBS encryption controls are met and provides structured evidence reports that QSAs can review. This eliminates manual evidence collection and provides continuous, tamper-evident audit trails.

---

**Q2.** A company needs to quickly deploy the same set of 30 Config rules aligned to CIS Benchmarks across all 50 accounts in their organization. What is the most efficient approach?

A) Write CloudFormation templates with 30 Config rules and deploy to each account  
B) Use AWS Config Conformance Pack (AWS-CIS-Level-2) deployed via StackSets with `AutoDeployment: true` to all accounts in the organization  
C) Manually enable each Config rule in each account through the console  
D) Use Security Hub to deploy Config rules

**Answer: B**  
*Explanation:* AWS Config Conformance Packs provide pre-built bundles of rules aligned to standards like CIS. Deploying via CloudFormation StackSets with Organizations service-managed permissions and `AutoDeployment: true` pushes the conformance pack to all existing and future accounts in the target OUs. This is far more efficient than writing 30 individual rules or manual console work.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **Shared Responsibility**: AWS is compliant with its infrastructure; you're responsible for your applications
- **Config Conformance Packs** = pre-packaged compliance rule bundles (PCI DSS, CIS, HIPAA)
- **Security Hub Standards** = continuous compliance scoring with finding management
- **Audit Manager** = evidence collection + auditor-ready reports
- **Artifact** = download AWS compliance certifications (SOC, ISO, PCI AoC)
- Deploy conformance packs via **StackSets + AutoDeployment** for org-wide coverage

### Compliance Tool Reference

| Need | Tool |
|------|------|
| Pre-built compliance rules | Config Conformance Pack |
| Compliance score dashboard | Security Hub Standards |
| Evidence for auditors | Audit Manager |
| AWS's own compliance certs | Artifact |
| Continuous resource evaluation | Config |
| API audit trail | CloudTrail |
