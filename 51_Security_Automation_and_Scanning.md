# 51 - Security Automation and Scanning

## 1. Overview

Security automation integrates security checks into the DevOps pipeline ("DevSecOps"), scanning code, containers, and infrastructure before deployment. For DOP-C02, understand how to embed security scanning into CI/CD pipelines using CodeBuild, Inspector, and third-party tools.

**DevSecOps pillars:**
- **SAST** (Static Application Security Testing) — Scan source code
- **DAST** (Dynamic Application Security Testing) — Test running application
- **SCA** (Software Composition Analysis) — Scan dependencies/libraries
- **Container scanning** — Scan Docker images for CVEs
- **IaC scanning** — Scan CloudFormation/Terraform for misconfigurations

---

## 2. Deep Dive

### Shift-Left Security Model

```
Traditional Security:         Shift-Left Security:
Code → Build → Test → Deploy  Code (SAST) → Build (SCA, container scan) → Test (DAST) → Deploy (runtime)
     ↓ (security at end)           ↓ (security at each stage)
  Expensive, slow to fix       Cheap, fast to fix, catches issues early
```

### Security Tools in CodeBuild

```yaml
# buildspec.yml with multiple security scans
version: 0.2

phases:
  pre_build:
    commands:
      # Install scanning tools
      - pip install bandit safety semgrep
      - npm install -g retire snyk

  build:
    commands:
      # SAST: Python code security scan
      - bandit -r src/ -f json -o bandit-results.json || true
      
      # SCA: Python dependency vulnerabilities
      - safety check --json --output safety-results.json || true
      
      # SAST: Multi-language semantic analysis
      - semgrep --config=p/owasp-top-ten src/ --json > semgrep-results.json || true
      
      # IaC scanning: CloudFormation security check
      - cfn_nag_scan --input-path cloudformation/ > cfn-nag-results.json || true
      
      # Checkov: Terraform/CloudFormation/Kubernetes security
      - checkov -d cloudformation/ -o json > checkov-results.json || true

  post_build:
    commands:
      # Fail build if CRITICAL findings
      - python check_scan_results.py

reports:
  SecurityScanReport:
    files:
      - bandit-results.json
      - semgrep-results.json
    file-format: CUCUMBERJSON

artifacts:
  files:
    - '**/*'
  secondary-artifacts:
    SecurityReports:
      files:
        - bandit-results.json
        - safety-results.json
        - semgrep-results.json
        - checkov-results.json
```

### Container Scanning Pipeline

```
CodeBuild builds Docker image
  ↓
Push to ECR
  ↓ (automatic)
Inspector Enhanced Scanning
  → Scan complete: EventBridge event
  ↓
Lambda: Check for CRITICAL/HIGH CVEs
  → CRITICAL found → fail deployment gate
  → No critical → proceed
  ↓
CodePipeline continues to deployment
```

**Alternative: Scan before push:**
```yaml
# buildspec.yml: scan locally before pushing to ECR
  post_build:
    commands:
      # Trivy: fast container scanner
      - trivy image --exit-code 1 --severity CRITICAL myapp:latest
      # Exit code 1 on CRITICAL CVEs → fails build
      
      # If no critical: push to ECR
      - docker push $ECR_URI/myapp:latest
```

### IaC Security Scanning

```yaml
# cfn-guard rules file: enforce org security policies
# Guard checks CloudFormation templates against custom rules

let s3_resources = Resources.*[ Type == 'AWS::S3::Bucket' ]

rule s3_encryption_required {
  %s3_resources.Properties.BucketEncryption NOT EMPTY <<
    "S3 buckets must have encryption configured"
  >>
}

rule s3_no_public_access {
  %s3_resources.Properties.PublicAccessBlockConfiguration.BlockPublicAcls == true <<
    "S3 buckets must block public ACLs"
  >>
}

# In buildspec.yml:
# cfn-guard validate -d template.yaml -r security-rules.guard --show-summary all
```

### CodeGuru Reviewer for Code Analysis

```yaml
# CodeGuru Reviewer integration (automatic with CodeCommit)
# Or via API for other source providers:

CodeGuruReviewer:
  Type: AWS::CodeGuruReviewer::RepositoryAssociation
  Properties:
    Type: CodeCommit
    Name: !Ref CodeCommitRepo
    
# CodeGuru Reviewer automatically reviews PRs and comments on:
#   - Security issues
#   - Common bugs
#   - AWS best practice violations
#   - Resource leak patterns
```

---

## 3. Configuration & Code Examples

### Complete DevSecOps Pipeline

```yaml
# CodePipeline with security gates
Pipeline:
  Type: AWS::CodePipeline::Pipeline
  Properties:
    Stages:
      - Name: Source
        Actions:
          - Name: GitSource
            ActionTypeId:
              Category: Source
              Owner: AWS
              Provider: CodeCommit
              Version: '1'

      - Name: SecurityScan
        Actions:
          # SAST + SCA in CodeBuild
          - Name: SAST
            ActionTypeId:
              Category: Build
              Owner: AWS
              Provider: CodeBuild
              Version: '1'
            Configuration:
              ProjectName: !Ref SASTScanProject
            RunOrder: 1
          
          # IaC scanning
          - Name: IaCScan
            ActionTypeId:
              Category: Build
              Owner: AWS
              Provider: CodeBuild
              Version: '1'
            Configuration:
              ProjectName: !Ref IaCScanProject
            RunOrder: 1

      - Name: Build
        Actions:
          - Name: BuildAndPush
            ActionTypeId:
              Category: Build
              Owner: AWS
              Provider: CodeBuild
              Version: '1'
            Configuration:
              ProjectName: !Ref BuildProject

      - Name: ContainerScan
        Actions:
          # Lambda checks Inspector findings for built image
          - Name: InspectorGate
            ActionTypeId:
              Category: Invoke
              Owner: AWS
              Provider: Lambda
              Version: '1'
            Configuration:
              FunctionName: !Ref InspectorGateFunction

      - Name: Deploy
        Actions:
          - Name: DeployToStaging
            # ...
```

### Security Scan Gate Lambda

```python
import boto3
import json

inspector = boto3.client('inspector2')
codepipeline = boto3.client('codepipeline')
ecr = boto3.client('ecr')

BLOCKING_SEVERITY_LEVELS = ['CRITICAL']
WARNING_SEVERITY_LEVELS = ['HIGH']

def handler(event, context):
    """
    Pipeline gate: check Inspector findings for the built container image.
    Called after CodeBuild pushes image to ECR.
    """
    job_id = event['CodePipeline.job']['id']
    job_data = event['CodePipeline.job']['data']
    
    try:
        # Get image details from pipeline artifacts
        user_params = json.loads(
            job_data.get('actionConfiguration', {})
                    .get('configuration', {})
                    .get('UserParameters', '{}')
        )
        
        repository_name = user_params.get('repositoryName', 'my-app')
        image_tag = user_params.get('imageTag', 'latest')
        
        # Get image digest for the tag
        image_detail = ecr.describe_images(
            repositoryName=repository_name,
            imageIds=[{'imageTag': image_tag}]
        )
        image_digest = image_detail['imageDetails'][0]['imageDigest']
        
        # Get Inspector findings for this image
        findings_response = inspector.list_findings(
            filterCriteria={
                'ecrImageHash': [
                    {'comparison': 'EQUALS', 'value': image_digest}
                ],
                'findingStatus': [
                    {'comparison': 'EQUALS', 'value': 'ACTIVE'}
                ]
            }
        )
        
        findings = findings_response.get('findings', [])
        
        # Categorize findings
        blocking = [f for f in findings if f['severity'] in BLOCKING_SEVERITY_LEVELS]
        warnings = [f for f in findings if f['severity'] in WARNING_SEVERITY_LEVELS]
        
        if blocking:
            # Fail the pipeline
            finding_details = '; '.join([
                f"{f['severity']}: {f['title']}" for f in blocking[:3]
            ])
            
            codepipeline.put_job_failure_result(
                jobId=job_id,
                failureDetails={
                    'type': 'JobFailed',
                    'message': f'Deployment blocked: {len(blocking)} CRITICAL CVE(s) found. '
                               f'Fix these vulnerabilities before deploying: {finding_details}'
                }
            )
            return
        
        # Build summary for success message
        summary = (f"Security gate passed. "
                   f"CRITICAL: 0, HIGH: {len(warnings)}, "
                   f"Other: {len(findings) - len(warnings)}")
        
        codepipeline.put_job_success_result(
            jobId=job_id,
            executionDetails={
                'summary': summary,
                'percentComplete': 100
            }
        )
        
    except Exception as e:
        codepipeline.put_job_failure_result(
            jobId=job_id,
            failureDetails={
                'type': 'JobFailed',
                'message': f'Security gate error: {str(e)}'
            }
        )
```

### DAST with AWS CodeBuild

```yaml
# Dynamic testing against staging environment
DASTProject:
  Type: AWS::CodeBuild::Project
  Properties:
    Name: dast-scanning
    Source:
      Type: CODEPIPELINE
    Environment:
      Type: LINUX_CONTAINER
      Image: aws/codebuild/standard:7.0
      EnvironmentVariables:
        - Name: TARGET_URL
          Value: https://staging.example.com
    Buildspec: |
      version: 0.2
      phases:
        install:
          commands:
            - docker pull owasp/zap2docker-stable
        build:
          commands:
            # OWASP ZAP automated scan
            - |
              docker run -v $(pwd):/zap/wrk owasp/zap2docker-stable \
                zap-api-scan.py \
                -t $TARGET_URL/api/openapi.json \
                -f openapi \
                -r zap-report.html \
                -J zap-report.json \
                -l INFO
            
            # Check for HIGH/CRITICAL findings
            - python3 check_zap_results.py zap-report.json
      
      artifacts:
        files:
          - zap-report.html
          - zap-report.json
```

---

## 4. DevOps Use Cases

### Use Case: Security Quality Gate in Pipeline

```
Security Gate Policy:
  CRITICAL findings → Block deployment (fail pipeline)
  HIGH findings → Allow but create Jira ticket (warn)
  MEDIUM/LOW → Allow, track in security backlog

Pipeline security stages:
  1. SAST (on every commit): Bandit, Semgrep, ESLint security
  2. SCA (on every build): pip audit, npm audit, OWASP Dependency Check
  3. IaC scan (on every build): cfn-nag, Checkov, cfn-guard
  4. Container scan (after ECR push): Inspector enhanced scanning
  5. DAST (after staging deploy): OWASP ZAP against staging API
  6. Secret scanning (every commit): detect-secrets, Gitleaks

Results fed to Security Hub custom findings
Weekly security debt report to development teams
```

---

## 5. Integration Points

| Tool | Integration |
|------|------------|
| **Bandit** | SAST for Python in CodeBuild |
| **Semgrep** | Multi-language SAST in CodeBuild |
| **Trivy** | Container scanning in CodeBuild (before ECR push) |
| **Inspector** | Continuous ECR scanning after push |
| **cfn-nag/Checkov** | IaC scanning in CodeBuild |
| **CodeGuru Reviewer** | Automated PR code review |
| **OWASP ZAP** | DAST against running applications |
| **Security Hub** | Central aggregation of all findings |
| **CodePipeline** | Orchestration with security gate Lambda actions |

---

## 6. Exam Traps & Tips

### Trap 1: SAST vs. DAST
- **SAST** = scans source code (no running app needed) → run in CodeBuild during build
- **DAST** = tests running application → run against deployed staging environment
- Both needed; SAST catches code issues, DAST catches runtime behavior

### Trap 2: Container Scanning Timing
- Inspector scans ECR images automatically after push (enhanced scanning)
- Trivy in CodeBuild can scan locally BEFORE push (faster gate, blocks bad images)
- Best practice: both — Trivy during build (fast feedback) + Inspector continuously (new CVEs)

### Trap 3: IaC Scanning Tools
- `cfn-nag`: focuses on CloudFormation security rules
- `Checkov`: broader, supports CloudFormation, Terraform, Kubernetes
- `cfn-guard`: AWS native rules engine, write custom policies
- All can run in CodeBuild, produce exit codes for pipeline gating

### Trap 4: Security Findings Aggregation
- CodeGuru, Inspector, and Security Hub all integrate together
- Security Hub provides unified view; don't set up separate notification pipelines per tool
- Route all findings → Security Hub → single EventBridge rule → automation

---

## 7. Practice Questions

**Q1.** A DevOps team wants to prevent deployment of code containing SQL injection vulnerabilities. The team uses Python. At what pipeline stage should this check occur, and which tool is appropriate?

A) DAST scan against production after deployment using ZAP  
B) SAST scan in the CodeBuild Build stage using Bandit (Python static analysis); fail the build if HIGH/CRITICAL SQL injection patterns are detected  
C) Manual code review before each deployment  
D) AWS WAF to detect and block SQL injection at runtime

**Answer: B**  
*Explanation:* SAST (Static Application Security Testing) scans source code for known vulnerability patterns including SQL injection. Bandit is a Python security linter that runs in CodeBuild. Running it during the build stage prevents vulnerable code from ever being deployed. DAST (ZAP) tests running applications but finding SQL injection post-deployment means the vulnerability already reached the test environment. WAF mitigates but doesn't prevent the underlying vulnerability.

---

**Q2.** After a container image is built and pushed to ECR, how can a team automatically block deployment to production if the image contains CRITICAL CVEs discovered AFTER the initial build?

A) Re-run the build every day to check for new CVEs  
B) Inspector Enhanced Scanning continuously re-evaluates ECR images as new CVEs are published; an EventBridge rule on Inspector CRITICAL findings triggers a CodePipeline pipeline to be stopped/rolled back  
C) Trivy scans during build catch all future CVEs  
D) ECR lifecycle policies remove images with CVEs

**Answer: B**  
*Explanation:* Inspector continuously re-evaluates ECR images as new CVE databases are published, even after the image was built and passed the initial scan. When a new CRITICAL CVE is discovered that affects an existing image, Inspector creates a finding. An EventBridge rule can detect this and trigger automated response (notify team, block future deployments, trigger patching workflow). Trivy scans only run during build time — they can't detect new CVEs published after the build.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **SAST** = code scanning at build time (Bandit, Semgrep, CodeGuru)
- **DAST** = runtime scanning against deployed app (OWASP ZAP)
- **Container scan** = CVE scanning for Docker images (Inspector, Trivy)
- **IaC scan** = CloudFormation/Terraform security (cfn-nag, Checkov)
- Inspector ECR enhanced scanning = **continuous** re-evaluation as new CVEs published
- CodeBuild exit code 1 → build fails → pipeline stops
- Security findings → Security Hub → centralized view + EventBridge automation

### Security Gate Decision Matrix

| Finding Type | Action |
|-------------|--------|
| CRITICAL (SAST/Container) | Block deployment immediately |
| HIGH | Allow + create tracking ticket |
| MEDIUM/LOW | Allow + add to security backlog |
| Post-deployment CRITICAL CVE | Trigger patching workflow, notify team |
