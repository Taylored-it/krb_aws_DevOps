# 20 - Auto Scaling Advanced

## 1. Overview

AWS Auto Scaling automatically adjusts the capacity of AWS resources to maintain performance and minimize costs. For DOP-C02, you need deep knowledge of EC2 Auto Scaling, Application Auto Scaling, and how scaling integrates with CI/CD, deployments, and operational practices.

**Auto Scaling types:**
- **EC2 Auto Scaling** — Scales EC2 instances in Auto Scaling Groups (ASGs)
- **Application Auto Scaling** — Scales ECS tasks, DynamoDB, Lambda concurrency, RDS Aurora replicas, SageMaker endpoints
- **AWS Auto Scaling** — Unified console/API for coordinated scaling across multiple services

---

## 2. Deep Dive

### EC2 Auto Scaling Group (ASG) Fundamentals

```
Auto Scaling Group
├── Launch Template (defines instance config)
├── Min capacity: minimum running instances
├── Max capacity: maximum running instances
├── Desired capacity: target running instances
├── Scaling policies
│   ├── Simple scaling
│   ├── Step scaling
│   ├── Target tracking
│   └── Scheduled scaling
├── Health checks (EC2 or ELB)
├── Lifecycle hooks
└── Instance refresh
```

### Launch Templates vs. Launch Configurations

| Feature | Launch Template (current) | Launch Configuration (legacy) |
|---------|--------------------------|-------------------------------|
| Versioning | YES — multiple versions | No |
| Spot + On-Demand mix | YES | No |
| Multiple instance types | YES | No |
| T2 Unlimited | YES | No |
| Instance metadata options | YES | No |
| Recommended | YES | No (deprecated path) |

```yaml
# CloudFormation: Launch Template
MyLaunchTemplate:
  Type: AWS::EC2::LaunchTemplate
  Properties:
    LaunchTemplateName: MyAppLaunchTemplate
    LaunchTemplateData:
      ImageId: !Ref LatestAMI
      InstanceType: t3.medium
      IamInstanceProfile:
        Arn: !GetAtt InstanceProfile.Arn
      SecurityGroupIds:
        - !Ref AppSecurityGroup
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          yum update -y
          /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource MyLaunchTemplate
          /opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource MyASG
      TagSpecifications:
        - ResourceType: instance
          Tags:
            - Key: Name
              Value: !Sub '${AWS::StackName}-app-instance'
      MetadataOptions:
        HttpTokens: required  # Enforce IMDSv2
        HttpEndpoint: enabled
```

### Scaling Policies

**Target Tracking Scaling:**
```yaml
# Scale to maintain 70% CPU utilization
MyScalingPolicy:
  Type: AWS::AutoScaling::ScalingPolicy
  Properties:
    AutoScalingGroupName: !Ref MyASG
    PolicyType: TargetTrackingScaling
    TargetTrackingConfiguration:
      PredefinedMetricSpecification:
        PredefinedMetricType: ASGAverageCPUUtilization
      TargetValue: 70.0
      ScaleInCooldown: 300
      ScaleOutCooldown: 60
      DisableScaleIn: false
```

**Predefined metrics for target tracking:**
- `ASGAverageCPUUtilization`
- `ASGAverageNetworkIn` / `ASGAverageNetworkOut`
- `ALBRequestCountPerTarget`

**Custom metric target tracking:**
```yaml
CustomMetricScaling:
  Type: AWS::AutoScaling::ScalingPolicy
  Properties:
    PolicyType: TargetTrackingScaling
    TargetTrackingConfiguration:
      CustomizedMetricSpecification:
        MetricName: QueueDepth
        Namespace: MyApp/Metrics
        Statistic: Average
        Dimensions:
          - Name: QueueName
            Value: my-sqs-queue
      TargetValue: 5.0  # Keep queue depth at ~5 messages per instance
```

**Step Scaling:**
```yaml
# Different scale amounts based on alarm severity
MyStepScalingPolicy:
  Type: AWS::AutoScaling::ScalingPolicy
  Properties:
    PolicyType: StepScaling
    AdjustmentType: ChangeInCapacity
    StepAdjustments:
      - MetricIntervalLowerBound: 0
        MetricIntervalUpperBound: 20
        ScalingAdjustment: 1   # CPU 70-90%: add 1 instance
      - MetricIntervalLowerBound: 20
        MetricIntervalUpperBound: 40
        ScalingAdjustment: 2   # CPU 90-110%: add 2 instances
      - MetricIntervalLowerBound: 40
        ScalingAdjustment: 3   # CPU >110%: add 3 instances
```

**Scheduled Scaling:**
```yaml
BusinessHoursScale:
  Type: AWS::AutoScaling::ScheduledAction
  Properties:
    AutoScalingGroupName: !Ref MyASG
    ScheduledActionName: ScaleUpForBusinessHours
    Recurrence: "0 8 * * MON-FRI"   # Cron: weekdays at 8 AM UTC
    MinSize: 5
    MaxSize: 20
    DesiredCapacity: 10

NightScale:
  Type: AWS::AutoScaling::ScheduledAction
  Properties:
    AutoScalingGroupName: !Ref MyASG
    ScheduledActionName: ScaleDownAtNight
    Recurrence: "0 20 * * MON-FRI"  # Weekdays at 8 PM UTC
    DesiredCapacity: 2
```

### Lifecycle Hooks

Lifecycle hooks pause instance state transitions to perform custom actions:

```
Launch transition:
Pending → [Pending:Wait] → [Pending:Proceed] → InService
                  ↑
           Lifecycle hook
           (run custom actions)

Terminate transition:
InService → [Terminating:Wait] → [Terminating:Proceed] → Terminated
                     ↑
              Lifecycle hook
              (run cleanup)
```

**Use cases:**
- `autoscaling:EC2_INSTANCE_LAUNCHING` hook: Configure instance before putting in LB
- `autoscaling:EC2_INSTANCE_TERMINATING` hook: Drain connections, backup data, deregister from service discovery

```yaml
# CloudFormation: Lifecycle Hook
MyTerminateHook:
  Type: AWS::AutoScaling::LifecycleHook
  Properties:
    AutoScalingGroupName: !Ref MyASG
    LifecycleHookName: TerminateHook
    LifecycleTransition: autoscaling:EC2_INSTANCE_TERMINATING
    DefaultResult: CONTINUE  # CONTINUE or ABANDON
    HeartbeatTimeout: 300    # 5 minutes to complete action
    NotificationTargetARN: !Ref MyLambdaFunction  # Or SQS
    RoleARN: !GetAtt LifecycleHookRole.Arn
```

**Lambda function for lifecycle hook:**
```python
def handler(event, context):
    # Event comes via SNS or EventBridge
    detail = event.get('detail', event)  # EventBridge format
    lifecycle_action_token = detail['LifecycleActionToken']
    instance_id = detail['EC2InstanceId']
    
    try:
        # Your custom logic
        drain_connections(instance_id)
        backup_state(instance_id)
        
        # Signal completion (CONTINUE = proceed with transition)
        autoscaling.complete_lifecycle_action(
            LifecycleHookName='TerminateHook',
            AutoScalingGroupName=detail['AutoScalingGroupName'],
            LifecycleActionResult='CONTINUE',
            LifecycleActionToken=lifecycle_action_token
        )
    except Exception:
        autoscaling.complete_lifecycle_action(
            LifecycleHookName='TerminateHook',
            AutoScalingGroupName=detail['AutoScalingGroupName'],
            LifecycleActionResult='ABANDON',  # Don't proceed with termination
            LifecycleActionToken=lifecycle_action_token
        )
```

> **Exam trap:** `DefaultResult: CONTINUE` means if the HeartbeatTimeout expires, the instance transition CONTINUES (doesn't block). `DefaultResult: ABANDON` = instance transitions ABORT (instance stays in old state).

### Instance Refresh

Updates all instances in an ASG with new configuration (new AMI, new launch template version):

```yaml
# CloudFormation: Start Instance Refresh
MyASG:
  Type: AWS::AutoScaling::AutoScalingGroup
  Properties:
    LaunchTemplate:
      LaunchTemplateId: !Ref MyLaunchTemplate
      Version: !GetAtt MyLaunchTemplate.LatestVersionNumber
    RefreshPreferences:
      InstanceRefreshStrategy: Rolling
      MinHealthyPercentage: 90  # Keep 90% healthy during refresh
      WarmupTime: 120           # Give new instances 120s to warm up
      SkipMatching: true        # Skip instances already on new launch template version
    CheckpointDelay: 3600       # Pause for 1 hour between checkpoints
    CheckpointPercentages:      # Pause refresh at these percentages
      - 20
      - 50
```

```bash
# Start instance refresh via CLI
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name MyASG \
  --preferences MinHealthyPercentage=90,InstanceWarmupSeconds=120 \
  --strategy Rolling
```

**Rollback (automatic or manual):**
```bash
# Rollback instance refresh
aws autoscaling rollback-instance-refresh \
  --auto-scaling-group-name MyASG
```

### Mixed Instances Policy (Spot + On-Demand)

```yaml
MyASG:
  Type: AWS::AutoScaling::AutoScalingGroup
  Properties:
    MixedInstancesPolicy:
      LaunchTemplate:
        LaunchTemplateSpecification:
          LaunchTemplateId: !Ref MyLaunchTemplate
          Version: $Latest
        Overrides:
          - InstanceType: t3.medium
          - InstanceType: t3.large
          - InstanceType: t3a.medium
          - InstanceType: m5.large
      InstancesDistribution:
        OnDemandBaseCapacity: 2           # Always keep 2 on-demand
        OnDemandPercentageAboveBaseCapacity: 20  # 20% on-demand above base
        SpotAllocationStrategy: price-capacity-optimized
```

### Warm Pools

Pre-initialized instances waiting to be launched into the ASG (reduces launch latency):

```yaml
MyWarmPool:
  Type: AWS::AutoScaling::WarmPool
  Properties:
    AutoScalingGroupName: !Ref MyASG
    MaxGroupPreparedCapacity: 5    # Keep 5 pre-warmed instances
    MinSize: 2                     # Always have 2 ready
    PoolState: Stopped             # Stopped (cheaper) or Running
    InstanceReusePolicy:
      ReuseOnScaleIn: true         # Return scaled-in instances to warm pool
```

### Application Auto Scaling

For services other than EC2:

```yaml
# ECS Service Auto Scaling
ECSScalingTarget:
  Type: AWS::ApplicationAutoScaling::ScalableTarget
  Properties:
    ServiceNamespace: ecs
    ScalableDimension: ecs:service:DesiredCount
    ResourceId: !Sub 'service/${ClusterName}/${ServiceName}'
    MinCapacity: 2
    MaxCapacity: 100
    RoleARN: !GetAtt ECSAutoScalingRole.Arn

ECSScalingPolicy:
  Type: AWS::ApplicationAutoScaling::ScalingPolicy
  Properties:
    PolicyName: ECSTargetTracking
    PolicyType: TargetTrackingScaling
    ScalingTargetId: !Ref ECSScalingTarget
    TargetTrackingScalingPolicyConfiguration:
      PredefinedMetricSpecification:
        PredefinedMetricType: ECSServiceAverageCPUUtilization
      TargetValue: 70.0

# DynamoDB Auto Scaling
DynamoDBScalingTarget:
  Type: AWS::ApplicationAutoScaling::ScalableTarget
  Properties:
    ServiceNamespace: dynamodb
    ScalableDimension: dynamodb:table:ReadCapacityUnits
    ResourceId: !Sub 'table/${MyTable}'
    MinCapacity: 5
    MaxCapacity: 500
```

---

## 3. Configuration & Code Examples

### CodeDeploy + ASG Integration

When CodeDeploy is integrated with an ASG:
- New instances that scale out are automatically deployed to
- The deployment is triggered by the ASG lifecycle hook
- New instances receive the last successful deployment

```yaml
CodeDeployDeploymentGroup:
  Type: AWS::CodeDeploy::DeploymentGroup
  Properties:
    ApplicationName: !Ref CodeDeployApp
    ServiceRoleArn: !GetAtt CodeDeployRole.Arn
    AutoScalingGroups:
      - !Ref MyASG  # Associate ASG with deployment group
    LoadBalancerInfo:
      TargetGroupInfoList:
        - Name: !GetAtt MyTargetGroup.TargetGroupName
    BlueGreenDeploymentConfiguration:
      DeploymentReadyOption:
        ActionOnTimeout: CONTINUE_DEPLOYMENT
      GreenFleetProvisioningOption:
        Action: COPY_AUTO_SCALING_GROUP  # Copy ASG config for green fleet
      TerminateBlueInstancesOnDeploymentSuccess:
        Action: TERMINATE
        TerminationWaitTimeInMinutes: 5
```

---

## 4. DevOps Use Cases

### Use Case 1: Zero-Downtime Blue/Green with ASG
```
Blue ASG: 5 instances, serving 100% traffic
  → CodeDeploy creates Green ASG (copy of Blue)
  → Deploy new code to Green ASG
  → Lifecycle hooks drain Blue instances from ALB
  → Shift traffic to Green
  → Terminate Blue after 5 minutes
```

### Use Case 2: Pre-Warming for Black Friday
```
Scheduled scaling:
  - Nov 29 (Black Friday) 00:00 UTC: set Min=20, Desired=50
  - Nov 29 23:59 UTC: return to Min=5, Desired=10
  - Warm Pool: pre-initialize 10 instances to reduce launch time

Combined with:
  - Target tracking: CPU=60% threshold (lower than normal)
  - Predictive scaling enabled
```

### Use Case 3: SQS-Based Worker Scaling
```
SQS Queue → Worker EC2 ASG
  Custom metric: ApproximateNumberOfMessagesVisible / NumberOfInstances
  Target tracking: keep 10 messages per worker instance
  
When queue builds up: more instances launched
When queue drains: instances terminated (lifecycle hook: finish processing current message)
```

---

## 5. Integration Points

| Service | ASG Integration |
|---------|----------------|
| **ALB/CLB/NLB** | Register/deregister instances automatically |
| **CodeDeploy** | Auto-deploy to new instances on scale-out |
| **CloudWatch** | Scaling policies based on metrics + alarms |
| **SNS** | Lifecycle hook notifications |
| **Lambda** | Lifecycle hook processing |
| **SQS** | Lifecycle hook + custom worker scaling |
| **EventBridge** | ASG lifecycle events (Instance Launch, Terminate) |
| **Systems Manager** | Run commands on instances at scale |

---

## 6. Exam Traps & Tips

### Trap 1: Lifecycle Hook DefaultResult
- `DefaultResult: CONTINUE` = allow transition even if hook times out
- `DefaultResult: ABANDON` = prevent transition if hook times out (instance removed or kept depending on transition type)
- For TERMINATE hooks: ABANDON = instance stays in service; CONTINUE = terminates

### Trap 2: Target Tracking Cooldown
- `ScaleOutCooldown` — Wait time after scale-out before another scale-out
- `ScaleInCooldown` — Wait time after scale-in before another scale-in
- Set scale-out cooldown SHORTER (respond fast to load)
- Set scale-in cooldown LONGER (prevent thrashing)

### Trap 3: Instance Refresh vs. Manual Update
- Instance refresh = rolling update all instances in ASG with new launch template
- If you update a launch template but don't start instance refresh, OLD instances keep running the old config
- New instances use the new launch template; existing instances don't change until replaced

### Trap 4: Warm Pools and Lifecycle Hooks
- Lifecycle hooks fire when instances move from warm pool to ASG (launch transition)
- Warm pool instances can be pre-configured during the wait state

### Trap 5: ASG Health Checks
- **EC2 health check** (default): marks instance unhealthy if EC2 says it's not running
- **ELB health check**: marks instance unhealthy if ELB health check fails
- Must enable ELB health checks on ASG to replace instances that fail LB health checks

---

## 7. Practice Questions

**Q1.** An ASG has a lifecycle hook for the TERMINATING transition with `DefaultResult: CONTINUE` and `HeartbeatTimeout: 300`. A terminating instance doesn't respond to the hook notification. What happens?

A) The instance stays in InService state indefinitely  
B) After 300 seconds, the instance terminates (CONTINUE = proceed with termination)  
C) After 300 seconds, the instance stays in Terminating:Wait state forever  
D) CloudFormation rolls back the instance termination

**Answer: B**  
*Explanation:* `DefaultResult: CONTINUE` means if the HeartbeatTimeout (300 seconds) expires without a response, the lifecycle action defaults to CONTINUE. For a TERMINATING hook, CONTINUE means the instance proceeds to termination. If it were `ABANDON`, the termination would be abandoned (instance would return to InService or be left in an indeterminate state).

---

**Q2.** A production ASG needs to deploy new EC2 instances with a new AMI while keeping 90% of capacity healthy and waiting 2 minutes per instance for warm-up. Which feature handles this?

A) Scheduled scaling with a new launch template version  
B) ASG Instance Refresh with `MinHealthyPercentage: 90` and `InstanceWarmupSeconds: 120`  
C) Manual instance termination and replacement  
D) CodeDeploy blue/green deployment to the ASG

**Answer: B**  
*Explanation:* Instance Refresh is specifically designed for rolling replacement of ASG instances with new launch template configurations (like a new AMI). Setting `MinHealthyPercentage: 90` ensures 90% of capacity stays healthy during the refresh. `InstanceWarmupSeconds: 120` gives each new instance 2 minutes before considering it healthy and proceeding.

---

**Q3.** An SQS-based worker fleet needs to scale based on the number of messages in the queue relative to the number of instances. When there are >10 messages per worker, scale out; when <2, scale in. What type of scaling policy supports this?

A) Simple scaling with CloudWatch alarm  
B) Target tracking scaling with a custom CloudWatch metric (messages-per-instance)  
C) Step scaling with separate scale-out and scale-in alarms  
D) Scheduled scaling based on business hours

**Answer: B**  
*Explanation:* Create a custom CloudWatch metric that calculates ApproximateNumberOfMessagesVisible ÷ ASG DesiredCapacity = messages per instance. Use target tracking scaling with this custom metric targeting 10 messages per instance. Target tracking automatically handles both scale-out (when metric exceeds target) and scale-in (when metric drops below target).

---

**Q4.** A company uses a launch configuration for their ASG (legacy). They want to switch to a launch template to enable mixed Spot/On-Demand instances. What is required?

A) Delete the ASG and recreate with a launch template — no in-place migration  
B) Update the ASG to use a launch template by modifying the `LaunchTemplate` property  
C) Create a new launch template and the ASG will automatically switch  
D) Convert the launch configuration to a launch template using the console wizard

**Answer: B**  
*Explanation:* You can update an existing ASG to use a launch template (in place) by modifying the `LaunchTemplate` property via console, CLI, or CloudFormation. This is a supported operation that doesn't require recreating the ASG. Existing instances continue running on the old configuration; new instances use the launch template.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Launch Templates = current; Launch Configurations = legacy (no mixed instances)
- Scaling policies: Target Tracking (simplest) > Step Scaling (more control) > Simple Scaling (basic)
- Lifecycle hooks: LAUNCHING pause → configure instance; TERMINATING pause → drain/cleanup
- `DefaultResult: CONTINUE` = allow transition on timeout; `ABANDON` = prevent transition
- Instance Refresh = rolling AMI/config update; requires starting manually
- ELB health checks must be enabled on ASG to replace unhealthy instances in ALB
- Target tracking ScaleOutCooldown should be SHORTER than ScaleInCooldown

### Scaling Policy Decision Guide

| Scenario | Scaling Type |
|----------|-------------|
| Maintain target CPU/request rate | Target Tracking |
| Different actions for different alarm thresholds | Step Scaling |
| Known traffic patterns (business hours) | Scheduled Scaling |
| SQS message backlog control | Target Tracking (custom metric) |
| Reduce scaling latency | Warm Pools |
| Cost optimization (Spot mix) | Mixed Instances Policy + Launch Template |
