# 58 - buildspec.yml and appspec.yml Reference Guide

## 1. Overview

`buildspec.yml` and `appspec.yml` are the two most critical configuration files for DOP-C02. `buildspec.yml` controls CodeBuild behavior; `appspec.yml` controls CodeDeploy behavior. Exam questions frequently reference specific sections, phases, hooks, and valid values — this reference covers every option you need to know.

---

## 2. buildspec.yml — Complete Reference

### File Location

```
Default location: root of source repository (buildspec.yml)
Override: CodeBuild project → "Build specifications" → inline or alternate file path
Use case: Different buildspecs for different pipeline stages from same repo
```

### Top-Level Structure

```yaml
version: 0.2          # Always 0.2 (0.1 is deprecated)

run-as: linux-user    # Optional: run all commands as this user

env:                  # Optional: environment variables
  ...

proxy:                # Optional: proxy settings for CodeBuild in VPC
  upload-artifacts: yes
  logs: yes

batch:                # Optional: batch build configuration
  ...

phases:               # Required: build phases
  ...

reports:              # Optional: test reports
  ...

artifacts:            # Optional: output artifacts
  ...

cache:                # Optional: build cache
  ...
```

### env Section

```yaml
env:
  # Plain text environment variables
  variables:
    MY_VAR: "value"
    ENVIRONMENT: "production"
  
  # Parameter Store references (fetched at build time)
  parameter-store:
    DB_HOST: /myapp/production/db-host
    DB_PORT: /myapp/production/db-port
  
  # Secrets Manager references (fetched at build time)
  secrets-manager:
    DB_PASSWORD: arn:aws:secretsmanager:us-east-1:123:secret:db-password
    # Or by name: DB_PASSWORD: my-secret:key-name
  
  # Export variables to subsequent CodePipeline stages
  exported-variables:
    - MY_VAR
    - IMAGE_TAG  # This value available to next pipeline action
  
  # Git credential helper (for CodeCommit)
  git-credential-helper: yes
```

### phases Section (Most Important)

```yaml
phases:
  install:
    # Runs during environment setup
    # Use: install build tools, dependencies
    runtime-versions:
      java: corretto17          # Specify runtime version
      python: 3.11
      nodejs: 18
      golang: 1.21
      ruby: 3.2
      php: 8.2
      dotnet: 7.0
      android: 33
    
    commands:
      - echo "Installing dependencies"
      - pip install -r requirements.txt
      - npm ci
    
    finally:
      # Always runs even if commands above fail
      - echo "Install phase complete"
  
  pre_build:
    # Runs before the build
    # Use: login to ECR, set environment-specific vars, pre-checks
    commands:
      - echo "Logging in to ECR"
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
    
    finally:
      - echo "Pre-build phase complete"
  
  build:
    # Main build phase
    # Use: compile, build Docker image, run unit tests
    commands:
      - echo "Building the Docker image"
      - docker build -t $ECR_REGISTRY/$IMAGE_REPO:$IMAGE_TAG .
      - docker tag $ECR_REGISTRY/$IMAGE_REPO:$IMAGE_TAG $ECR_REGISTRY/$IMAGE_REPO:latest
    
    finally:
      - echo "Build phase complete"
  
  post_build:
    # Runs after build phase
    # Use: push to ECR, generate artifacts, send notifications
    commands:
      - echo "Pushing Docker image to ECR"
      - docker push $ECR_REGISTRY/$IMAGE_REPO:$IMAGE_TAG
      - docker push $ECR_REGISTRY/$IMAGE_REPO:latest
      - printf '[{"name":"container-name","imageUri":"%s"}]' $ECR_REGISTRY/$IMAGE_REPO:$IMAGE_TAG > imagedefinitions.json
    
    finally:
      - echo "Post-build phase complete"
```

**Phase execution rules:**
```
If install fails:   → FAILED (pre_build, build, post_build skipped; finally blocks run)
If pre_build fails: → FAILED (build skipped; post_build still runs; finally blocks run)
If build fails:     → FAILED (post_build still runs; finally blocks run)
If post_build fails:→ FAILED

Key: post_build ALWAYS runs if build started (even if build failed)
Key: finally blocks always run within their phase
```

### Environment Variables Available During Build

```
CODEBUILD_BUILD_ID          → unique build ID
CODEBUILD_BUILD_NUMBER      → sequential build number
CODEBUILD_RESOLVED_SOURCE_VERSION → git commit SHA (use for image tagging)
CODEBUILD_SOURCE_REPO_URL   → source repository URL
CODEBUILD_BUILD_SUCCEEDING  → "1" if succeeding, "0" if failing
AWS_DEFAULT_REGION          → region where CodeBuild is running
AWS_ACCOUNT_ID              → AWS account ID
CODEBUILD_SRC_DIR           → working directory path
```

### artifacts Section

```yaml
artifacts:
  # Primary artifact
  files:
    - '**/*'          # All files recursively
    - target/*.jar    # Specific pattern
    - appspec.yml
    - scripts/**
  
  # Exclude files from artifact
  exclude-paths:
    - tests/**
    - docs/**
  
  # Don't include source directory prefix in artifact
  discard-paths: yes   # flatten: src/main/app.js → app.js
  
  # Name for artifact (used in secondary artifacts)
  name: MyArtifact
  
  # Override artifact settings from project
  override-artifact-name: true
  
  # Secondary artifacts (multiple outputs)
  secondary-artifacts:
    SecurityReports:
      files:
        - bandit-report.json
        - safety-report.json
      discard-paths: yes
    
    DockerCompose:
      files:
        - docker-compose.yml
        - .env.template
```

### cache Section

```yaml
cache:
  paths:
    # Cache node_modules between builds
    - node_modules/**/*
    - /root/.m2/**/*        # Maven cache
    - /root/.gradle/**/*    # Gradle cache
    - /root/.pip/**/*       # Python pip cache
    - ~/.npm/**/*           # npm cache
```

### reports Section

```yaml
reports:
  # Report group for test results
  UnitTestReport:
    files:
      - test-results/junit.xml
    file-format: JUNITXML      # JUNITXML | CUCUMBERJSON | VISUALSTUDIOTRX | TESTNGXML | CLOVERXML
    discard-paths: yes
  
  CodeCoverageReport:
    files:
      - coverage/clover.xml
    file-format: CLOVERXML
```

### Full Example: Java Spring Boot Pipeline

```yaml
version: 0.2

env:
  parameter-store:
    SONAR_HOST: /build/sonar-host
  secrets-manager:
    SONAR_TOKEN: sonar-credentials:token
  exported-variables:
    - IMAGE_TAG

phases:
  install:
    runtime-versions:
      java: corretto17
    commands:
      - echo "Installing tools"
      - pip install awscli --upgrade

  pre_build:
    commands:
      - echo "Pre-build phase"
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}
      - ECR_REGISTRY=123456789012.dkr.ecr.us-east-1.amazonaws.com
      - aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $ECR_REGISTRY

  build:
    commands:
      - echo "Building"
      - mvn clean package -DskipTests
      - mvn test
      - docker build -t myapp:$IMAGE_TAG .
      - docker tag myapp:$IMAGE_TAG $ECR_REGISTRY/myapp:$IMAGE_TAG

  post_build:
    commands:
      - echo "Post-build"
      - docker push $ECR_REGISTRY/myapp:$IMAGE_TAG
      - printf '[{"name":"myapp","imageUri":"%s"}]' $ECR_REGISTRY/myapp:$IMAGE_TAG > imagedefinitions.json

reports:
  JUnitReport:
    files:
      - target/surefire-reports/TEST-*.xml
    file-format: JUNITXML

artifacts:
  files:
    - imagedefinitions.json
    - appspec.yml
    - taskdef.json
  discard-paths: yes

cache:
  paths:
    - /root/.m2/**/*
```

---

## 3. appspec.yml — Complete Reference

### appspec.yml for EC2/On-Premises

```yaml
version: 0.0                # Always 0.0 for EC2

os: linux                   # linux | windows

# Files to copy from bundle to EC2
files:
  - source: /               # Source path in bundle
    destination: /var/www/html   # Destination on EC2

  - source: /config/nginx.conf
    destination: /etc/nginx/conf.d/

# File permissions
permissions:
  - object: /var/www/html
    pattern: "**"
    owner: nginx
    group: nginx
    mode: "644"
    type:
      - file
  
  - object: /var/www/html/scripts
    mode: "755"
    type:
      - file

# Deployment lifecycle hooks (EC2)
hooks:
  ApplicationStop:           # Before new version deployment starts
    - location: scripts/stop_server.sh
      timeout: 60            # Seconds; default 3600
      runas: root            # User to run script as

  BeforeInstall:             # Before files are copied
    - location: scripts/before_install.sh
      timeout: 120

  AfterInstall:              # After files are copied
    - location: scripts/configure_server.sh
      timeout: 180

  ApplicationStart:          # Start the application
    - location: scripts/start_server.sh
      timeout: 300

  ValidateService:           # Verify deployment succeeded
    - location: scripts/validate_service.sh
      timeout: 120

  # Blue/Green only hooks:
  BeforeBlockTraffic:        # Before blocking traffic on original fleet
    - location: scripts/deregister_from_elb.sh
      timeout: 60
  
  AfterBlockTraffic:         # After blocking on original fleet
    - location: scripts/after_block.sh
      timeout: 60
  
  BeforeAllowTraffic:        # Before routing traffic to replacement fleet
    - location: scripts/health_check.sh
      timeout: 60
  
  AfterAllowTraffic:         # After routing to replacement fleet
    - location: scripts/after_traffic.sh
      timeout: 60
```

### EC2 Hook Execution Order

```
In-Place Deployment:
  ApplicationStop → BeforeInstall → [files copied] → AfterInstall
  → ApplicationStart → ValidateService

Blue/Green EC2 Deployment:
  Original fleet: ApplicationStop → BeforeBlockTraffic → [traffic blocked]
                  → AfterBlockTraffic
  Replacement fleet: BeforeInstall → [files copied] → AfterInstall
                    → ApplicationStart → BeforeAllowTraffic
                    → [traffic routed to replacement] → AfterAllowTraffic → ValidateService
  (Then terminate original fleet after wait period)
```

### appspec.yml for Lambda

```yaml
version: 0.0

Resources:
  - MyFunction:
      Type: AWS::Lambda::Function
      Properties:
        Name: "my-lambda-function"
        Alias: "live"                    # The alias to shift traffic to new version
        CurrentVersion: !Ref CurrentVersion   # Old version ARN
        TargetVersion: !Ref NewVersion        # New version ARN

Hooks:
  # Lambda hooks are Lambda functions that run before/after traffic shift
  BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123:function:PreTrafficHook"
  AfterAllowTraffic: "arn:aws:lambda:us-east-1:123:function:PostTrafficHook"
```

**Lambda hook function signature:**
```python
import boto3

codedeploy = boto3.client('codedeploy')

def handler(event, context):
    """
    Pre/Post traffic hook for Lambda deployment.
    Must call put_lifecycle_event_hook_execution_status to signal success/failure.
    """
    deployment_id = event['DeploymentId']
    lifecycle_event_hook_execution_id = event['LifecycleEventHookExecutionId']
    
    try:
        # Run validation logic
        # E.g., call the new Lambda function version directly
        lambda_client = boto3.client('lambda')
        response = lambda_client.invoke(
            FunctionName='my-lambda-function',
            Qualifier='NEW_VERSION',  # invoke specific version
            Payload=b'{"test": true}'
        )
        
        if response['StatusCode'] == 200:
            status = 'Succeeded'
        else:
            status = 'Failed'
    
    except Exception as e:
        print(f"Validation error: {e}")
        status = 'Failed'
    
    # MUST call this to unblock deployment
    codedeploy.put_lifecycle_event_hook_execution_status(
        deploymentId=deployment_id,
        lifecycleEventHookExecutionId=lifecycle_event_hook_execution_id,
        status=status
    )
```

### appspec.yml for ECS

```yaml
version: 0.0

Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: "arn:aws:ecs:us-east-1:123:task-definition/myapp:5"
        LoadBalancerInfo:
          ContainerName: "myapp"
          ContainerPort: 8080
        # Optional: platform version for Fargate
        PlatformVersion: "LATEST"

Hooks:
  - BeforeInstall: "arn:aws:lambda:us-east-1:123:function:BeforeInstallHook"
  - AfterInstall: "arn:aws:lambda:us-east-1:123:function:AfterInstallHook"
  - AfterAllowTestTraffic: "arn:aws:lambda:us-east-1:123:function:TestTrafficHook"
  - BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123:function:BeforeTrafficHook"
  - AfterAllowTraffic: "arn:aws:lambda:us-east-1:123:function:AfterTrafficHook"
```

### ECS Hook Execution Order

```
ECS Blue/Green (CodeDeploy managed):
  [New task set created with replacement task definition]
  BeforeInstall hook
  [Replacement task set becomes ACTIVE]
  AfterInstall hook
  [Test traffic route to replacement (test listener)]
  AfterAllowTestTraffic hook
  [Validation period - wait for approval or alarm]
  BeforeAllowTraffic hook
  [Production traffic shifted to replacement]
  AfterAllowTraffic hook
  [Original task set eventually terminated]
```

---

## 4. appspec.yml Script Requirements (EC2)

### Script Exit Codes

```bash
#!/bin/bash
# Exit 0 = success (CodeDeploy continues)
# Exit non-zero = failure (CodeDeploy stops, marks as failed)

# Always use set -e for automatic failure on command error
set -e

echo "Starting application..."
systemctl start myapp

# Verify it started
sleep 5
if ! systemctl is-active --quiet myapp; then
    echo "Application failed to start"
    exit 1  # Fail the deployment
fi

echo "Application started successfully"
exit 0
```

### ValidateService Script Pattern

```bash
#!/bin/bash
set -e

# Wait for app to respond
MAX_ATTEMPTS=10
ATTEMPT=0

while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
    HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health)
    
    if [ "$HTTP_CODE" = "200" ]; then
        echo "Health check passed (HTTP $HTTP_CODE)"
        exit 0
    fi
    
    echo "Attempt $ATTEMPT: Health check returned HTTP $HTTP_CODE, retrying..."
    ATTEMPT=$((ATTEMPT + 1))
    sleep 5
done

echo "Health check failed after $MAX_ATTEMPTS attempts"
exit 1
```

---

## 5. Common Patterns and Examples

### Pattern 1: ECS Deploy with imagedefinitions.json

```
For ECS rolling update deployments (NOT CodeDeploy):
  imagedefinitions.json created by CodeBuild
  Used by CodePipeline ECS deploy action

  Format:
  [
    {
      "name": "container-name-from-task-def",
      "imageUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:abc1234"
    }
  ]
  
  Important: "name" must EXACTLY match container name in task definition
```

### Pattern 2: ECS Blue/Green with imageDetail.json

```
For CodeDeploy ECS Blue/Green:
  imageDetail.json (not imagedefinitions.json)
  
  Format:
  {
    "ImageURI": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:abc1234"
  }
  
  Also need: taskdef.json and appspec.yml in build artifacts
  
  Difference:
    imagedefinitions.json → ECS rolling update (direct ECS action)
    imageDetail.json      → ECS Blue/Green (CodeDeploy ECS action)
```

### Pattern 3: Multi-Service CodeDeploy

```yaml
# appspec.yml for multiple services on same instance
hooks:
  BeforeInstall:
    - location: scripts/stop_service_a.sh
      timeout: 30
    - location: scripts/stop_service_b.sh
      timeout: 30
  
  AfterInstall:
    - location: scripts/configure_service_a.sh
      timeout: 60
    - location: scripts/configure_service_b.sh
      timeout: 60
  
  ApplicationStart:
    - location: scripts/start_service_a.sh
      timeout: 30
    - location: scripts/start_service_b.sh
      timeout: 30
  
  ValidateService:
    - location: scripts/validate_a.sh
      timeout: 30
    - location: scripts/validate_b.sh
      timeout: 30

# Multiple scripts in same hook run SEQUENTIALLY
# All must exit 0 for hook to succeed
```

---

## 6. Exam Traps & Tips

### Trap 1: appspec.yml Location

```
EC2/On-premises: MUST be in ROOT of the deployment bundle (same level as your app files)
Lambda: Generated by SAM or provided in pipeline
ECS: In the CodePipeline source or build artifact

Common mistake: appspec.yml in a subdirectory → CodeDeploy cannot find it
Fix: Put appspec.yml at root of the zip/tar.gz bundle
```

### Trap 2: buildspec.yml post_build Always Runs

```
post_build phase runs regardless of build phase success/failure

Use case: push test results even when tests fail
          clean up temp files even after build error

But: if you push Docker image in post_build and build failed,
     you're pushing a bad image → add conditional check

Good pattern:
  post_build:
    commands:
      - |
        if [ $CODEBUILD_BUILD_SUCCEEDING -eq 1 ]; then
          docker push $ECR_REGISTRY/myapp:$IMAGE_TAG
        else
          echo "Build failed, skipping Docker push"
        fi
```

### Trap 3: exported-variables Must Be Set in Shell

```
exported-variables in env section declares WHICH variables to export
But you must SET the variable value in a phase (usually pre_build)

# Wrong: declare but never set
env:
  exported-variables:
    - IMAGE_TAG

# Right: declare AND set in a phase
env:
  exported-variables:
    - IMAGE_TAG

phases:
  pre_build:
    commands:
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - export IMAGE_TAG  # Important: use export in shell
```

### Trap 4: Hook Timeout Default

```
EC2 hooks:
  Default timeout: 3600 seconds (1 hour)
  Maximum timeout: 3600 seconds

Lambda hooks (BeforeAllowTraffic/AfterAllowTraffic):
  Must respond within hook function execution timeout
  Plus: deployment hook timeout (1 hour for entire lifecycle event)

If hook times out: deployment fails (same as non-zero exit code)
Best practice: set explicit timeout lower than default to fail fast
```

### Trap 5: Lambda appspec.yml Requires SAM Transform

```
For SAM-based Lambda deployments:
  SAM template includes AutoPublishAlias → auto-creates appspec.yml during deployment
  Manual appspec.yml only needed for non-SAM Lambda CodeDeploy

SAM template generates appspec.yml automatically when:
  AutoPublishAlias: live
  DeploymentPreference:
    Type: Canary10Percent5Minutes
    Hooks:
      PreTraffic: !Ref PreTrafficHook
      PostTraffic: !Ref PostTrafficHook
```

---

## 7. Practice Questions

**Q1.** A CodeBuild build is failing because a Docker image cannot be pushed to ECR. The push happens in the `post_build` phase. The team wants the build artifact (imagedefinitions.json) to NOT be uploaded when the push fails. What change prevents uploading the artifact on failure?

A) Move the Docker push to the `build` phase  
B) Check `$CODEBUILD_BUILD_SUCCEEDING` in `post_build` and conditionally create `imagedefinitions.json` only if push succeeds  
C) Remove the `artifacts` section from buildspec.yml  
D) Add `on-failure: ABORT` to the build phase

**Answer: B**  
*Explanation:* `CODEBUILD_BUILD_SUCCEEDING` is set to "1" if all preceding phases succeeded. In `post_build`, check this variable before creating imagedefinitions.json. If push fails (exit code non-zero caught with set -e or explicit check), don't create the file. Without the file, the artifacts section finds nothing to upload for that file. Moving to `build` phase (A) breaks the typical pattern where post_build handles Docker push.

---

**Q2.** An ECS Blue/Green deployment using CodeDeploy must validate that the new container version passes 10 integration tests before production traffic is shifted. Which appspec.yml hook is appropriate for these tests?

A) `BeforeInstall` — runs before the replacement task set is created  
B) `AfterAllowTestTraffic` — runs after test traffic is routed to the replacement, before production traffic is shifted  
C) `AfterAllowTraffic` — runs after production traffic is shifted  
D) `ApplicationStop` — runs before the new version deploys

**Answer: B**  
*Explanation:* `AfterAllowTestTraffic` runs AFTER the test listener routes traffic to the replacement task set but BEFORE production traffic is shifted. This is the ideal place to run integration tests against the new version using the test traffic port. If the hook Lambda returns "Failed," CodeDeploy rolls back before any production traffic hits the new version. `AfterAllowTraffic` is too late — production traffic is already routing to new version.

---

**Q3.** A buildspec.yml has a `pre_build` phase that retrieves a secret from Secrets Manager and sets it as an environment variable. The value must be available to the next CodePipeline stage (a Lambda function). What must be configured?

A) The Lambda reads the secret directly from Secrets Manager; no buildspec changes needed  
B) Add the variable name to `exported-variables` in the `env` section and use `export VAR=value` in the shell command  
C) Write the value to an artifact file and have Lambda read the artifact  
D) Store the value in Parameter Store from pre_build; Lambda reads Parameter Store

**Answer: B**  
*Explanation:* CodePipeline supports passing variables between stages via CodeBuild's exported-variables. The variable must be (1) declared in `env.exported-variables` in buildspec.yml and (2) set with `export` in the shell during a build phase. The next CodePipeline action can reference the variable as `#{Namespace.VariableName}`. Writing to a file (C) works but is more complex. Direct Secrets Manager access (A) requires giving Lambda access to the secret but doesn't use pipeline variables.

---

## 8. Summary / Key Operational Rules

### buildspec.yml Must-Remember Facts

```
version: 0.2                → always use 0.2

Phase order: install → pre_build → build → post_build
  post_build runs even if build fails
  finally blocks always run within phase

Secrets: use type SECRETS_MANAGER or PARAMETER_STORE (NOT PLAINTEXT)

exported-variables: declare in env section + use 'export' in shell

CODEBUILD_BUILD_SUCCEEDING: check in post_build for conditional logic
CODEBUILD_RESOLVED_SOURCE_VERSION: git commit SHA for image tagging

reports: test results visible in CodeBuild console
cache: persist between builds (node_modules, Maven .m2, etc.)
```

### appspec.yml Must-Remember Facts

```
EC2 hook order: ApplicationStop → BeforeInstall → AfterInstall
                → ApplicationStart → ValidateService

Blue/Green additions: BeforeBlockTraffic, AfterBlockTraffic (original fleet)
                      BeforeAllowTraffic, AfterAllowTraffic (replacement fleet)

ECS hook order: BeforeInstall → AfterInstall → AfterAllowTestTraffic
                → BeforeAllowTraffic → AfterAllowTraffic

Lambda hooks: BeforeAllowTraffic, AfterAllowTraffic (Lambda functions)
              Must call put_lifecycle_event_hook_execution_status

Location: MUST be at root of deployment bundle (EC2)

Exit codes: 0 = success, non-zero = fail deployment
```

### Artifact Format Reference

```
ECS rolling update:       imagedefinitions.json
  [{"name":"container","imageUri":"ecr.../image:tag"}]

ECS Blue/Green (CodeDeploy): imageDetail.json + taskdef.json + appspec.yml
  imageDetail.json: {"ImageURI": "ecr.../image:tag"}

EC2 CodeDeploy:           appspec.yml + application files + scripts/
  Everything zipped → S3 → CodeDeploy revision

Lambda CodeDeploy (SAM):  SAM generates appspec.yml automatically
  OR manual: appspec.yml with CurrentVersion/TargetVersion/Alias
```
