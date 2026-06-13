# 27 - Resilient Deployment Patterns

## 1. Overview

Resilient deployments minimize downtime, enable fast rollback, and gracefully handle partial failures. For DOP-C02, understand how deployment patterns combine AWS services to achieve zero-downtime deployments, maintain availability during updates, and recover quickly when deployments go wrong.

**Core resilience objectives:**
- Zero-downtime deployments
- Automatic rollback on failure signals
- Traffic isolation during testing
- Blast radius limitation on bad deploys
- Fast recovery to known-good state

---

## 2. Deep Dive

### Resilience Dimensions in Deployment

```
┌──────────────────────────────────────────────────────────────┐
│                  Deployment Resilience Matrix                 │
├─────────────────┬──────────────┬─────────────┬──────────────┤
│ Pattern         │ Zero Downtime│ Auto Rollback│ Blast Radius │
├─────────────────┼──────────────┼─────────────┼──────────────┤
│ All-at-Once     │ No           │ Manual       │ 100%         │
│ Rolling         │ Partial      │ Manual       │ Batch size % │
│ Blue/Green      │ Yes          │ Automatic    │ 0% (swap)    │
│ Canary          │ Yes          │ Automatic    │ 5-10%        │
│ Linear          │ Yes          │ Automatic    │ Incremental  │
│ Immutable       │ Yes          │ Automatic    │ New instances│
└─────────────────┴──────────────┴─────────────┴──────────────┘
```

### Health Check Layers for Resilient Deployments

```
Layer 1: Infrastructure Health
  EC2 status checks, ECS task running, Lambda invocation success

Layer 2: Application Health  
  ALB target health checks, ECS health checks, API response codes

Layer 3: Synthetic Monitoring
  CloudWatch Synthetics canaries checking business flows

Layer 4: Business Metrics
  CloudWatch alarms on error rates, latency, business KPIs

Rollback trigger: Any layer signals degradation
```

### CodeDeploy Deployment Configuration with Alarms

```
Deployment starts
  ↓
Traffic shifts to new version
  ↓
CloudWatch alarms monitor: 5xx rate, latency, error count
  ↓
┌─────────────────────────────┐
│ Alarms OK → continue shift  │
│ Any alarm ALARM → rollback  │
└─────────────────────────────┘
  ↓
Rollback: traffic returns to original version
```

### Elastic Beanstalk Immutable Deployment

```
Phase 1: Launch new ASG with single instance
  Existing ASG: [v1][v1][v1]
  New ASG: [v2] ← new instance

Phase 2: Pass health check on new ASG
  If fails → terminate new ASG, keep existing = zero impact

Phase 3: Scale new ASG to full size
  Existing ASG: [v1][v1][v1]
  New ASG: [v2][v2][v2]

Phase 4: Swap (move new ASG to original ASG's spot)
  Active ASG: [v2][v2][v2]
  Old ASG: [v1][v1][v1] ← terminates

Benefit: Clean rollback (just terminate new ASG), zero downtime
```

### ECS Blue/Green with CodeDeploy

```
Before deployment:
  ALB Listener → TG Blue (v1 tasks)
  TG Green: empty

Deployment:
  1. CodeDeploy registers new tasks in TG Green
  2. Test listener (port 8443) → TG Green for validation
  3. If tests pass → route production traffic to TG Green
  4. Original tasks in TG Blue kept for termination_wait_time
  5. If alarm triggers → rollback to TG Blue immediately

After deployment:
  ALB Listener → TG Green (v2 tasks)
  TG Blue: original tasks terminate after wait period
```

### Lambda Traffic Shifting Pattern

```
Deployment via CodeDeploy:
  v1: 100% → v2 starts at 0%
  
  Canary10Percent5Minutes:
    Step 1: v1: 90%, v2: 10% (5-minute monitoring window)
    Step 2: v1: 0%, v2: 100% (if no alarms triggered)

  Linear10PercentEvery1Minute:
    t=0: v1:100%, v2:0%
    t=1: v1:90%, v2:10%
    t=2: v1:80%, v2:20%
    ...
    t=10: v1:0%, v2:100%

Rollback: If alarm fires at any step, traffic returns to v1 immediately
```

### Circuit Breaker Pattern (ECS Native)

```yaml
DeploymentConfiguration:
  DeploymentCircuitBreaker:
    Enable: true
    Rollback: true   # Auto rollback on circuit break
  
  MaximumPercent: 200
  MinimumHealthyPercent: 100

Circuit breaks when:
  - Tasks repeatedly fail to start
  - Tasks fail health checks
  - Deployment stuck in PENDING/RUNNING state too long
```

### Deployment Validation with Synthetic Monitoring

```
Deploy new version (weight: 10%)
  ↓
EventBridge → trigger validation Lambda
  ↓
Lambda runs CloudWatch Synthetics canary:
  - Check homepage loads
  - Check login flow
  - Check key API endpoints
  ↓
Canary PASS → continue traffic shift
Canary FAIL → trigger CodeDeploy rollback via API
```

---

## 3. Configuration & Code Examples

### CodeDeploy with Alarm-Based Rollback

```yaml
# Complete CodeDeploy setup with auto-rollback
DeploymentGroup:
  Type: AWS::CodeDeploy::DeploymentGroup
  Properties:
    ApplicationName: !Ref CodeDeployApp
    DeploymentGroupName: production
    ServiceRoleArn: !GetAtt CodeDeployRole.Arn
    DeploymentConfigName: CodeDeployDefault.LambdaCanary10Percent5Minutes
    
    # Alarm-based rollback
    AlarmConfiguration:
      Enabled: true
      Alarms:
        - Name: !Ref LambdaErrorAlarm
        - Name: !Ref APILatencyAlarm
    
    # Auto-rollback triggers
    AutoRollbackConfiguration:
      Enabled: true
      Events:
        - DEPLOYMENT_FAILURE
        - DEPLOYMENT_STOP_ON_ALARM
        - DEPLOYMENT_STOP_ON_REQUEST

LambdaErrorAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: lambda-error-rate-high
    MetricName: Errors
    Namespace: AWS/Lambda
    Statistic: Sum
    Period: 60
    EvaluationPeriods: 2
    Threshold: 5
    ComparisonOperator: GreaterThanThreshold
    Dimensions:
      - Name: FunctionName
        Value: !Ref MyFunction

APILatencyAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: api-latency-high
    MetricName: Duration
    Namespace: AWS/Lambda
    Statistic: p99
    Period: 60
    EvaluationPeriods: 3
    Threshold: 3000
    ComparisonOperator: GreaterThanThreshold
```

### ECS Blue/Green Deployment with Full Validation

```yaml
# appspec.yml for ECS Blue/Green
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: "<TASK_DEFINITION>"
        LoadBalancerInfo:
          ContainerName: app
          ContainerPort: 8080
        PlatformVersion: LATEST
Hooks:
  - BeforeInstall: ValidateBeforeInstall
  - AfterInstall: ValidateAfterInstall
  - AfterAllowTestTraffic: RunIntegrationTests
  - BeforeAllowTraffic: FinalValidation
  - AfterAllowTraffic: ValidationAfterTraffic
```

```python
# AfterAllowTestTraffic Hook: Run integration tests
import boto3
import json

codedeploy = boto3.client('codedeploy')

def handler(event, context):
    deployment_id = event['DeploymentId']
    lifecycle_event_hook_execution_id = event['LifecycleEventHookExecutionId']
    
    try:
        # Test the new version on the test listener port
        import urllib.request
        
        test_endpoints = [
            'http://internal-alb.us-east-1.elb.amazonaws.com:8443/health',
            'http://internal-alb.us-east-1.elb.amazonaws.com:8443/api/v1/status',
        ]
        
        for endpoint in test_endpoints:
            req = urllib.request.urlopen(endpoint, timeout=10)
            if req.status != 200:
                raise Exception(f"Health check failed: {endpoint} returned {req.status}")
        
        status = 'Succeeded'
    except Exception as e:
        print(f"Integration test failed: {e}")
        status = 'Failed'
    
    codedeploy.put_lifecycle_event_hook_execution_status(
        deploymentId=deployment_id,
        lifecycleEventHookExecutionId=lifecycle_event_hook_execution_id,
        status=status
    )
```

### Elastic Beanstalk Immutable Deployment

```yaml
# .ebextensions/deployment.config
option_settings:
  aws:elasticbeanstalk:command:
    DeploymentPolicy: Immutable
    HealthCheckSuccessThreshold: Ok
    IgnoreHealthCheck: false

  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 6

  aws:elasticbeanstalk:healthreporting:system:
    SystemType: enhanced
    HealthCheckSuccessThreshold: Ok
```

### CloudFormation Rolling Update Policy

```yaml
AutoScalingGroup:
  Type: AWS::AutoScaling::AutoScalingGroup
  Properties:
    MinSize: 2
    MaxSize: 6
    DesiredCapacity: 4
    LaunchTemplate:
      LaunchTemplateId: !Ref LaunchTemplate
      Version: !GetAtt LaunchTemplate.LatestVersionNumber
    VPCZoneIdentifier: !Ref SubnetIds
    TargetGroupARNs:
      - !Ref TargetGroup
    HealthCheckType: ELB
    HealthCheckGracePeriod: 300
  UpdatePolicy:
    AutoScalingRollingUpdate:
      MaxBatchSize: 1          # Update 1 instance at a time
      MinInstancesInService: 3 # Keep 3 healthy during update
      PauseTime: PT5M          # Wait 5 minutes between batches
      WaitOnResourceSignals: true  # Wait for cfn-signal
      SuspendProcesses:
        - HealthCheck
        - ReplaceUnhealthy
        - AZRebalance
```

### Automated Rollback Lambda (Pipeline Integration)

```python
import boto3

codepipeline = boto3.client('codepipeline')
codedeploy = boto3.client('codedeploy')
cloudwatch = boto3.client('cloudwatch')

def check_and_rollback(event, context):
    """Check deployment health and trigger rollback if needed."""
    pipeline_name = event['pipelineName']
    deployment_id = event['deploymentId']
    app_name = event['applicationName']
    dg_name = event['deploymentGroupName']
    
    # Check key metrics
    alarms = cloudwatch.describe_alarms(
        AlarmNames=['error-rate-alarm', 'latency-alarm'],
        StateValue='ALARM'
    )
    
    if alarms['MetricAlarms']:
        print(f"Alarms in ALARM state: {[a['AlarmName'] for a in alarms['MetricAlarms']]}")
        
        # Stop deployment and rollback
        codedeploy.stop_deployment(
            deploymentId=deployment_id,
            autoRollbackEnabled=True
        )
        
        # Fail the pipeline
        codepipeline.put_job_failure_result(
            jobId=event['jobId'],
            failureDetails={
                'type': 'JobFailed',
                'message': f"Auto-rollback triggered due to alarm state"
            }
        )
        return {'status': 'ROLLED_BACK'}
    
    codepipeline.put_job_success_result(jobId=event['jobId'])
    return {'status': 'HEALTHY'}
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Layer Deployment Validation Pipeline

```
Stage 1: Build
  CodeBuild → unit tests, SAST scan, Docker build

Stage 2: Deploy to Staging (Blue/Green)
  CodeDeploy → staging environment
  Run Synthetics canary against staging
  Load test: Artillery/Gatling

Stage 3: Manual Approval Gate
  QA signs off on staging metrics
  CloudWatch dashboard shows staging health

Stage 4: Production Canary (10%)
  CodeDeploy Canary10Percent5Minutes
  Monitor: 5xx errors, p99 latency, custom business metrics
  Any alarm → automatic rollback

Stage 5: Production Full (100%)
  Canary passes → full traffic shift
  30-minute monitoring period
  Enable new version cleanup
```

### Use Case 2: Zero-Downtime Lambda Deployment

```
SAM/CodeDeploy Lambda deployment:

1. Deploy new Lambda version (no traffic yet)
2. Pre-traffic hook runs:
   - Smoke test new function directly by ARN
   - Check required DynamoDB tables/SSM params exist
   - Verify connectivity to downstream services

3. Traffic shifts: 10% canary for 5 minutes
   - CloudWatch monitors: Lambda Errors, Throttles, Duration
   - Custom namespace: BusinessErrors, OrderFailures

4. Alarms fire → immediate rollback (traffic back to old version)
5. No alarms → remaining 90% shifts

Total deployment time: ~6 minutes
Blast radius at max: 10% of traffic
```

### Use Case 3: Containerized Service Resilient Deployment

```
ECS Service with CodeDeploy Blue/Green:

Pre-deployment:
  - ECR image scan passed (no critical CVEs)
  - Task definition validated (resource limits set)

Deployment sequence:
  1. New tasks register in Green TG
  2. Test listener (port 8443): integration tests run
  3. CloudWatch canary checks business flows
  4. Production listener shifts to Green TG
  5. Blue TG tasks wait (termination_wait_time: 60 min)

Rollback capability:
  - During deployment: stop and rollback (instant)
  - After deployment: re-deploy Blue task definition
  - Blue TG tasks available for 60 minutes as safety net
```

---

## 5. Integration Points

| Service | Role in Resilient Deployments |
|---------|-------------------------------|
| **CodeDeploy** | Manages traffic shifting, lifecycle hooks, alarm-based rollback |
| **CloudWatch Alarms** | Triggers automatic rollback on metric thresholds |
| **CloudWatch Synthetics** | End-to-end canary testing during deployments |
| **ALB/NLB** | Routes traffic between blue and green target groups |
| **Route 53** | DNS-level traffic shifting for multi-region deployments |
| **Step Functions** | Orchestrates complex deployment validation workflows |
| **EventBridge** | Triggers post-deployment validation and monitoring |
| **Systems Manager** | Parameter Store for feature flags, Run Command for instance ops |
| **Lambda** | Pre/post traffic hooks for validation |

---

## 6. Exam Traps & Tips

### Trap 1: CodeDeploy Alarm Rollback vs. Auto-Rollback
- `DEPLOYMENT_FAILURE` = rollback on CodeDeploy deployment failure
- `DEPLOYMENT_STOP_ON_ALARM` = rollback when CW alarm fires
- Both must be configured in `AutoRollbackConfiguration.Events`
- Alarms must be associated with the deployment group via `AlarmConfiguration`

### Trap 2: ECS Blue/Green Prerequisites
- REQUIRES CodeDeploy, not native ECS deployment
- REQUIRES two target groups and two listeners (production + test)
- Cannot use rolling update and Blue/Green simultaneously
- `imagedefinitions.json` is for rolling; `appspec.yml + taskdef.json` is for Blue/Green

### Trap 3: EB Immutable vs. Blue/Green
- **EB Immutable**: new ASG in same environment, swap in-place
- **EB Blue/Green**: entirely new Elastic Beanstalk environment, CNAME swap
- EB Blue/Green = manual DNS swap; EB Immutable = automatic ASG swap

### Trap 4: Lambda Rollback Scope
- Lambda traffic shifting only works through **aliases** (not $LATEST)
- CodeDeploy manages alias weight, not Lambda itself
- `$LATEST` does not support traffic splitting

### Trap 5: Health Check Grace Period
- After instance launch, ASG won't replace unhealthy instances during grace period
- Grace period must be longer than application startup time
- Too short → healthy instances get terminated during boot

### Trap 6: Rolling Update MinInstancesInService
- `MinInstancesInService: 3` means at least 3 instances always available
- With DesiredCapacity 4 and MaxBatchSize 1, only 1 instance updates at a time
- If desired = min = 2, rolling update needs min=1 or use AdditionalBatchCapacity

---

## 7. Practice Questions

**Q1.** A company deploys a Lambda function using CodeDeploy with `LambdaCanary10Percent5Minutes`. After the 5-minute canary period with 10% traffic, a CloudWatch alarm fires due to elevated error rates. What happens next?

A) The deployment continues to 100% because the canary period is already over  
B) The deployment is paused and waits for manual approval  
C) CodeDeploy triggers an automatic rollback, returning 100% traffic to the original version  
D) The deployment fails and the function version is deleted

**Answer: C**  
*Explanation:* When a CloudWatch alarm fires during a CodeDeploy deployment with `DEPLOYMENT_STOP_ON_ALARM` configured in `AutoRollbackConfiguration`, CodeDeploy immediately stops the deployment and rolls back traffic to the original Lambda version. The new version is not deleted — it remains deployed but receives 0% traffic via the alias.

---

**Q2.** A DevOps team uses ECS Blue/Green deployments with CodeDeploy. The `appspec.yml` defines an `AfterAllowTestTraffic` hook pointing to a validation Lambda. During deployment, the hook Lambda fails. What is the outcome?

A) CodeDeploy skips the hook and continues to production traffic shift  
B) CodeDeploy marks the deployment as failed and automatically rolls back to the Blue target group  
C) CodeDeploy waits indefinitely for the Lambda to succeed  
D) CodeDeploy proceeds to production traffic shift but alerts the team

**Answer: B**  
*Explanation:* If a lifecycle hook Lambda returns a `Failed` status (via `put_lifecycle_event_hook_execution_status`), CodeDeploy marks the deployment as failed and triggers rollback per the AutoRollbackConfiguration. The production listener continues pointing to the Blue target group, and Green target group tasks are terminated.

---

**Q3.** A team wants to deploy a new version of their Elastic Beanstalk application with zero downtime and the ability to immediately roll back if health checks fail. Traffic should not shift until the new version is fully healthy. Which deployment policy achieves this?

A) Rolling with Additional Batch  
B) All at Once  
C) Immutable  
D) Rolling

**Answer: C**  
*Explanation:* Immutable deployment launches a new Auto Scaling group with the new version. Health checks run on the new ASG before any traffic is shifted. If health checks fail, only the new ASG is terminated — the existing ASG with the old version continues serving traffic. This provides zero-downtime deployment with immediate rollback capability.

---

**Q4.** A CodeDeploy deployment to EC2 instances is stuck. Some instances failed the BeforeInstall hook, but other instances in the same batch are still running. The team wants failed instances to not affect healthy instances in future batches. What configuration minimizes blast radius?

A) Set MinimumHealthyHosts to 0% so all instances deploy simultaneously  
B) Use a rolling configuration with batch size 25% and enable auto-rollback on DEPLOYMENT_FAILURE  
C) Use All-at-Once deployment to fail fast and retry the whole deployment  
D) Use Blue/Green deployment to keep original instances intact until new instances are healthy

**Answer: D**  
*Explanation:* Blue/Green deployment keeps the original (Blue) instances completely intact while deploying to new (Green) instances. If Green instances fail, Blue instances continue serving traffic with zero impact. The blast radius is 0% — users never see the failed deployment. Option B reduces blast radius to 25% batches but doesn't fully eliminate impact.

---

## 8. Summary / Key Operational Rules

### Deployment Pattern Selection

| Requirement | Recommended Pattern |
|-------------|---------------------|
| Zero downtime + instant rollback | Blue/Green |
| Gradual rollout + auto-rollback | Canary or Linear |
| Cost-sensitive, tolerate brief downtime | Rolling |
| New EC2 instances only, no rollback risk | Immutable (EB) |
| Lambda function updates | CodeDeploy Canary/Linear |
| ECS service updates | ECS Blue/Green with CodeDeploy |

### Must-Remember Facts
- CodeDeploy auto-rollback requires: alarms configured AND `DEPLOYMENT_STOP_ON_ALARM` in AutoRollbackConfiguration
- ECS Blue/Green requires: CodeDeploy + 2 target groups + 2 listeners (production + test)
- Lambda traffic shifting: alias only, not $LATEST
- EB Immutable = new ASG in same environment; EB Blue/Green = new EB environment
- Lifecycle hook failure → deployment marked FAILED → auto-rollback triggers
- `EvaluateTargetHealth: true` on ALB alias records for health-check-driven DNS failover
