# 08 - Testing Strategies in CI/CD

## 1. Overview

Testing in CI/CD pipelines ensures code quality, functionality, performance, and security at every stage of the delivery process. The DOP-C02 exam tests your ability to design test strategies that are automated, fast, and provide the right level of confidence before deploying to production.

**Testing pyramid concept:**
```
           /\
          /  \
         / E2E \ (few, slow, expensive)
        /--------\
       / Integration\ (moderate)
      /--------------\
     /   Unit Tests   \ (many, fast, cheap)
    /------------------\
```

**Where testing fits in a pipeline:**
```
Commit → Unit Tests → Build → Integration Tests → Staging Deploy → 
→ E2E/Acceptance Tests → Performance Tests → Security Scan → 
→ Manual Approval → Production Deploy → Smoke Tests
```

---

## 2. Deep Dive

### Test Categories

#### Unit Tests
- Test individual functions/methods in isolation
- Use mocks/stubs for external dependencies
- Fast (milliseconds per test)
- High coverage target (80%+)
- **AWS implementation:** CodeBuild with JUnit/pytest/Jest/Mocha

#### Integration Tests
- Test multiple components together
- May use real databases, APIs, queues
- Slower than unit tests
- **AWS implementation:** CodeBuild in VPC, connecting to RDS/ElastiCache

#### End-to-End (E2E) Tests
- Test complete user workflows from UI to backend
- Uses real or staging environment
- Slowest category
- **AWS implementation:** CodeBuild running Selenium/Playwright/Cypress against staging

#### Load/Performance Tests
- Test system behavior under load
- Verify response times, throughput, error rates
- **AWS implementation:** CodeBuild running Apache JMeter, Gatling, or AWS Distributed Load Testing solution

#### Security Tests (SAST/DAST)
- **SAST (Static Application Security Testing):** Analyzes source code for vulnerabilities
  - Tools: Bandit (Python), SonarQube, Semgrep, Checkmarx
- **DAST (Dynamic Application Security Testing):** Tests running application for vulnerabilities
  - Tools: OWASP ZAP, Burp Suite
- **SCA (Software Composition Analysis):** Checks dependency vulnerabilities
  - Tools: Snyk, OWASP Dependency-Check, npm audit

#### Infrastructure Tests
- Test CloudFormation templates for syntax and compliance
- **Tools:** cfn-lint, cfn-nag, AWS CloudFormation Guard (cfn-guard)

### Test Automation in CodeBuild

```yaml
# buildspec.yml - comprehensive testing
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.11
      nodejs: 18
    commands:
      - pip install pytest pytest-cov bandit safety
      - npm install -g snyk @axe-core/cli

  pre_build:
    commands:
      # SAST - Security scanning
      - echo "Running SAST scan with Bandit..."
      - bandit -r src/ -f json -o bandit-report.json || true
      # Dependency vulnerability check
      - echo "Checking dependencies for CVEs..."
      - safety check --json > safety-report.json || true
      # Lint
      - python -m flake8 src/ --output-file flake8-report.txt || true

  build:
    commands:
      # Unit tests with coverage
      - echo "Running unit tests..."
      - pytest tests/unit/ 
          --junitxml=unit-test-results.xml 
          --cov=src 
          --cov-report=xml:coverage.xml 
          --cov-fail-under=80
      
      # Integration tests (requires VPC/database)
      - echo "Running integration tests..."
      - pytest tests/integration/ 
          --junitxml=integration-test-results.xml
      
      # Build the application
      - python setup.py sdist bdist_wheel

  post_build:
    commands:
      # Upload test reports
      - aws s3 cp unit-test-results.xml s3://test-reports-bucket/$(date +%Y-%m-%d)/
      - aws s3 cp coverage.xml s3://test-reports-bucket/$(date +%Y-%m-%d)/

reports:
  UnitTestReport:
    files:
      - unit-test-results.xml
    file-format: JUNITXML
  IntegrationTestReport:
    files:
      - integration-test-results.xml
    file-format: JUNITXML
  CoverageReport:
    files:
      - coverage.xml
    file-format: COBERTURAXML

artifacts:
  files:
    - dist/*.whl
    - bandit-report.json
    - safety-report.json
```

### Test Reporting in CodeBuild

CodeBuild has native support for test reports:
- Reports tab in CodeBuild console
- Pass/fail status per test
- Coverage visualization
- Trend over builds
- Fail build if coverage below threshold

Supported formats:
- JUnit XML (Java, Python, .NET)
- Cucumber JSON
- TestNG XML
- Visual Studio TRX
- Cobertura XML / Clover XML / LCOV (coverage)

### AWS Device Farm for Mobile Testing

AWS Device Farm allows running automated tests on real physical iOS and Android devices:

```
CodePipeline
  └── Test Stage
        └── Device Farm Action
              ├── Upload APK/IPA
              ├── Run Appium/XCUITest/Espresso tests
              ├── On 10 different devices
              └── Report results back to CodePipeline
```

**DeviceFarm in CodePipeline:**
```yaml
- Name: MobileTests
  ActionTypeId:
    Category: Test
    Owner: AWS
    Provider: DeviceFarm
    Version: '1'
  Configuration:
    RecordAppPerformanceData: 'true'
    AppType: iOS
    ProjectId: your-device-farm-project-id
    App: myapp.ipa
    RadioBluetoothEnabled: 'true'
    RecordVideo: 'true'
    TestType: APPIUM_NODE
    Test: tests.zip
  InputArtifacts:
    - Name: BuildOutput
```

### Infrastructure Testing

#### CloudFormation Linting and Security Scanning

```bash
# cfn-lint: syntax and best practice checks
pip install cfn-lint
cfn-lint template.yaml

# cfn-nag: security scanning
gem install cfn-nag
cfn_nag_scan --input-path template.yaml

# cfn-guard: policy-as-code rules
# Example: ensure all S3 buckets have encryption
```

```
# cfn-guard rule example
rule s3_bucket_encrypted {
  AWS::S3::Bucket {
    Properties {
      BucketEncryption exists
    }
  }
}
```

#### CDK Testing

```python
# CDK unit test with assertions
from aws_cdk import App, assertions
from my_stack import MyStack

def test_lambda_created():
    app = App()
    stack = MyStack(app, "TestStack")
    template = assertions.Template.from_stack(stack)
    
    template.has_resource_properties("AWS::Lambda::Function", {
        "Runtime": "python3.11",
        "MemorySize": 256
    })
    
    template.resource_count_is("AWS::SQS::Queue", 2)
```

### Contract Testing

For microservices, contract testing verifies that services communicate correctly:
- **Provider contracts:** What the service provides (API response format)
- **Consumer contracts:** What the consuming service expects
- **Tool:** Pact framework

```
Service A (Consumer) <--> [Contract] <--> Service B (Provider)
                               |
                          CodeBuild runs Pact tests
                          to verify contract is met
```

### Shift-Left Testing

"Shift left" means moving testing earlier in the development cycle:
```
Traditional: Code → Build → Test → Deploy → Monitor
Shift Left:  Code + Test → Build → Test → Deploy → Monitor
             ^
             Developers run tests locally, pre-commit hooks,
             pull request validation
```

**AWS implementation of shift-left:**
- Pre-commit hooks (local): `eslint`, `black`, `cfn-lint`
- Pull request validation: CodeBuild build triggered on PR (V2 pipeline)
- Branch policies: Block merge if build fails

---

## 3. Configuration & Code Examples

### Parallel Testing Strategy in CodePipeline

```yaml
# Run unit tests and security scan in parallel, then integration tests
- Name: Test
  Actions:
    - Name: UnitTests
      ActionTypeId:
        Category: Build
        Owner: AWS
        Provider: CodeBuild
        Version: '1'
      Configuration:
        ProjectName: UnitTestProject
      InputArtifacts:
        - Name: SourceOutput
      RunOrder: 1  # Parallel with SecurityScan
    
    - Name: SecurityScan
      ActionTypeId:
        Category: Build
        Owner: AWS
        Provider: CodeBuild
        Version: '1'
      Configuration:
        ProjectName: SecurityScanProject
      InputArtifacts:
        - Name: SourceOutput
      RunOrder: 1  # Parallel with UnitTests
    
    - Name: IntegrationTests
      ActionTypeId:
        Category: Build
        Owner: AWS
        Provider: CodeBuild
        Version: '1'
      Configuration:
        ProjectName: IntegrationTestProject
      InputArtifacts:
        - Name: BuildOutput  # Needs build artifact, so runs after
      RunOrder: 2  # After RunOrder 1 completes
```

### Load Testing with CodeBuild + JMeter

```yaml
# buildspec-loadtest.yml
version: 0.2

env:
  variables:
    TARGET_URL: https://staging.myapp.com
    THREADS: "100"
    RAMP_UP: "30"
    DURATION: "300"

phases:
  install:
    commands:
      - wget -q https://downloads.apache.org/jmeter/binaries/apache-jmeter-5.6.2.tgz
      - tar -xzf apache-jmeter-5.6.2.tgz

  build:
    commands:
      - apache-jmeter-5.6.2/bin/jmeter -n
          -t tests/load/load-test.jmx
          -l results/load-test-results.jtl
          -e -o results/html-report
          -JTARGET_URL=$TARGET_URL
          -JTHREADS=$THREADS
          -JRAMP_UP=$RAMP_UP
          -JDURATION=$DURATION
      - |
        # Check results: fail if error rate > 5%
        ERROR_RATE=$(cat results/load-test-results.jtl | awk -F, 'NR>1 {errors+=$8; total++} END {printf "%.2f", errors/total*100}')
        echo "Error rate: $ERROR_RATE%"
        if (( $(echo "$ERROR_RATE > 5" | bc -l) )); then
          echo "Error rate exceeds 5% threshold!"
          exit 1
        fi

artifacts:
  files:
    - results/html-report/**/*
  base-directory: '.'
```

### Security Scanning with CodeBuild

```yaml
# buildspec-security.yml
version: 0.2

phases:
  install:
    commands:
      - pip install bandit safety
      - npm install -g snyk

  build:
    commands:
      # SAST
      - bandit -r src/ -ll -f json -o reports/bandit.json
      
      # Dependency scan
      - safety check --json > reports/safety.json
      
      # Snyk scan
      - snyk test --json > reports/snyk.json || true
      
      # Secret detection
      - git secrets --scan
      
      # Container scan (if Dockerfile exists)
      - |
        if [ -f Dockerfile ]; then
          docker build -t scan-target .
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock 
            aquasec/trivy image scan-target --format json > reports/trivy.json
        fi
      
      # Check for critical vulnerabilities
      - |
        CRITICAL=$(cat reports/bandit.json | python3 -c "
        import json, sys
        data = json.load(sys.stdin)
        critical = [r for r in data.get('results', []) if r.get('issue_severity') == 'HIGH']
        print(len(critical))
        ")
        if [ "$CRITICAL" -gt "0" ]; then
          echo "Found $CRITICAL critical security issues!"
          exit 1
        fi

artifacts:
  files:
    - reports/**/*
```

---

## 4. DevOps Use Cases

### Use Case 1: Test Pyramid Implementation

```
Commit to feature branch:
  → Pre-commit hook: linting (local, 1 sec)
  
PR to main:
  → V2 Pipeline triggered on PR
  → CodeBuild: unit tests + SAST (2-3 min)
  → Blocks merge if tests fail

Merge to main:
  → Full pipeline triggered
  → CodeBuild: unit tests (2 min) [parallel]
  → CodeBuild: security scan (3 min) [parallel]
  → Build + Docker push
  → Deploy to staging
  → CodeBuild: integration tests (10 min)
  → CodeBuild: E2E tests (20 min)
  → Performance tests (optional, nightly)
  → Manual approval
  → Production deploy
```

### Use Case 2: Automated Security Gate
```
Every pull request:
  → CodeBuild runs Snyk dependency scan
  → CodeBuild runs Semgrep SAST
  → Lambda posts scan results to PR comment
  → If critical CVE found → fail build → block merge
  → Security team reviews medium CVEs weekly
```

### Use Case 3: Infrastructure as Code Testing
```
CloudFormation template committed:
  → CodeBuild:
    1. cfn-lint (syntax)
    2. cfn-nag (security rules)
    3. cfn-guard (custom policy rules)
    4. Deploy to test account (integration test)
    5. Run Taskcat (CFN scenario testing)
    6. Destroy test deployment
  → If all pass → proceed to deployment pipeline
```

---

## 5. Integration Points

| Service | Testing Role |
|---------|-------------|
| **CodeBuild** | Runs all test types; produces test reports |
| **CodePipeline** | Orchestrates test stages; gates deployment on test results |
| **Device Farm** | Mobile device testing |
| **CodeGuru Reviewer** | ML-based code quality review on PRs |
| **CodeGuru Profiler** | Runtime performance analysis |
| **Inspector** | Container/Lambda vulnerability scanning |
| **CloudWatch** | Monitor test metrics, alarm on failures |
| **S3** | Store test reports and artifacts |
| **Lambda** | Custom test actions, post results to PRs |

---

## 6. Exam Traps & Tips

### Trap 1: CodeBuild Reports vs. Build Failure
- Test reports can be created even if tests fail (they record failures)
- The build itself fails only if the test commands return non-zero exit code
- A report showing 50% failures doesn't automatically fail the build — the test runner's exit code does

### Trap 2: Security Scan Placement
- SAST should run **before** building (faster to fail)
- DAST requires a **running application** (staging environment)
- Container scanning should happen **after image is built** but before deployment

### Trap 3: Test Environment Access
- Integration tests often need database/cache access → CodeBuild must run in VPC
- Don't forget NAT Gateway for internet access when in VPC
- Use separate test databases (never test against production data)

### Trap 4: Test Isolation vs. Shared Resources
- Unit tests: should be isolated (no shared state, use mocks)
- Integration tests: may use shared resources but should clean up after themselves
- E2E tests: use dedicated test environment, never shared with others

### Tip: Fail Fast Principle
- Run cheapest/fastest tests first
- Don't waste time on integration tests if unit tests fail
- Use CodePipeline stage ordering: unit tests → build → integration tests

---

## 7. Practice Questions

**Q1.** A development team wants to ensure that CodeBuild builds fail when code coverage drops below 80%. What is the MOST direct approach?

A) Create a Lambda function that reads the coverage report and stops the pipeline  
B) Configure the test command in buildspec.yml with a coverage threshold flag (e.g., `pytest --cov-fail-under=80`)  
C) Set a CloudWatch Alarm on the CodeBuild test coverage metric  
D) Enable CodeGuru Reviewer to enforce coverage requirements

**Answer: B**  
*Explanation:* Most test runners (pytest, Jest, JaCoCo) have native flags to fail the process with a non-zero exit code when coverage drops below a specified threshold. In pytest: `--cov-fail-under=80`. When the command exits non-zero, CodeBuild marks the build as failed, stopping the pipeline. This is the simplest, most direct approach.

---

**Q2.** A team wants to run load tests as part of their pipeline but only after a successful deployment to the staging environment. How should this be structured in CodePipeline?

A) Add load tests to the Build stage alongside unit tests  
B) Create a separate Test stage after the staging deployment stage, with CodeBuild running load tests  
C) Use a Lambda function that triggers JMeter directly from the deploy stage  
D) Schedule load tests with CloudWatch Events to run nightly

**Answer: B**  
*Explanation:* Load tests require a running application, so they must run AFTER deployment to staging. Creating a dedicated Test stage after the staging Deploy stage in CodePipeline is the correct approach. The Test stage runs CodeBuild with JMeter/Gatling pointed at the staging URL. This gates the production deployment on passing load tests.

---

**Q3.** A security team requires that all Docker images be scanned for CVEs before being deployed to ECS. Which combination of services enables automated scanning in the CI/CD pipeline?

A) Amazon Inspector + CodePipeline manual approval action  
B) CodeBuild with Trivy/Snyk container scanning after docker build, failing the build on critical CVEs  
C) ECR image scanning enabled, with CodePipeline checking scan results via Lambda before deploying  
D) AWS Security Hub integrated with CodePipeline via EventBridge

**Answer: C (or B)**  
*Explanation:* Both B and C are valid. ECR has built-in enhanced scanning (powered by Inspector) that automatically scans images on push. A Lambda invoke action in CodePipeline can query the ECR scan results and fail the pipeline if critical vulnerabilities are found. Option B (CodeBuild with Trivy) also works but adds tool management overhead. The exam tends to prefer native AWS services, so C is the better answer.

---

**Q4.** A mobile app team wants to run automated Appium tests against real iOS and Android devices as part of their CodePipeline. Which AWS service provides this capability?

A) CodeBuild with Android emulators  
B) AWS Device Farm with a CodePipeline Test stage action  
C) Lambda with headless browser testing  
D) CloudWatch Synthetics canaries

**Answer: B**  
*Explanation:* AWS Device Farm allows running automated tests on real physical iOS and Android devices. It has native integration with CodePipeline as a Test stage action provider. You upload the app and test scripts, Device Farm runs them on the configured device pool, and reports results back to CodePipeline.

---

**Q5.** A team wants every pull request to the `main` branch to automatically trigger tests and block merging if tests fail. They use GitHub as their source control. What combination enables this?

A) CodeCommit approval rule templates configured to require passing tests  
B) V2 CodePipeline with CodeConnections (GitHub), PullRequest trigger configuration, and CodeBuild test project  
C) A scheduled Lambda that polls GitHub for open PRs and triggers CodeBuild  
D) GitHub Actions workflows that call AWS CodeBuild via API

**Answer: B**  
*Explanation:* V2 CodePipeline with CodeConnections supports pull request triggers. When a PR is opened or updated, the pipeline runs the test stage. If tests fail, the pipeline fails. You can configure GitHub branch protection rules to require the CodePipeline check to pass before merging.

---

## 8. Summary / Key Operational Rules

### Test Stage Ordering in CI/CD Pipeline
```
1. Unit Tests (fastest, runs on every commit)
2. SAST/Security Scan (static analysis, runs on every commit)
3. Build & Package
4. Infrastructure Lint/Scan (cfn-lint, cfn-nag)
5. Deploy to Staging
6. Integration Tests (against staging environment)
7. E2E Tests (full workflow tests)
8. Performance/Load Tests (before production)
9. Manual Approval (if required)
10. Deploy to Production
11. Smoke Tests (post-deployment validation)
```

### Testing Tools Reference

| Test Type | Tools | AWS Integration |
|-----------|-------|----------------|
| Unit | pytest, JUnit, Jest | CodeBuild |
| Integration | pytest, TestNG | CodeBuild in VPC |
| E2E | Cypress, Playwright, Selenium | CodeBuild |
| Load | JMeter, Gatling, k6 | CodeBuild |
| SAST | Bandit, SonarQube, Semgrep | CodeBuild |
| DAST | OWASP ZAP | CodeBuild against staging |
| Container Scan | Trivy, Snyk, ECR Enhanced | CodeBuild or ECR |
| IaC Scan | cfn-lint, cfn-nag, cfn-guard | CodeBuild |
| Mobile | Appium, Espresso, XCUITest | Device Farm |
| Code Review | CodeGuru Reviewer | PR integration |

### Must-Remember Facts
- Shift-left = test earlier in development cycle
- V2 pipelines + CodeConnections = PR-triggered test runs
- CodeBuild has native test report support (JUnit, Cucumber, Cobertura, etc.)
- DAST requires a running application (run after staging deploy)
- SAST runs on source code (run before build for faster feedback)
- Device Farm = real iOS/Android devices for mobile testing
- `--cov-fail-under` flag = fail build on coverage threshold
