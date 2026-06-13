# 39 - Amazon Inspector

## 1. Overview

Amazon Inspector is an automated vulnerability assessment service that continuously scans EC2 instances, container images in ECR, and Lambda functions for software vulnerabilities and unintended network exposure. For DOP-C02, Inspector integrates into CI/CD pipelines to shift vulnerability scanning left.

**What Inspector scans:**
- **EC2 instances** — OS packages, software vulnerabilities (CVEs), network reachability
- **ECR container images** — CVEs in container image layers (on push and continuously)
- **Lambda functions** — CVE scan of Lambda function code and layers

---

## 2. Deep Dive

### Inspector v2 Architecture

```
Inspector Agent-Based (Inspector Classic) ← OLD
Inspector v2 (current):
  - EC2: SSM Agent required (agentless discovery, then deep scan via SSM)
  - ECR: Scans happen automatically on push; no agent needed
  - Lambda: No agent needed; scans code packages
  
Findings → Security Hub (automatically)
Findings → EventBridge (automatically)
```

### Finding Types

```
Software Vulnerability:
  Type:  CVE (Common Vulnerability and Exposure)
  Data:  CVSS score, severity, affected package, fix version
  Example: CVE-2024-1234 — Critical RCE in OpenSSL 3.0.x

Network Reachability:
  Type:  Network path analysis
  Data:  Which EC2 instances are reachable from internet on which ports
  Example: EC2 i-1234 is reachable on port 22 from 0.0.0.0/0

Code Vulnerability (Lambda):
  Type:  Code analysis for known insecure patterns
  Data:  Specific code location, vulnerability type
```

**Finding severity (Inspector-specific):**
- **Critical**: CVSS ≥ 9.0
- **High**: CVSS 7.0-8.9
- **Medium**: CVSS 4.0-6.9
- **Low**: CVSS < 4.0

### CI/CD Integration Pattern

```
Developer pushes code
  ↓
CodeBuild: docker build -t myapp:latest
  ↓
ECR: docker push myapp:latest
  ↓
Inspector: automatic scan triggered on push
  ↓
EventBridge: Inspector Finding event
  ↓
Lambda: Check severity
  - CRITICAL findings → fail pipeline (block deployment)
  - HIGH findings → notify team, allow deployment with exception
  - MEDIUM/LOW → allow, schedule for patching
```

### Suppression Rules

```
Known acceptable risk:
  Suppress finding for specific CVE + specific resource
  Example: CVE-2023-1234 affects dev instances only (accepted risk)
  
Suppression rule:
  Title: Suppress dev instance low findings
  Criteria:
    - Severity: LOW, INFORMATIONAL
    - Resource tag: Environment=dev
  Action: SUPPRESSED
```

---

## 3. Configuration & Code Examples

### Enable Inspector for Organization

```python
import boto3

inspector = boto3.client('inspector2')

# Enable Inspector for account (run in each account or via delegated admin)
inspector.enable(
    resourceTypes=['EC2', 'ECR', 'LAMBDA', 'LAMBDA_CODE'],
    accountIds=['CURRENT']  # or specific accounts if admin
)

# Enable for all org accounts (run from delegated admin)
inspector.enable(
    resourceTypes=['EC2', 'ECR', 'LAMBDA', 'LAMBDA_CODE'],
    accountIds=[acc['id'] for acc in get_org_accounts()]
)
```

### CloudFormation: Inspector EventBridge Integration

```yaml
# Alert on critical Inspector findings
InspectorCriticalFindingRule:
  Type: AWS::Events::Rule
  Properties:
    Name: inspector-critical-finding
    State: ENABLED
    EventPattern:
      source:
        - aws.inspector2
      detail-type:
        - Inspector2 Finding
      detail:
        severity:
          - CRITICAL
        status:
          - ACTIVE
    Targets:
      - Id: SecurityAlert
        Arn: !Ref SecurityAlertTopic
        InputTransformer:
          InputPathsMap:
            title: "$.detail.title"
            severity: "$.detail.severity"
            resource: "$.detail.resources[0].id"
            fixVersion: "$.detail.packageVulnerabilityDetails.vulnerablePackages[0].fixedInVersion"
          InputTemplate: |
            "<severity> Inspector Finding: <title> - Resource: <resource> - Fix available in: <fixVersion>"

# Fail CodePipeline when critical ECR findings detected
BlockOnCriticalECRFinding:
  Type: AWS::Events::Rule
  Properties:
    Name: block-pipeline-on-ecr-critical
    State: ENABLED
    EventPattern:
      source:
        - aws.inspector2
      detail-type:
        - Inspector2 Finding
      detail:
        severity:
          - CRITICAL
        resources:
          type:
            - AWS_ECR_CONTAINER_IMAGE
    Targets:
      - Id: PipelineBlockFunction
        Arn: !GetAtt PipelineBlockFunction.Arn
```

### CI/CD Gate: Check Inspector Results Before Deployment

```python
import boto3
import time

inspector = boto3.client('inspector2')
codepipeline = boto3.client('codepipeline')

def check_ecr_findings(event, context):
    """
    Checks Inspector findings for an ECR image before allowing deployment.
    Called as CodePipeline Lambda action.
    """
    job_id = event['CodePipeline.job']['id']
    
    # Get ECR image digest from pipeline artifacts
    image_digest = get_image_digest_from_artifacts(event)
    repository_name = 'my-app'
    
    try:
        # Get Inspector findings for this specific image
        response = inspector.list_findings(
            filterCriteria={
                'ecrImageHash': [
                    {'comparison': 'EQUALS', 'value': image_digest}
                ],
                'severity': [
                    {'comparison': 'EQUALS', 'value': 'CRITICAL'},
                    {'comparison': 'EQUALS', 'value': 'HIGH'}
                ],
                'findingStatus': [
                    {'comparison': 'EQUALS', 'value': 'ACTIVE'}
                ]
            }
        )
        
        critical_findings = [
            f for f in response['findings'] 
            if f['severity'] == 'CRITICAL'
        ]
        high_findings = [
            f for f in response['findings'] 
            if f['severity'] == 'HIGH'
        ]
        
        if critical_findings:
            # Block deployment
            codepipeline.put_job_failure_result(
                jobId=job_id,
                failureDetails={
                    'type': 'JobFailed',
                    'message': f'Deployment blocked: {len(critical_findings)} CRITICAL CVEs found in container image. '
                               f'Fix: {critical_findings[0]["title"]}'
                }
            )
            return
        
        if high_findings:
            # Allow but notify
            print(f"WARNING: {len(high_findings)} HIGH severity findings. Proceeding with notification.")
        
        # Allow deployment
        codepipeline.put_job_success_result(
            jobId=job_id,
            executionDetails={
                'summary': f'Inspector scan passed. HIGH: {len(high_findings)}, CRITICAL: 0'
            }
        )
        
    except Exception as e:
        codepipeline.put_job_failure_result(
            jobId=job_id,
            failureDetails={'type': 'JobFailed', 'message': str(e)}
        )
```

---

## 4. DevOps Use Cases

### Use Case 1: Shift-Left Container Security

```
CI/CD Pipeline:

Build Stage:
  CodeBuild → docker build → docker push ECR
  
Inspector Scan (automatic on ECR push):
  Scan duration: ~2-5 minutes for most images
  EventBridge event when complete with findings

Validation Stage:
  CodePipeline Lambda Action → check Inspector findings
  CRITICAL found → fail pipeline, notify team
  No critical → proceed to deploy

Benefits:
  - Catch CVEs before they reach production
  - Fix at build time (cheap) vs. production (expensive)
  - Automated gate: no manual security review needed
```

### Use Case 2: Continuous EC2 Vulnerability Monitoring

```
Inspector continuously monitors EC2 instances:
  - New CVE disclosed → Inspector re-evaluates affected instances
  - Package update on instance → Inspector rescans
  - Security group change → Inspector re-evaluates network reachability

Weekly report:
  Lambda → Inspector API → get findings by severity
  Generate report: instances needing patching this sprint
  SSM Patch Manager: schedule patching for affected instances
```

---

## 5. Integration Points

| Service | Inspector Integration |
|---------|----------------------|
| **ECR** | Automatic scan on image push (enhanced scanning) |
| **SSM Agent** | Required for EC2 scanning |
| **Security Hub** | All findings flow to Security Hub |
| **EventBridge** | Findings trigger automated workflows |
| **CodePipeline** | Lambda action gates deployment on Inspector results |
| **Organizations** | Delegated admin for multi-account management |

---

## 6. Exam Traps & Tips

### Trap 1: ECR Basic vs. Enhanced Scanning
- **Basic scanning**: uses Clair, scans on push only, OS packages only
- **Enhanced scanning**: Inspector, continuous re-scanning as new CVEs are published
- DOP-C02 questions about continuous ECR vulnerability monitoring → Enhanced Scanning (Inspector)

### Trap 2: Inspector Requires SSM Agent for EC2
- Inspector v2 EC2 scanning uses SSM Agent for deep scanning
- EC2 instances without SSM Agent → Inspector can still do network reachability analysis but not package vulnerability scanning
- Systems Manager Fleet Manager shows which instances have SSM Agent installed

### Trap 3: Inspector Findings in Security Hub
- Inspector findings automatically appear in Security Hub
- No additional configuration needed if Security Hub integration is enabled
- Finding format: ASFF (same as GuardDuty, Macie)

---

## 7. Practice Questions

**Q1.** A DevOps team wants to prevent deployment of container images with CRITICAL CVEs to production. Inspector is enabled on ECR. What is the most automated way to enforce this gate in a CodePipeline?

A) Manually review Inspector findings before clicking the Deploy button  
B) Add a Lambda action in CodePipeline that calls Inspector's ListFindings API filtering for CRITICAL findings on the built image; fail the pipeline if any are found  
C) Configure ECR to reject image pushes with CRITICAL findings  
D) Use AWS Config to evaluate ECR images for vulnerabilities

**Answer: B**  
*Explanation:* Inspector scans ECR images on push and findings are queryable via API. A CodePipeline Lambda action can call `inspector2:ListFindings` filtered to the specific image digest and CRITICAL severity. If findings exist, `put_job_failure_result` fails the pipeline. This provides an automated gate without manual review while allowing the image to be built and scanned before the deployment gate.

---

**Q2.** After enabling Inspector for EC2 instances, an operations team notices that some instances show no vulnerability findings even though they have outdated packages. What is the most likely cause?

A) Inspector only scans EC2 instances in the default VPC  
B) The SSM Agent is not installed or running on those instances  
C) Inspector requires manual scans to be initiated  
D) Inspector only evaluates instances with specific tags

**Answer: B**  
*Explanation:* Amazon Inspector v2 uses the AWS Systems Manager (SSM) Agent to perform deep package scanning on EC2 instances. If the SSM Agent is not installed, not running, or the instance doesn't have the required IAM role for SSM, Inspector can only perform network reachability analysis but cannot assess installed packages for CVEs.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Inspector v2 is **agentless** for ECR/Lambda; EC2 requires **SSM Agent**
- ECR **enhanced scanning** = Inspector (continuous); **basic scanning** = Clair (push only)
- CVSS ≥ 9.0 = CRITICAL; 7.0-8.9 = HIGH
- Findings flow automatically to Security Hub
- EventBridge enables automated pipeline gating on Inspector results
- Inspector re-evaluates when: new CVE published, package changes, network changes

### CI/CD Security Gate Pattern

```
ECR Push → Inspector Scan → EventBridge
                               ↓
CodePipeline Lambda Action checks findings
  CRITICAL found → pipeline FAILS
  HIGH found → allow + notify
  No critical → pipeline PASSES → deploy
```
