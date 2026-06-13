# 02 - AWS CodeBuild and buildspec.yml

## 1. Overview

AWS CodeBuild is a **fully managed continuous integration service** that compiles source code, runs tests, and produces deployable software artifacts. You don't manage build servers — CodeBuild spins up containers, runs your build, and tears them down.

**Where it fits in the DevOps lifecycle:**
```
[Source: CodeCommit/GitHub/S3]
        |
        v
  [CodeBuild]  <-- Compiles, tests, packages, scans
        |
        v
  [Artifacts: S3 / ECR / CodeArtifact]
        |
        v
  [CodeDeploy / ECS / Lambda]
```

**Key exam facts:**
- Pay per build minute (no idle cost)
- Supports Docker-based build environments
- buildspec.yml defines the entire build process
- Can run inside a VPC for accessing private resources
- Supports caching (S3 or local) to speed up builds

---

## 2. Deep Dive

### Build Environments

CodeBuild uses **Docker images** as build environments:

| Type | Description |
|------|-------------|
| AWS Managed images | Pre-built images (Amazon Linux, Ubuntu, Windows) with common runtimes |
| Custom images | Your own Docker image from ECR or Docker Hub |
| ARM images | For ARM64 architecture builds |

**Compute types:**
- `BUILD_GENERAL1_SMALL` — 3 GB RAM, 2 vCPUs
- `BUILD_GENERAL1_MEDIUM` — 7 GB RAM, 4 vCPUs
- `BUILD_GENERAL1_LARGE` — 15 GB RAM, 8 vCPUs
- `BUILD_GENERAL1_2XLARGE` — 145 GB RAM, 72 vCPUs (for large builds)

### Build Project Configuration

```
Build Project
├── Source: CodeCommit / GitHub / Bitbucket / S3 / GitHub Enterprise
├── Environment: Docker image + compute type + env vars
├── Buildspec: buildspec.yml or inline commands
├── Artifacts: S3 bucket (zip, unzipped, or none)
├── Cache: S3 or local cache
├── Service Role: IAM role CodeBuild assumes
├── VPC: Optional VPC/subnet/SG for private access
└── Logs: CloudWatch Logs / S3
```

### buildspec.yml — Complete Structure

```yaml
version: 0.2

# Optional: run-as sets the Linux user for build commands
run-as: Linux-user-name

# Environment variables
env:
  variables:
    # Plaintext variables
    JAVA_HOME: "/usr/lib/jvm/java-8-openjdk-amd64"
    APP_ENV: "production"
  parameter-store:
    # SSM Parameter Store (SecureString or String)
    DB_PASSWORD: /myapp/prod/db-password
    API_KEY: /myapp/prod/api-key
  secrets-manager:
    # AWS Secrets Manager
    GITHUB_TOKEN: arn:aws:secretsmanager:us-east-1:123456789012:secret:github-token:token
  exported-variables:
    # Variables exported to downstream pipeline stages
    - IMAGE_TAG
    - ARTIFACT_VERSION

# Proxy settings (if build runs behind a proxy)
proxy:
  upload-artifacts: yes
  logs: yes

# Build phases
phases:
  install:
    runtime-versions:
      java: corretto11
      nodejs: 18
      python: 3.11
      docker: 20
    commands:
      - echo Installing dependencies...
      - pip install -r requirements.txt
      - npm install -g aws-cdk
    finally:
      # Always runs, even if install phase fails
      - echo Install phase complete

  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - REPOSITORY_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
    finally:
      - echo Pre-build phase complete

  build:
    commands:
      - echo Build started on `date`
      - echo Building the Docker image...
      - docker build -t $REPOSITORY_URI:latest .
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG
      - mvn package -DskipTests
    finally:
      - echo Build phase complete

  post_build:
    commands:
      - echo Build completed on `date`
      - echo Pushing the Docker images...
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - echo Writing image definitions file...
      - printf '[{"name":"container-name","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json
    finally:
      - echo Post-build phase complete

# Artifacts to upload to S3
artifacts:
  files:
    - target/*.jar
    - imagedefinitions.json
    - appspec.yml
    - scripts/**/*
  name: MyApplicationBuild
  discard-paths: no
  base-directory: target
  # Secondary artifacts
  secondary-artifacts:
    artifact1:
      files:
        - target/MyApp.jar
      name: AppJar
    artifact2:
      files:
        - imagedefinitions.json
      name: ImageDefs

# Cache configuration
cache:
  paths:
    - '/root/.m2/**/*'        # Maven cache
    - '/root/.npm/**/*'       # npm cache
    - 'node_modules/**/*'    # node_modules
```

### Phase Execution Order and Failure Behavior

```
install --> pre_build --> build --> post_build
    |             |          |            |
  finally      finally    finally      finally
```

- `finally` blocks run **regardless** of phase success/failure
- If `install` fails → `pre_build`, `build`, `post_build` are **SKIPPED** (but their `finally` blocks run)
- If `build` fails → `post_build` is **SKIPPED** (but `post_build.finally` runs)
- **Artifacts are still uploaded** even if build fails (configurable)

> **Exam trap:** The `finally` block of each phase runs even if that phase's `commands` fail. But phases after a failed phase do NOT run (except `finally` blocks).

### Environment Variables

CodeBuild injects several built-in environment variables:

| Variable | Description |
|----------|-------------|
| `AWS_DEFAULT_REGION` | Region of the build |
| `AWS_ACCOUNT_ID` | Account ID |
| `CODEBUILD_BUILD_ID` | Build ID (project-name:unique-id) |
| `CODEBUILD_BUILD_NUMBER` | Incremental build number |
| `CODEBUILD_RESOLVED_SOURCE_VERSION` | Git commit hash |
| `CODEBUILD_SOURCE_REPO_URL` | Source repository URL |
| `CODEBUILD_SOURCE_VERSION` | Branch name / tag |
| `CODEBUILD_SRC_DIR` | Path to source code |
| `CODEBUILD_START_TIME` | Build start time (epoch) |
| `CODEBUILD_WEBHOOK_EVENT` | Webhook event type |
| `CODEBUILD_WEBHOOK_TRIGGER` | Branch/tag that triggered |

### Reports (Test Results)

```yaml
reports:
  UnitTestReport:
    files:
      - '**/*'
    base-directory: target/surefire-reports
    file-format: JUNITXML
  CodeCoverageReport:
    files:
      - coverage/cobertura-coverage.xml
    base-directory: coverage
    file-format: COBERTURAXML
```

Supported report formats: JUnit XML, Cucumber JSON, TestNG XML, Visual Studio TRX, Cobertura XML, Clover XML, LCOV

### VPC Integration

CodeBuild can run inside your VPC to access:
- RDS databases (integration tests)
- ElastiCache (test dependencies)
- Internal APIs
- Private CodeArtifact endpoints

```yaml
# CloudFormation VPC config for CodeBuild
VpcConfig:
  VpcId: !Ref MyVPC
  Subnets:
    - !Ref PrivateSubnet1
    - !Ref PrivateSubnet2
  SecurityGroupIds:
    - !Ref BuildSecurityGroup
```

> **Exam trap:** When CodeBuild runs in a VPC, it loses default internet access. You need a NAT Gateway for outbound internet access (to pull packages, push to ECR public, etc.).

### Caching Strategies

| Cache Type | Description | Best For |
|------------|-------------|----------|
| Local cache | Stored on build instance | Same build environment reuse |
| S3 cache | Stored in S3, shared across builds | Cross-build dependency caching |
| No cache | Fresh environment each time | Maximum reproducibility |

```yaml
cache:
  type: LOCAL
  modes:
    - LOCAL_SOURCE_CACHE       # Source code
    - LOCAL_DOCKER_LAYER_CACHE # Docker layers
    - LOCAL_CUSTOM_CACHE       # Custom paths from buildspec
```

### Privileged Mode

Required for:
- Building Docker images (docker build, docker push)
- Running Docker-in-Docker

```yaml
# In build project configuration
Environment:
  PrivilegedMode: true
```

> **Exam trap:** You must enable `PrivilegedMode: true` to build Docker images. Without it, Docker commands fail.

### Concurrent Builds and Batch Builds

**Concurrent builds:** CodeBuild can run multiple builds simultaneously (limited by service quotas per account)

**Batch builds** (for running multiple builds from one trigger):
```yaml
# Batch build types:
# 1. Build Fan-out: Run multiple builds in parallel with different configs
# 2. Build Graph: Builds with dependencies (A must complete before B)
# 3. Build List: Run builds sequentially
```

---

## 3. Configuration & Code Examples

### Complete buildspec.yml for Java/Maven + Docker

```yaml
version: 0.2

env:
  variables:
    IMAGE_REPO_NAME: my-application
  parameter-store:
    SONAR_TOKEN: /build/sonar-token
  exported-variables:
    - IMAGE_TAG

phases:
  install:
    runtime-versions:
      java: corretto11
    commands:
      - echo Installing SonarScanner...
      - wget -q https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.8.0.2856-linux.zip
      - unzip -q sonar-scanner-cli-4.8.0.2856-linux.zip

  pre_build:
    commands:
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - ECR_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_URI

  build:
    commands:
      - mvn clean package -DskipTests
      - ./sonar-scanner-4.8.0.2856-linux/bin/sonar-scanner
          -Dsonar.projectKey=my-application
          -Dsonar.sources=src/main
          -Dsonar.host.url=https://sonarcloud.io
          -Dsonar.login=$SONAR_TOKEN
      - docker build -t $ECR_URI:$IMAGE_TAG .
      - docker build -t $ECR_URI:latest .

  post_build:
    commands:
      - docker push $ECR_URI:$IMAGE_TAG
      - docker push $ECR_URI:latest
      - printf '[{"name":"my-app","imageUri":"%s"}]' $ECR_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
    - appspec.yml
    - taskdef.json

cache:
  paths:
    - '/root/.m2/**/*'
```

### CloudFormation: CodeBuild Project

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CodeBuildServiceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: codebuild.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AWSCodeBuildDeveloperAccess
      Policies:
        - PolicyName: CodeBuildPolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                Resource: '*'
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                  - s3:GetBucketVersioning
                Resource:
                  - !Sub 'arn:aws:s3:::${ArtifactBucket}/*'
              - Effect: Allow
                Action:
                  - ecr:GetAuthorizationToken
                  - ecr:BatchCheckLayerAvailability
                  - ecr:GetDownloadUrlForLayer
                  - ecr:BatchGetImage
                  - ecr:InitiateLayerUpload
                  - ecr:UploadLayerPart
                  - ecr:CompleteLayerUpload
                  - ecr:PutImage
                Resource: '*'
              - Effect: Allow
                Action:
                  - ssm:GetParameter
                  - ssm:GetParameters
                Resource: 'arn:aws:ssm:*:*:parameter/build/*'

  MyBuildProject:
    Type: AWS::CodeBuild::Project
    Properties:
      Name: MyApplicationBuild
      ServiceRole: !GetAtt CodeBuildServiceRole.Arn
      Artifacts:
        Type: CODEPIPELINE
      Environment:
        Type: LINUX_CONTAINER
        ComputeType: BUILD_GENERAL1_MEDIUM
        Image: aws/codebuild/standard:6.0
        PrivilegedMode: true
        EnvironmentVariables:
          - Name: AWS_ACCOUNT_ID
            Value: !Ref AWS::AccountId
          - Name: IMAGE_REPO_NAME
            Value: my-application
      Source:
        Type: CODEPIPELINE
        BuildSpec: buildspec.yml
      Cache:
        Type: LOCAL
        Modes:
          - LOCAL_DOCKER_LAYER_CACHE
          - LOCAL_SOURCE_CACHE
      VpcConfig:
        VpcId: !Ref MyVPC
        Subnets:
          - !Ref PrivateSubnet1
        SecurityGroupIds:
          - !Ref BuildSG
      LogsConfig:
        CloudWatchLogs:
          Status: ENABLED
          GroupName: /codebuild/my-application
          StreamName: build-log
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Stage Build Pipeline
```
Source (CodeCommit)
    |
    v
Unit Tests (CodeBuild - fast, no VPC)
    |
    v
Build & Package (CodeBuild - Docker build + push to ECR)
    |
    v
Integration Tests (CodeBuild - VPC, hits RDS)
    |
    v
Security Scan (CodeBuild - runs Trivy/Snyk)
    |
    v
Deploy Stage
```

### Use Case 2: Build Badge
- Enable build badges in project settings
- Embed in README: shows current build status (passing/failing)
- URL format: `https://codebuild.us-east-1.amazonaws.com/badges?uuid=...`

### Use Case 3: Semantic Versioning in Build
```bash
# In buildspec.yml pre_build phase
VERSION=$(cat version.txt)
BUILD_NUMBER=$CODEBUILD_BUILD_NUMBER
FULL_VERSION="${VERSION}.${BUILD_NUMBER}"
echo "Building version: $FULL_VERSION"
```

### Use Case 4: Parallel Test Execution with Batch Builds
```json
{
  "buildBatchConfig": {
    "serviceRole": "arn:aws:iam::123456789012:role/BatchBuildRole",
    "batchReportMode": "REPORT_AGGREGATED_BATCH"
  }
}
```

```yaml
# buildspec.yml with batch builds
batch:
  fast-fail: false
  build-list:
    - identifier: unit-tests
      env:
        variables:
          TEST_SUITE: unit
    - identifier: integration-tests
      env:
        variables:
          TEST_SUITE: integration
    - identifier: e2e-tests
      env:
        variables:
          TEST_SUITE: e2e
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodePipeline** | Build stage provider; receives source artifact, produces output artifact |
| **CodeCommit/GitHub** | Source for builds; webhooks trigger builds |
| **ECR** | Push/pull Docker images; CodeBuild role needs ECR permissions |
| **S3** | Source input, artifact output, cache storage |
| **SSM Parameter Store** | Inject secrets/config via `parameter-store` in buildspec env |
| **Secrets Manager** | Inject secrets via `secrets-manager` in buildspec env |
| **CloudWatch Logs** | Build logs automatically streamed |
| **CloudWatch Metrics** | Build duration, success/failure metrics |
| **IAM** | CodeBuild service role for all AWS API calls during build |
| **VPC** | Private network access during builds |
| **CodeArtifact** | Pull packages from internal artifact repository |
| **CodeGuru Reviewer** | Security scanning during build |

---

## 6. Exam Traps & Tips

### Trap 1: Privileged Mode for Docker
- Must set `PrivilegedMode: true` to run `docker build` inside CodeBuild
- Without it: `Cannot connect to the Docker daemon` error

### Trap 2: VPC + Internet Access
- CodeBuild in VPC has **no internet by default**
- Need NAT Gateway in VPC for outbound internet (pulling packages, pushing to ECR public)
- Private ECR endpoints bypass this issue for ECR operations

### Trap 3: Phase Failure vs Skip
- If `build` phase fails, `post_build` is **skipped**
- `post_build.finally` still runs
- This matters if your artifact generation (imagedefinitions.json, etc.) is in `post_build` — move critical post-build steps to `build` if they must run

### Trap 4: Exported Variables
- Variables declared in `exported-variables` are only available to **downstream CodePipeline stages**
- They are NOT available in other phases within the same buildspec
- Must be set in `pre_build` or `build` phase commands first, then exported

### Trap 5: SSM vs Secrets Manager Access
- SSM Parameter Store: requires `ssm:GetParameter` or `ssm:GetParameters` in service role
- Secrets Manager: requires `secretsmanager:GetSecretValue` in service role
- The buildspec `env.parameter-store` key ONLY works for SSM Parameter Store
- Use `env.secrets-manager` for Secrets Manager

### Trap 6: Artifacts Upload on Build Failure
- By default, artifacts ARE uploaded even if the build fails
- Set `overrideArtifactName: false` and check `encryptionDisabled` settings

### Trap 7: Build Timeouts
- Default timeout: 60 minutes
- Maximum timeout: 480 minutes (8 hours)
- `QUEUED` timeout: 480 minutes maximum (how long a build waits before starting)

### Tip: Cost Optimization
- Use `LOCAL_DOCKER_LAYER_CACHE` to speed up Docker builds
- Use `LOCAL_SOURCE_CACHE` to skip re-downloading source for rebuilds
- Cache Maven/npm dependencies in S3 for cross-build sharing

---

## 7. Practice Questions

**Q1.** A CodeBuild project builds a Docker image and pushes it to Amazon ECR. The build consistently fails with "Cannot connect to the Docker daemon at unix:///var/run/docker.sock." What is the cause?

A) The CodeBuild service role lacks ECR permissions  
B) The Docker image specified in the environment doesn't include Docker  
C) `PrivilegedMode` is not enabled on the build environment  
D) The build is running in a VPC without a NAT Gateway

**Answer: C**  
*Explanation:* Docker builds require `PrivilegedMode: true` to be enabled in the CodeBuild project's environment configuration. Without this, the Docker daemon is not accessible, causing exactly this error. ECR permissions and VPC configuration are separate issues that would produce different errors.

---

**Q2.** A buildspec.yml defines a `post_build` phase that writes an `imagedefinitions.json` file needed by the CodePipeline deploy stage. The `build` phase sometimes fails during compilation. What happens to the artifact?

A) `post_build` runs and creates the artifact regardless of `build` failure  
B) `post_build` is skipped; the artifact is not created; the pipeline deploy stage fails  
C) `post_build.finally` runs and creates the artifact even when `build` fails  
D) CodeBuild retries the `build` phase before skipping `post_build`

**Answer: B**  
*Explanation:* When a phase fails, subsequent phases are skipped. If `build` fails, `post_build` does not run (only `post_build.finally` would run). Since `imagedefinitions.json` is created in `post_build` commands, it won't exist, causing the downstream deploy stage to fail. The fix is to generate `imagedefinitions.json` in the `build` phase or move it to `post_build.finally`.

---

**Q3.** A CodeBuild project runs inside a VPC for integration tests that access a private RDS instance. The build fails to download Maven dependencies from the internet. What is the most likely fix?

A) Add a VPC endpoint for Maven Central  
B) Configure a NAT Gateway in the VPC subnet used by CodeBuild  
C) Enable `PrivilegedMode` on the build environment  
D) Specify `proxy.upload-artifacts: yes` in buildspec.yml

**Answer: B**  
*Explanation:* When CodeBuild runs inside a VPC, it does not have internet access by default. A NAT Gateway (or NAT instance) in the VPC enables outbound internet access for the CodeBuild containers placed in private subnets. This allows downloading dependencies from Maven Central or npm registries.

---

**Q4.** A security requirement mandates that database credentials used during integration tests must NOT appear in the buildspec.yml file or CodeBuild environment variables in plaintext. What is the correct approach?

A) Store credentials in S3 and download them in the `install` phase  
B) Hard-code credentials in a `.env` file committed to the source repository  
C) Use `env.secrets-manager` in buildspec.yml to retrieve credentials from AWS Secrets Manager  
D) Use `env.variables` with base64-encoded credentials

**Answer: C**  
*Explanation:* The `env.secrets-manager` block in buildspec.yml allows CodeBuild to retrieve secrets from AWS Secrets Manager at build time. The credentials are injected as environment variables without ever appearing in the buildspec or build logs (they are masked). The CodeBuild service role needs `secretsmanager:GetSecretValue` permission for the secret ARN.

---

**Q5.** A DevOps team wants to run unit tests, integration tests, and security scans in parallel to reduce overall pipeline time. Which CodeBuild feature enables this?

A) Multiple build projects triggered sequentially by CodePipeline  
B) CodeBuild Batch Builds with a build-fan-out configuration  
C) Three separate CodePipeline parallel actions in the same stage  
D) CodeBuild concurrent builds with a shared buildspec

**Answer: C (or B)**  
*Explanation:* Both B and C are valid, but the question context matters. For CodePipeline, multiple parallel actions in the same stage run concurrently. For a single CodeBuild project, Batch Builds with fan-out configuration allows multiple builds to run in parallel from one trigger. In a CodePipeline context, configuring parallel actions (C) is the most common exam answer. Batch builds (B) work when all tests are triggered from a single CodeBuild project.

---

**Q6.** A DevOps engineer wants to make the Git commit hash available as an environment variable in the buildspec.yml so it can be used to tag Docker images. Which variable provides this?

A) `$CODEBUILD_BUILD_ID`  
B) `$CODEBUILD_SOURCE_VERSION`  
C) `$CODEBUILD_RESOLVED_SOURCE_VERSION`  
D) `$CODEBUILD_WEBHOOK_TRIGGER`

**Answer: C**  
*Explanation:* `CODEBUILD_RESOLVED_SOURCE_VERSION` contains the full Git commit hash (SHA) that triggered the build. `CODEBUILD_SOURCE_VERSION` contains the branch name or tag reference (e.g., `refs/heads/main`), which changes over time. Using the commit hash ensures Docker image tags are immutable and traceable to a specific code state.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- buildspec.yml phases: `install` → `pre_build` → `build` → `post_build`
- `finally` blocks run even if phase fails; subsequent phases are skipped on failure
- `PrivilegedMode: true` required for Docker builds
- CodeBuild in VPC = no internet; need NAT Gateway for outbound access
- `env.parameter-store` = SSM Parameter Store; `env.secrets-manager` = Secrets Manager
- `exported-variables` makes build outputs available to downstream CodePipeline stages
- `CODEBUILD_RESOLVED_SOURCE_VERSION` = full Git commit hash

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Need to build Docker images | Enable `PrivilegedMode: true` |
| Need to access private RDS in tests | Run CodeBuild in VPC + NAT Gateway |
| Need to inject secrets | Use `env.secrets-manager` (never plaintext) |
| Need to pass values to next pipeline stage | Use `exported-variables` |
| Need faster builds | Enable `LOCAL_DOCKER_LAYER_CACHE` + `LOCAL_SOURCE_CACHE` |
| Need parallel test execution | CodePipeline parallel actions OR Batch Builds fan-out |

### buildspec.yml Quick Reference
```
version: 0.2
env:
  variables: {}           # Plaintext
  parameter-store: {}     # SSM Parameter Store
  secrets-manager: {}     # Secrets Manager
  exported-variables: []  # Passed to downstream stages
phases:
  install: {commands, finally}
  pre_build: {commands, finally}
  build: {commands, finally}
  post_build: {commands, finally}
artifacts:
  files: []
  secondary-artifacts: {}
cache:
  paths: []
reports: {}
```
