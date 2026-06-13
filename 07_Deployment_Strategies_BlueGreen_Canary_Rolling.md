# 07 - Deployment Strategies: Blue/Green, Canary, Rolling

## 1. Overview

Deployment strategies define **how new application versions are released** to production. The right strategy balances speed, risk, cost, and rollback capability. This is one of the most heavily tested topics on the DOP-C02 exam.

**Core strategies:**
- **All-at-Once (In-Place)** — Replace everything simultaneously
- **Rolling** — Replace instances in batches
- **Rolling with Additional Batch** — Add new instances before replacing
- **Immutable** — Launch entirely new instances, then swap
- **Blue/Green** — Run two environments in parallel, switch traffic
- **Canary** — Gradually shift traffic percentage
- **Linear** — Shift traffic at fixed intervals

---

## 2. Deep Dive

### Strategy Comparison Matrix

| Strategy | Downtime | Rollback Speed | Cost | Deployment Speed | Risk |
|----------|----------|----------------|------|-----------------|------|
| All-at-Once | Yes | Slow (re-deploy) | Low | Fastest | High |
| Rolling | Reduced | Medium | Same | Medium | Medium |
| Rolling + Extra Batch | None | Medium | Slightly higher | Medium | Low-Medium |
| Immutable | None | Fast | 2x during deploy | Slow | Low |
| Blue/Green | None | Fastest (DNS/LB swap) | 2x during deploy | Medium | Very Low |
| Canary | None | Fast (route back) | Slightly higher | Controlled | Very Low |
| Linear | None | Fast (route back) | Slightly higher | Controlled | Very Low |

---

### Strategy 1: All-at-Once (In-Place)

```
Before:    [v1] [v1] [v1] [v1]
Deploy:    Stop all → Deploy v2 → Start all
After:     [v2] [v2] [v2] [v2]
```

- **Downtime:** YES — brief service interruption
- **Use when:** Dev/test environments, non-critical apps, acceptable downtime
- **AWS implementation:** CodeDeploy `AllAtOnce`, Elastic Beanstalk "All at once"

---

### Strategy 2: Rolling

```
Before:    [v1] [v1] [v1] [v1]
Batch 1:   [v2] [v2] [v1] [v1]  <-- 50% still on v1
Batch 2:   [v2] [v2] [v2] [v2]  <-- complete
```

- **Downtime:** No (instances stay in LB rotation)
- **Capacity:** Reduced during deployment (if removing instances from LB per batch)
- **Use when:** Gradual rollout, reduced capacity acceptable
- **AWS implementation:** Elastic Beanstalk "Rolling", CodeDeploy `HalfAtATime`/`OneAtATime`

> **Exam trap:** During a rolling deployment, some users see v1 and some see v2. If your app isn't backward compatible, this causes issues.

---

### Strategy 3: Rolling with Additional Batch

```
Before:    [v1] [v1] [v1] [v1]  (4 instances)
+Batch:    [v1] [v1] [v1] [v1] [v2] [v2]  (add batch of 2 new v2)
Rolling:   [v2] [v2] [v2] [v2] [v2] [v2]  (replace v1 with v2 over time)
Final:     [v2] [v2] [v2] [v2]  (remove extra batch)
```

- **Downtime:** No
- **Capacity:** Maintained at 100% throughout deployment
- **Extra cost:** Extra instances during deployment
- **Use when:** Need full capacity during deployment
- **AWS implementation:** Elastic Beanstalk "Rolling with additional batch"

---

### Strategy 4: Immutable

```
Before:    [v1] [v1] [v1] [v1]  (in existing ASG)

Deploy:    New temp ASG: [v2] (launch 1 instance)
           Run health checks on single v2 instance
           If healthy: scale to full count in new ASG
           Swap: move new instances to original ASG
           Terminate old v1 instances

After:     [v2] [v2] [v2] [v2]  (new instances)
```

- **Downtime:** No
- **Cost:** ~2x during deployment (two sets of instances briefly)
- **Rollback:** Terminate new instances (old v1 still running)
- **Use when:** High confidence in deployment, no tolerance for mixed versions
- **AWS implementation:** Elastic Beanstalk "Immutable"

---

### Strategy 5: Blue/Green

```
BLUE (current production):
  ALB --> [v1] [v1] [v1] [v1]

Prepare GREEN:
  Deploy v2 to separate environment
  [v2] [v2] [v2] [v2] (no traffic)

Validate:
  Run smoke tests against Green environment

Swap (DNS or LB):
  ALB --> [v2] [v2] [v2] [v2]  (now receiving 100% traffic)
  Keep Blue warm for quick rollback

Rollback:
  ALB --> [v1] [v1] [v1] [v1]  (swap back in seconds)
```

- **Downtime:** None (atomic traffic switch)
- **Rollback:** Instant (switch traffic back)
- **Cost:** 2x infrastructure cost (both environments running)
- **Use when:** Critical applications, zero-downtime requirement, fast rollback needed

**Blue/Green traffic switching methods:**
1. **DNS swap (Route 53)** — Update DNS record to point to Green ALB/IP
   - Latency: DNS TTL (minutes)
   - Use: Any compute type
2. **Load Balancer listener swap** — Update ALB target group
   - Latency: Seconds
   - Use: EC2, ECS behind ALB
3. **Auto Scaling Group swap** — Swap which ASG is in the ALB target group
   - Use: EC2 with ASG

---

### Strategy 6: Canary

```
Start:     100% → v1
Canary:     90% → v1,  10% → v2  (monitor errors/latency)
Full:         0% → v1, 100% → v2  (if canary healthy)
Rollback:  100% → v1, re-route all traffic back
```

- Traffic incrementally shifted, not all at once
- Monitor metrics during canary window
- If metrics are bad → rollback immediately
- **Best for:** High-risk changes, detecting regressions early

**Canary percentages:**
- 10% → 100% (two-step canary)
- 5% → 25% → 50% → 100% (multi-step canary)

**AWS implementations:**
- **CodeDeploy Lambda:** `LambdaCanary10Percent5Minutes` (10% for 5 min, then 100%)
- **CodeDeploy ECS:** `ECSCanary10Percent5Minutes`
- **ALB weighted target groups:** Route 10% to new TG, 90% to old TG
- **Route 53 weighted routing:** Split DNS traffic by weight

---

### Strategy 7: Linear

```
t=0min:    90% → v1, 10% → v2
t=1min:    80% → v1, 20% → v2
t=2min:    70% → v1, 30% → v2
...
t=9min:    10% → v1, 90% → v2
t=10min:    0% → v1, 100% → v2
```

- Steady, predictable traffic shift
- `CodeDeployDefault.LambdaLinear10PercentEvery1Minute`
- More gradual than canary (canary has a "long hold" then jumps to 100%)

---

### Service-Specific Strategy Support

#### Elastic Beanstalk Deployment Policies

| Policy | Description |
|--------|-------------|
| All at once | Fastest, has downtime |
| Rolling | Batches, reduced capacity |
| Rolling with additional batch | No capacity reduction |
| Immutable | New instances, safest |
| Traffic splitting | Canary-style (% based) |
| Blue/Green | Manual via Swap Environment URLs |

**Elastic Beanstalk Blue/Green:**
- Actually implemented as "Swap Environment URLs" (CNAME swap)
- Two EB environments: Blue (production URL) and Green (staging URL)
- After testing Green, swap CNAMEs → Green becomes production
- Blue becomes staging, can be terminated or kept for rollback

> **Exam trap:** Elastic Beanstalk Blue/Green is a CNAME swap (DNS-based), not an instant atomic switch. DNS propagation takes time (though low TTL helps).

#### CodeDeploy Deployment Types

| Platform | In-Place | Blue/Green |
|----------|----------|-----------|
| EC2/On-Prem | Yes | Yes (requires ALB) |
| Lambda | No | Yes (alias traffic shifting) |
| ECS | No | Yes (task set + ALB) |

#### ECS Deployment Strategies (native, without CodeDeploy)

ECS services have built-in deployment controls:
```yaml
DeploymentConfiguration:
  MaximumPercent: 200      # Can run 2x tasks during deployment
  MinimumHealthyPercent: 50 # Must maintain 50% healthy at minimum
DeploymentController:
  Type: ECS  # or EXTERNAL or CODE_DEPLOY
```

- `MaximumPercent: 200, MinimumHealthyPercent: 100` = Rolling with additional capacity
- `MaximumPercent: 100, MinimumHealthyPercent: 0` = Stop all, start all (downtime)

---

## 3. Configuration & Code Examples

### Elastic Beanstalk Rolling with Additional Batch (ebextensions)

```yaml
# .ebextensions/deploy.config
option_settings:
  aws:elasticbeanstalk:command:
    DeploymentPolicy: RollingWithAdditionalBatch
    BatchSizeType: Percentage
    BatchSize: 25
    IgnoreHealthCheck: false
    HealthCheckSuccessThreshold: Ok
```

### CloudFormation: ALB Weighted Target Groups (Canary)

```yaml
# Listener rule with weighted routing
ListenerRule:
  Type: AWS::ElasticLoadBalancingV2::ListenerRule
  Properties:
    ListenerArn: !Ref ProdListener
    Priority: 1
    Conditions:
      - Field: path-pattern
        Values: ['/*']
    Actions:
      - Type: forward
        ForwardConfig:
          TargetGroups:
            - TargetGroupArn: !Ref BlueTargetGroup
              Weight: 90
            - TargetGroupArn: !Ref GreenTargetGroup
              Weight: 10
          TargetGroupStickinessConfig:
            Enabled: true
            DurationSeconds: 3600
```

### CodeDeploy Lambda Canary Deployment

```yaml
# appspec.yml for Lambda canary deployment
version: 0.0
Resources:
  - MyLambdaFunction:
      Type: AWS::Lambda::Function
      Properties:
        Name: !Ref FunctionName
        Alias: live
        CurrentVersion: !Ref CurrentVersion
        TargetVersion: !Ref NewVersion

Hooks:
  BeforeAllowTraffic: !Sub 'arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:pre-traffic-check'
  AfterAllowTraffic: !Sub 'arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:post-traffic-check'
```

```yaml
# CloudFormation: CodeDeploy deployment group for Lambda canary
LambdaDeploymentGroup:
  Type: AWS::CodeDeploy::DeploymentGroup
  Properties:
    ApplicationName: !Ref LambdaApplication
    DeploymentGroupName: canary-deployment-group
    ServiceRoleArn: !GetAtt CodeDeployRole.Arn
    DeploymentConfigName: CodeDeployDefault.LambdaCanary10Percent5Minutes
    AutoRollbackConfiguration:
      Enabled: true
      Events:
        - DEPLOYMENT_FAILURE
        - DEPLOYMENT_STOP_ON_ALARM
    AlarmConfiguration:
      Enabled: true
      Alarms:
        - Name: !Ref LambdaErrorRateAlarm
```

### Route 53 Weighted Routing for Blue/Green

```yaml
BlueRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: api.example.com
    Type: A
    SetIdentifier: Blue
    Weight: 0      # 0 = no traffic during green deployment
    AliasTarget:
      DNSName: !GetAtt BlueALB.DNSName
      HostedZoneId: !GetAtt BlueALB.CanonicalHostedZoneID

GreenRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: api.example.com
    Type: A
    SetIdentifier: Green
    Weight: 100    # All traffic to green
    AliasTarget:
      DNSName: !GetAtt GreenALB.DNSName
      HostedZoneId: !GetAtt GreenALB.CanonicalHostedZoneID
```

---

## 4. DevOps Use Cases

### Use Case 1: High-Availability API with Canary Releases
```
Production: Lambda function behind API Gateway
Deployment:
  1. Deploy new Lambda version
  2. CodeDeploy shifts 10% traffic to new version (canary)
  3. Monitor 5 minutes: error rate, latency
  4. If CloudWatch alarm triggers → automatic rollback to old version
  5. If healthy → shift remaining 90% traffic
```

### Use Case 2: Zero-Downtime ECS Service Update
```
Current: Blue task set (v1) serving 100% traffic via ALB
Deploy:
  1. CodeDeploy creates Green task set (v2)
  2. Routes test traffic to port 8080 (test listener)
  3. AfterAllowTestTraffic hook: run integration tests against port 8080
  4. If tests pass: shift 100% production traffic (port 443) to Green
  5. Blue task set deregistered after 5 minutes
  6. Blue task set terminated (or kept for quick rollback)
```

### Use Case 3: Elastic Beanstalk Immutable Deployment for Database Migrations
```
Problem: Rolling deployments with DB migrations can cause v1/v2 compatibility issues
Solution:
  1. Use Immutable deployment policy
  2. All new v2 instances deploy simultaneously
  3. DB migration runs once (not per-instance)
  4. If migration fails: terminate new instances, old v1 intact
  5. If success: old instances terminated
```

---

## 5. Integration Points

| Strategy | Key AWS Services |
|----------|----------------|
| Blue/Green (EC2) | CodeDeploy, ALB, Auto Scaling |
| Blue/Green (Lambda) | CodeDeploy, Lambda Aliases, CloudWatch Alarms |
| Blue/Green (ECS) | CodeDeploy, ECS, ALB (dual listeners) |
| Blue/Green (EB) | Elastic Beanstalk (CNAME swap) |
| Canary | CodeDeploy, ALB weighted target groups, Route 53 weighted |
| Linear | CodeDeploy Lambda/ECS deployment configs |
| Rolling | Elastic Beanstalk, ECS native deployment, CodeDeploy |

---

## 6. Exam Traps & Tips

### Trap 1: EB Blue/Green = CNAME Swap (Not Instant)
- Elastic Beanstalk Blue/Green uses **CNAME swap** (DNS-based)
- DNS propagation takes time (~seconds to minutes based on TTL)
- NOT the same as instant atomic ALB listener swap
- Some clients may still hit the old environment during TTL propagation

### Trap 2: Lambda/ECS = Always Blue/Green in CodeDeploy
- You **cannot** do in-place deployments for Lambda or ECS via CodeDeploy
- Lambda: traffic split via alias weights
- ECS: task set replacement with ALB
- The question "what deployment type does CodeDeploy use for Lambda" = Blue/Green

### Trap 3: Rolling Deployment Mixed Versions
- During rolling deployment, users can hit v1 OR v2 instances
- If v1 and v2 have incompatible APIs or database schemas, this causes errors
- Solution: Use Blue/Green to avoid mixed versions, OR design for backward compatibility

### Trap 4: Canary vs Linear
- **Canary:** Hold at X% for N minutes, then jump to 100%
- **Linear:** Gradually increase by X% every N minutes until 100%
- Both support CloudWatch Alarm rollback
- Linear is smoother but takes longer; canary is faster once the window passes

### Trap 5: Minimum Healthy Hosts
- CodeDeploy EC2 deployment: `minimumHealthyHosts` determines capacity during deployment
- If set to 100% with `OneAtATime` → deploy to 1 instance at a time but maintain full LB capacity
- If set to 75% with `HalfAtATime` → deploy to 25% at a time

### Trap 6: EB Traffic Splitting ≠ Blue/Green
- EB "Traffic splitting" = canary-style (% of traffic to new version)
- EB "Blue/Green" = CNAME swap between two EB environments
- These are different deployment policies in EB

### Tip: Rollback Speed Comparison
```
Fastest rollback:  Blue/Green (ALB swap = seconds)
Fast rollback:     Canary (shift % back)
Slower rollback:   Rolling (re-deploy old version)
Slowest rollback:  All-at-Once (redeploy everything)
```

---

## 7. Practice Questions

**Q1.** A company runs a critical e-commerce application on EC2 instances behind an ALB. They need a deployment strategy that: (1) requires no downtime, (2) allows instant rollback, (3) validates the new version before shifting traffic. Which strategy is MOST appropriate?

A) Rolling deployment with `CodeDeployDefault.OneAtATime`  
B) Elastic Beanstalk "All at once" with health checks  
C) Blue/Green deployment using CodeDeploy with an ALB  
D) Immutable deployment with a new Auto Scaling Group

**Answer: C**  
*Explanation:* Blue/Green deployment with CodeDeploy and an ALB satisfies all requirements: (1) No downtime — traffic only shifts after validation; (2) Instant rollback — shift traffic back to Blue in seconds; (3) Pre-traffic validation via `BeforeAllowTraffic` and `AfterAllowTraffic` lifecycle hooks. Immutable deployment (D) doesn't provide instant rollback since old instances may be terminated.

---

**Q2.** A team uses CodeDeploy to deploy a Lambda function with `LambdaCanary10Percent5Minutes`. After the 10% canary deployment, a CloudWatch Alarm detects an increased error rate. What happens?

A) CodeDeploy waits for the 5-minute window to complete, then rolls back  
B) CodeDeploy immediately stops the canary and rolls back the traffic to the previous version  
C) CodeDeploy shifts 100% traffic to the new version and marks the deployment as failed  
D) CodeDeploy sends an SNS notification and waits for manual intervention

**Answer: B**  
*Explanation:* When a CloudWatch Alarm configured in the CodeDeploy deployment group triggers during the canary window, CodeDeploy immediately stops the deployment and rolls back — shifting all traffic back to the previous version (100% to old version). This is the key advantage of canary + CloudWatch Alarm: automatic detection and rollback during the small-exposure window.

---

**Q3.** An application uses Elastic Beanstalk and requires a deployment that: maintains full application capacity throughout, launches new instances with the new version before terminating old ones, and supports quick rollback by terminating new instances if they fail health checks. Which deployment policy should be used?

A) Rolling  
B) Rolling with Additional Batch  
C) Immutable  
D) Blue/Green (Swap Environment URLs)

**Answer: C**  
*Explanation:* Immutable deployment launches new instances with the new version while old instances remain running. Rollback means terminating the new instances (old ones still serve traffic). It maintains full capacity (old instances continue serving) during deployment. This is different from "Rolling with Additional Batch" which does rolling replacement while temporarily having extra instances.

---

**Q4.** A DevOps team is deploying a new version of an ECS service. They want to: route 10% of production traffic to the new version, monitor metrics for 5 minutes, then shift 100% if healthy. Which deployment configuration achieves this?

A) ECS deployment with `MaximumPercent: 110, MinimumHealthyPercent: 100`  
B) CodeDeploy with `ECSCanary10Percent5Minutes` deployment configuration  
C) Route 53 weighted routing between two ECS service URLs  
D) ALB with sticky sessions and 10% weight on the new target group

**Answer: B**  
*Explanation:* `CodeDeployDefault.ECSCanary10Percent5Minutes` is the built-in CodeDeploy configuration that routes 10% of production traffic to the new ECS task set for 5 minutes, then shifts 100% if the canary is healthy. CloudWatch Alarms can trigger automatic rollback during the 5-minute window.

---

**Q5.** An Elastic Beanstalk environment uses "Blue/Green" deployment via CNAME swap. After swapping, some users are still hitting the old environment. What is the most likely cause?

A) The ALB didn't update its listener rules  
B) DNS TTL caching is causing some clients to resolve the old CNAME  
C) The Elastic Beanstalk health check failed on the new environment  
D) The CNAME swap requires manual CloudFormation stack update

**Answer: B**  
*Explanation:* Elastic Beanstalk Blue/Green uses DNS CNAME swap, which is subject to DNS TTL caching. Clients with cached DNS records continue hitting the old environment until the TTL expires. This is the inherent limitation of DNS-based traffic switching. To minimize this, reduce the TTL before performing the swap.

---

**Q6.** A company needs to deploy to a fleet of 200 EC2 instances with the requirement that no more than 25% of instances are unavailable at any time. Which CodeDeploy deployment configuration achieves this?

A) `CodeDeployDefault.OneAtATime`  
B) `CodeDeployDefault.HalfAtATime`  
C) A custom deployment configuration with `minimumHealthyHosts: {value: 75, type: FLEET_PERCENT}`  
D) `CodeDeployDefault.AllAtOnce` with health checks enabled

**Answer: C**  
*Explanation:* A custom CodeDeploy deployment configuration with `minimumHealthyHosts` set to 75% of the fleet ensures that at least 75% of instances remain healthy at all times, meaning no more than 25% are unavailable. The built-in `HalfAtATime` would allow 50% to be unavailable, which doesn't meet the requirement.

---

## 8. Summary / Key Operational Rules

### Strategy Selection Guide

```
Require zero downtime?
  No → All-at-Once (simplest, fastest)
  Yes → Continue...

Need instant rollback?
  Yes → Blue/Green (fastest rollback, highest cost)
  No → Continue...

Need gradual exposure?
  Yes → Canary or Linear
  No → Continue...

Lambda/ECS? → Always Blue/Green (CodeDeploy)
EC2 + capacity constraints? → Rolling with Additional Batch or Immutable
EB simple apps? → Immutable (safest) or Rolling with Additional Batch
```

### Deployment Strategy Quick Reference

| AWS Service | Available Strategies |
|-------------|---------------------|
| **CodeDeploy EC2** | In-Place (All/Half/One), Blue/Green |
| **CodeDeploy Lambda** | Canary, Linear, AllAtOnce (all Blue/Green) |
| **CodeDeploy ECS** | Canary, Linear, AllAtOnce (all Blue/Green) |
| **Elastic Beanstalk** | All-at-Once, Rolling, Rolling+Batch, Immutable, Traffic Splitting, B/G (CNAME) |
| **ECS Native** | Rolling (MaximumPercent + MinimumHealthyPercent) |
| **Lambda + API Gateway** | Weighted alias routing (manual or via CodeDeploy) |
| **Route 53** | Weighted routing (any compute type) |

### Must-Remember Facts
- Lambda/ECS with CodeDeploy = **always Blue/Green** (no in-place)
- EB Blue/Green = **CNAME swap** (DNS-based, not instant)
- EB Immutable = **new instances** launched before old ones terminated
- Canary = X% for N minutes, then jump to 100%
- Linear = increase by X% every N minutes
- CloudWatch Alarms = automatic rollback trigger for Canary/Linear
- Rolling + mixed versions = backward compatibility required
