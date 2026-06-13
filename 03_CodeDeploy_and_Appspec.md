# 03 - AWS CodeDeploy and appspec.yml

## 1. Overview

AWS CodeDeploy is a **fully managed deployment service** that automates application deployments to EC2 instances, on-premises servers, Lambda functions, and ECS services. It handles rolling updates, blue/green deployments, rollback, and lifecycle hooks.

**Where it fits:**
```
[CodePipeline Deploy Stage]
        |
        v
  [CodeDeploy]
        |
        +---> EC2 / On-Premises (via CodeDeploy Agent)
        +---> Lambda (traffic shifting)
        +---> ECS (container swapping)
```

**Core concepts:**
- **Application** — logical container for deployments (per compute platform)
- **Deployment Group** — set of EC2 instances/ECS services/Lambda functions + deployment config
- **Deployment Configuration** — defines speed and success criteria
- **Revision** — the artifact to deploy (S3 zip, GitHub, ECR image)
- **appspec.yml** — deployment instructions file (lives with your code)

---

## 2. Deep Dive

### Compute Platforms

| Platform | Target | Agent Required |
|----------|--------|---------------|
| EC2/On-Premises | EC2 instances, on-prem servers | YES — CodeDeploy agent |
| Lambda | Lambda function versions/aliases | NO |
| ECS | ECS services (tasks + load balancer) | NO |

### Deployment Configurations (Speed)

**Built-in configurations:**

| Config | EC2/On-Prem | Meaning |
|--------|-------------|---------|
| `CodeDeployDefault.AllAtOnce` | EC2 | All instances at once |
| `CodeDeployDefault.HalfAtATime` | EC2 | Half at a time |
| `CodeDeployDefault.OneAtATime` | EC2 | One at a time (safest) |
| `CodeDeployDefault.LambdaAllAtOnce` | Lambda | Immediate full traffic shift |
| `CodeDeployDefault.LambdaCanary10Percent5Minutes` | Lambda | 10% for 5 min, then 100% |
| `CodeDeployDefault.LambdaLinear10PercentEvery1Minute` | Lambda | +10% every minute |
| `CodeDeployDefault.ECSAllAtOnce` | ECS | Immediate full traffic shift |
| `CodeDeployDefault.ECSCanary10Percent5Minutes` | ECS | 10% for 5 min, then 100% |
| `CodeDeployDefault.ECSLinear10PercentEvery1Minute` | ECS | +10% every minute |

**Custom configurations (EC2/On-Prem):**
- Define minimum healthy hosts as count or percentage
- Example: `minimumHealthyHosts: {value: 75, type: FLEET_PERCENT}` = 75% must remain healthy

### EC2/On-Premises Deployment Types

**In-Place (Rolling):**
```
[Instance 1] [Instance 2] [Instance 3]
     ↓
Stop app → Deploy → Start app on Instance 1 (out of LB)
     ↓
Same for Instance 2, Instance 3
```
- Instance is updated in place
- Lower cost (no new instances)
- Rollback = re-deploy old version

**Blue/Green:**
```
[Blue: Instances 1,2,3] <-- Currently receiving traffic
        ↓
[Green: NEW Instances 4,5,6] <-- Deploy new version here
        ↓
Shift traffic to Green
        ↓
Keep or terminate Blue instances
```
- New instances are provisioned
- Zero-downtime (traffic shifted atomically)
- Fast rollback = shift traffic back to Blue
- Requires a load balancer

> **Exam trap:** In-place deployments on EC2 require taking instances out of rotation. Blue/Green creates new instances. For Lambda and ECS, **ALL deployments are Blue/Green** — there is no "in-place" option.

### Lambda Deployment Mechanics

```
Lambda Function: my-function
  Alias: production --> currently points to Version 1

CodeDeploy shifts traffic:
  Stage 1: production alias --> 90% v1, 10% v2 (Canary)
  Wait + validate hooks
  Stage 2: production alias --> 0% v1, 100% v2
```

CodeDeploy uses **Lambda alias routing** (traffic weights) to implement canary/linear shifts.

### ECS Deployment Mechanics

```
Current Task Definition: TaskDef:1 (Blue)
New Task Definition: TaskDef:2 (Green)

1. Register new task definition
2. Create replacement task set (Green)
3. Install: New tasks start running
4. AllowTestTraffic: Route test traffic to port 8080 (test listener)
5. AfterAllowTestTraffic: Run validation hooks
6. AllowTraffic: Shift production traffic to Green
7. AfterAllowTraffic: Final validation
8. BeforeInstall/AfterInstall hooks available
```

ALB has:
- **Production listener** (port 80/443) — serves live traffic
- **Test listener** (port 8080) — validates new version before full cutover

### Rollback Behavior

| Trigger | Rollback Action |
|---------|----------------|
| Deployment fails | Automatically re-deploy last successful revision |
| CloudWatch Alarm triggers | Stop and optionally rollback deployment |
| Manual override | Console/CLI rollback |

> **Exam trap:** Rollback in CodeDeploy means **re-deploying the last known-good revision** — NOT reverting the deployment in place. A new deployment is created.

---

## 3. appspec.yml — Complete Reference

### EC2/On-Premises appspec.yml

```yaml
version: 0.0
os: linux
# os: windows

files:
  # Source: relative to root of deployment bundle
  # Destination: absolute path on the EC2 instance
  - source: /
    destination: /var/www/myapp
  - source: /config/nginx.conf
    destination: /etc/nginx/nginx.conf

permissions:
  - object: /var/www/myapp
    pattern: "**"
    except:
      - /var/www/myapp/config
    owner: ec2-user
    group: ec2-user
    mode: 755
    type:
      - file
      - directory

hooks:
  # Lifecycle hooks with scripts
  ApplicationStop:
    - location: scripts/stop_application.sh
      timeout: 60
      runas: ec2-user
  
  DownloadBundle:
    # No hooks (CodeDeploy handles this)
  
  BeforeInstall:
    - location: scripts/install_dependencies.sh
      timeout: 300
      runas: root
    - location: scripts/before_install.sh
      timeout: 120
      runas: ec2-user
  
  AfterInstall:
    - location: scripts/change_permissions.sh
      timeout: 60
      runas: root
    - location: scripts/run_tests.sh
      timeout: 300
      runas: ec2-user
  
  ApplicationStart:
    - location: scripts/start_application.sh
      timeout: 60
      runas: ec2-user
  
  ValidateService:
    - location: scripts/validate_service.sh
      timeout: 60
      runas: ec2-user
```

### EC2 In-Place Deployment Lifecycle Hook Order

```
ApplicationStop         <-- Stop current app (runs on instance with OLD code)
DownloadBundle          <-- CodeDeploy downloads new bundle
BeforeInstall           <-- Pre-install tasks (create dirs, backup files)
[CodeDeploy copies files]
AfterInstall            <-- Post-install tasks (change permissions, config)
ApplicationStart        <-- Start the new app version
ValidateService         <-- Validate app is healthy
```

> **Exam trap:** `ApplicationStop` runs with the **OLD application's** scripts from the **current revision**. If there's no previous deployment, this hook is skipped on first deploy.

### EC2 Blue/Green Deployment Additional Hooks

```
BeforeBlockTraffic    <-- Before instance removed from LB
BlockTraffic          <-- Instance removed from LB (managed by CodeDeploy)
AfterBlockTraffic     <-- After instance removed from LB
[Standard hooks: ApplicationStop through ValidateService]
BeforeAllowTraffic    <-- Before instance added to LB
AllowTraffic          <-- Added to LB (managed by CodeDeploy)
AfterAllowTraffic     <-- After added to LB (VALIDATE HERE)
```

### Lambda appspec.yml

```yaml
version: 0.0
Resources:
  - MyLambdaFunction:
      Type: AWS::Lambda::Function
      Properties:
        Name: my-lambda-function
        Alias: production
        CurrentVersion: !Ref CurrentVersion  # Old version
        TargetVersion: !Ref NewVersion        # New version

Hooks:
  BeforeAllowTraffic: arn:aws:lambda:us-east-1:123456789012:function:pre-traffic-hook
  AfterAllowTraffic: arn:aws:lambda:us-east-1:123456789012:function:post-traffic-hook
```

**Lambda hook behavior:**
- `BeforeAllowTraffic`: Runs BEFORE any traffic shifts to new version. If it fails → no traffic shift, deployment fails
- `AfterAllowTraffic`: Runs AFTER full traffic shift. If it fails → automatic rollback

**Pre-traffic hook example (Lambda function):**
```python
import boto3
import json

codedeploy = boto3.client('codedeploy')

def handler(event, context):
    deployment_id = event['DeploymentId']
    lifecycle_event_hook_execution_id = event['LifecycleEventHookExecutionId']
    
    # Validate the new Lambda version
    lambda_client = boto3.client('lambda')
    response = lambda_client.invoke(
        FunctionName='my-lambda-function:new-version',
        InvocationType='RequestResponse',
        Payload=json.dumps({'test': 'sanity-check'})
    )
    
    if response['StatusCode'] == 200:
        status = 'Succeeded'
    else:
        status = 'Failed'
    
    codedeploy.put_lifecycle_event_hook_execution_status(
        deploymentId=deployment_id,
        lifecycleEventHookExecutionId=lifecycle_event_hook_execution_id,
        status=status
    )
```

### ECS appspec.yml

```yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: my-container
          ContainerPort: 80
        PlatformVersion: LATEST
        NetworkConfiguration:
          AwsvpcConfiguration:
            Subnets:
              - subnet-12345678
            SecurityGroups:
              - sg-12345678
            AssignPublicIp: DISABLED

Hooks:
  BeforeInstall: "arn:aws:lambda:us-east-1:123456789012:function:before-install-hook"
  AfterInstall: "arn:aws:lambda:us-east-1:123456789012:function:after-install-hook"
  AfterAllowTestTraffic: "arn:aws:lambda:us-east-1:123456789012:function:test-traffic-hook"
  BeforeAllowTraffic: "arn:aws:lambda:us-east-1:123456789012:function:before-allow-traffic-hook"
  AfterAllowTraffic: "arn:aws:lambda:us-east-1:123456789012:function:after-allow-traffic-hook"
```

### ECS Deployment Lifecycle

```
BeforeInstall
    |
[Install: New task set created]
    |
AfterInstall
    |
AllowTestTraffic  (routes to test listener port 8080)
    |
AfterAllowTestTraffic  <-- RUN YOUR VALIDATION HERE
    |
BeforeAllowTraffic
    |
AllowTraffic (routes production traffic to new task set)
    |
AfterAllowTraffic  <-- FINAL VALIDATION
    |
[Wait configured time or until traffic shifting complete]
    |
BeforeDeregisterLB (old task set removed)
```

---

## 4. DevOps Use Cases

### Use Case 1: Zero-Downtime EC2 Deployment
- Use Blue/Green deployment type
- ALB with health checks
- `ValidateService` hook runs smoke tests
- CloudWatch Alarm triggers rollback if error rate spikes

### Use Case 2: Lambda Canary Deployment with Automated Rollback
```
appspec.yml --> 10% canary for 5 minutes
BeforeAllowTraffic hook --> sanity test new version
CloudWatch Alarm on error rate --> triggers rollback if errors detected
AfterAllowTraffic hook --> final validation after full shift
```

### Use Case 3: ECS Blue/Green with Test Listener Validation
```
New task set deployed
AfterAllowTestTraffic hook:
  - Sends HTTP requests to port 8080 (test listener)
  - Checks response codes, latency
  - Reports Succeeded/Failed to CodeDeploy
If Succeeded: production traffic shifts
If Failed: deployment fails, old tasks remain
```

### Use Case 4: Deployment Groups per Environment
```
Application: MyApp
├── Deployment Group: dev-group
│   ├── Instances: tag:Env=dev
│   ├── Config: AllAtOnce
│   └── No rollback alarms
├── Deployment Group: staging-group
│   ├── Instances: tag:Env=staging
│   ├── Config: HalfAtATime
│   └── CloudWatch alarm rollback
└── Deployment Group: prod-group
    ├── Instances: tag:Env=prod
    ├── Config: OneAtATime
    └── Strict CloudWatch alarm rollback
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodePipeline** | Deploy stage action provider; triggers deployments |
| **CodeBuild** | Builds artifacts that CodeDeploy deploys |
| **EC2 Auto Scaling** | Deployment groups with ASG; new instances bootstrapped |
| **ALB/ELB** | Traffic management for Blue/Green |
| **Lambda** | Traffic shifting via alias routing |
| **ECS** | Task set swapping with ALB |
| **S3** | Revision storage (deployment bundles) |
| **CloudWatch Alarms** | Trigger automatic rollback on metric thresholds |
| **SNS** | Deployment notifications |
| **IAM** | Service role + instance profile permissions |
| **Auto Scaling** | Hooks into scale-out to deploy to new instances |

### Auto Scaling Integration
When CodeDeploy deployment group is associated with an Auto Scaling Group:
- New instances that scale out automatically receive the latest successful deployment
- This is called "Auto Scaling integration" or "deployment on scale-out"
- `EC2_INSTANCE_LAUNCH` event triggers CodeDeploy to deploy to the new instance

---

## 6. Exam Traps & Tips

### Trap 1: No In-Place for Lambda/ECS
- Lambda and ECS deployments are **ALWAYS Blue/Green** in CodeDeploy
- Only EC2/On-Premises supports in-place deployments
- For Lambda: Blue/Green = alias weight shifting
- For ECS: Blue/Green = task set replacement with ALB listener swap

### Trap 2: ApplicationStop Hook Timing
- `ApplicationStop` runs with scripts from the **PREVIOUS** (currently deployed) revision
- On the **very first deployment** to an instance, `ApplicationStop` is **skipped** (no previous revision exists)

### Trap 3: Rollback = Re-deploy
- CodeDeploy "rollback" creates a **new deployment** with the old revision
- It does NOT revert in-place — a new deployment ID is created
- Rollback can be triggered manually, automatically on deployment failure, or by CloudWatch Alarm

### Trap 4: Lifecycle Hook Timeout
- Each hook script has a configurable timeout (default 3600 seconds = 1 hour)
- If a hook times out, the deployment fails at that lifecycle event
- Keep hooks short and idempotent

### Trap 5: Blue/Green Blue Instance Retention
- After successful Blue/Green deployment to EC2, what happens to old (Blue) instances?
- Options: Terminate immediately, Keep alive (default: 1 hour), Keep alive indefinitely
- Keeping alive costs money; terminating prevents rollback

### Trap 6: ECS Test Listener Port
- ECS Blue/Green requires TWO listeners on the ALB:
  - Production listener (e.g., port 443) — live traffic
  - Test listener (e.g., port 8080) — test traffic to new task set
- `AfterAllowTestTraffic` hook validates against the test listener

### Trap 7: Missing Agent = Deployment Failure
- EC2/On-Prem deployments require the **CodeDeploy agent** running on each instance
- Lambda and ECS do NOT require an agent
- If agent is missing or stopped → deployment fails with "agent not found" error

### Tip: Deployment Rollback vs. Deployment Failure
- A deployment can "fail" without triggering automatic rollback
- You must explicitly enable "Roll back when a deployment fails" in deployment group settings
- Or set "Roll back when alarm thresholds are met"

---

## 7. Practice Questions

**Q1.** A company uses CodeDeploy to deploy a Node.js application to EC2 instances behind an ALB. During a deployment, traffic must remain available, and if the new version has errors, the system must automatically restore the previous version. Which deployment configuration achieves this?

A) In-place deployment with `CodeDeployDefault.AllAtOnce` and manual rollback  
B) Blue/Green deployment with CloudWatch Alarm-triggered automatic rollback  
C) In-place deployment with `CodeDeployDefault.OneAtATime` and `ValidateService` hook  
D) Blue/Green deployment with `CodeDeployDefault.HalfAtATime`

**Answer: B**  
*Explanation:* Blue/Green deployment ensures traffic is always served (from Blue while Green deploys), and CloudWatch Alarms can automatically trigger rollback if error rates spike. In-place deployments always take instances out of rotation, potentially reducing capacity. OneAtATime is slow and doesn't provide true zero-downtime.

---

**Q2.** A Lambda function deployment uses CodeDeploy with a `BeforeAllowTraffic` hook. The hook Lambda function encounters an exception. What is the result?

A) CodeDeploy ignores the hook error and proceeds with traffic shifting  
B) Traffic shifts to the new version, but a warning is logged  
C) The deployment fails; no traffic is shifted to the new version; rollback occurs  
D) CodeDeploy retries the hook 3 times before failing the deployment

**Answer: C**  
*Explanation:* If the `BeforeAllowTraffic` hook fails (exception, timeout, or returns 'Failed' status), CodeDeploy fails the deployment. No traffic is shifted to the new version. Since traffic was never shifted, rollback means the old version continues receiving 100% of traffic. This is the key safety valve for Lambda deployments.

---

**Q3.** A DevOps engineer deploys an application to 100 EC2 instances using `CodeDeployDefault.OneAtATime`. The deployment fails on instance 47. What happens to instances 1-46 and instances 48-100?

A) Instances 1-46 are automatically rolled back; instances 48-100 are not deployed  
B) Instances 1-46 remain on the new version; instances 48-100 are not deployed  
C) All 100 instances are rolled back to the previous version automatically  
D) Instances 1-46 and 48-100 all get the new version; only instance 47 fails

**Answer: B**  
*Explanation:* CodeDeploy stops the deployment at instance 47 (the failed instance). Instances 1-46 that were already successfully updated remain on the new version. Instances 48-100 that haven't been touched yet remain on the old version. Automatic rollback (if enabled) would redeploy the old version to instances 1-46, but this only happens if rollback is configured.

---

**Q4.** An ECS service is deployed with CodeDeploy Blue/Green. After the new task set is created and receives test traffic, the `AfterAllowTestTraffic` hook Lambda detects validation failures. What happens next?

A) Production traffic shifts to the new task set; monitoring continues  
B) The deployment is marked failed; the new task set is deleted; old task set continues serving traffic  
C) CodeDeploy waits for manual intervention before deciding  
D) The test listener is disabled; production continues on the old task set

**Answer: B**  
*Explanation:* If `AfterAllowTestTraffic` hook fails, CodeDeploy fails the deployment. The new (Green) task set is deleted, and the old (Blue) task set continues to serve all production traffic. No production traffic ever shifted to the broken version. This is the validation point before any real traffic exposure.

---

**Q5.** Which appspec.yml lifecycle hook for EC2 deployments runs using the scripts from the PREVIOUS (currently deployed) revision, not the new revision being deployed?

A) `BeforeInstall`  
B) `AfterInstall`  
C) `ApplicationStop`  
D) `ValidateService`

**Answer: C**  
*Explanation:* `ApplicationStop` is the first hook and runs before the new bundle is downloaded. CodeDeploy uses the `appspec.yml` and scripts from the currently deployed (old) revision to stop the application. All subsequent hooks (`BeforeInstall` onwards) use scripts from the new revision.

---

**Q6.** A team wants to automatically roll back a Lambda deployment if the error rate exceeds 5% within 5 minutes of a Canary deployment. Which combination of services enables this?

A) CodeDeploy + X-Ray + Lambda Aliases  
B) CodeDeploy Deployment Group + CloudWatch Alarm (error rate metric) + automatic rollback setting  
C) CodePipeline manual approval + CloudWatch Dashboard  
D) Lambda Destinations + SNS + CodeDeploy rollback API

**Answer: B**  
*Explanation:* Configure a CloudWatch Alarm that triggers when the Lambda error rate exceeds 5%. In the CodeDeploy deployment group, enable "Roll back when alarm thresholds are met" and specify this alarm. If the Canary deployment causes errors above the threshold, CodeDeploy automatically rolls back by shifting all traffic back to the old version.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- CodeDeploy platforms: EC2/On-Prem (needs agent), Lambda (no agent), ECS (no agent)
- Lambda + ECS deployments are **always Blue/Green** — no in-place option
- `ApplicationStop` uses scripts from the **old (current) revision**
- Rollback = **new deployment** with old revision, not an in-place revert
- ECS Blue/Green requires **two ALB listeners** (production + test)
- Lambda Blue/Green uses **alias traffic weighting**
- `BeforeAllowTraffic`/`AfterAllowTraffic` hooks for Lambda; `AfterAllowTestTraffic` for ECS validation

### appspec.yml Quick Reference

**EC2 lifecycle order:**
```
ApplicationStop → DownloadBundle → BeforeInstall → [file copy] → AfterInstall → ApplicationStart → ValidateService
```

**Lambda hooks:**
```
BeforeAllowTraffic → [traffic shift] → AfterAllowTraffic
```

**ECS hooks:**
```
BeforeInstall → [install] → AfterInstall → AllowTestTraffic → AfterAllowTestTraffic → BeforeAllowTraffic → [prod traffic] → AfterAllowTraffic
```

### Decision Rules

| Scenario | Decision |
|----------|----------|
| Zero-downtime EC2 deployment | Blue/Green deployment type |
| Fast Lambda rollback | Canary/Linear with CloudWatch Alarm rollback |
| Validate before ECS traffic shift | `AfterAllowTestTraffic` hook with test listener |
| Auto deploy to new scaled instances | Associate deployment group with Auto Scaling Group |
| Need to stop app before deployment | `ApplicationStop` hook in appspec.yml |
| Validate deployment health post-deploy | `ValidateService` hook (EC2) or `AfterAllowTraffic` (Lambda/ECS) |
