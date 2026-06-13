# 57 - Common DOP-C02 Exam Scenarios and Traps

## 1. Overview

This file consolidates the most frequently tested scenario patterns and traps on the DOP-C02 exam. These are drawn from all domains and reflect the style of questions you will encounter — multi-service scenarios with one clearly wrong, one tempting wrong, and one correct answer.

**Domains covered:**
- Domain 1: SDLC Automation (22%)
- Domain 2: Configuration Management and IaC (17%)
- Domain 3: Resilient Cloud Solutions (15%)
- Domain 4: Monitoring and Logging (15%)
- Domain 5: Incident and Event Response (14%)
- Domain 6: Security and Compliance (17%)

---

## 2. Domain 1: SDLC Automation Traps

### Trap: CodeDeploy vs. ECS Rolling Update

```
Scenario: "Deploy new container version with zero downtime to ECS"

Wrong: "Use ECS rolling update" if question mentions traffic shifting or hooks
Correct: "Use CodeDeploy with ECS Blue/Green" when:
  - Traffic shifting (canary/linear) needed
  - Lifecycle hooks (BeforeAllowTraffic/AfterAllowTraffic) needed
  - Instant rollback capability required

ECS rolling update (native) is fine when:
  - Simple container update
  - No traffic shifting needed
  - No deployment hooks needed
```

### Trap: Lambda Deployment Strategies

```
Scenario: "Deploy new Lambda version and validate before 100% traffic"

Options:
  A) Update function code (replaces immediately)
  B) Publish version + update alias (no traffic shifting)
  C) Publish version + CodeDeploy Canary10Percent5Minutes config
  D) Publish version + alias + traffic shifting manually

Correct: C — CodeDeploy with canary/linear config provides:
  - Automatic traffic shifting (10% → wait → 100%)
  - Alarm-based rollback (if errors during 10% phase → rollback automatically)
  - No custom traffic shifting code needed

Trap: Option B publishes a version and updates the alias, but does NOT do 
      gradual traffic shifting — it's an instant 100% switch
```

### Trap: CodeBuild Environment Variable Security

```
Scenario: "Store database password used in CodeBuild securely"

Wrong: Store as CodeBuild environment variable (plaintext in build config)
Wrong: Store in S3 and download (unencrypted at rest)
Correct: Store in Secrets Manager or Parameter Store SecureString
         Reference via env var with type SECRETS_MANAGER or PARAMETER_STORE:

  EnvironmentVariables:
    - Name: DB_PASSWORD
      Type: SECRETS_MANAGER
      Value: arn:aws:secretsmanager:us-east-1:123:secret:db-password
      
Key: Type defaults to PLAINTEXT; must explicitly set SECRETS_MANAGER or PARAMETER_STORE
```

### Trap: CodePipeline Artifact Encryption

```
Scenario: "Pipeline deploys to production account; build artifacts stored in S3"

If cross-account deployment:
  → Must use customer-managed KMS key
  → Key policy allows target account
  → S3 bucket policy allows target account's deploy role
  
If same account:
  → S3 SSE-S3 encryption is fine
  → No special KMS setup needed

Trap: Exam may present "encryption not working cross-account" — answer is always 
      "add target account to KMS key policy" not "disable encryption"
```

### Trap: PollForSourceChanges

```
OLD pattern (legacy, still works but not recommended):
  PollForSourceChanges: true  → CodePipeline polls CodeCommit every minute

NEW pattern (recommended):
  PollForSourceChanges: false + EventBridge rule pointing to pipeline
  
When you see "pipeline doesn't start immediately after commit" → 
  check if PollForSourceChanges=true is causing 1-minute delay
  
Fix: Set PollForSourceChanges=false, add EventBridge rule on CodeCommit events
```

---

## 3. Domain 2: Configuration Management and IaC Traps

### Trap: CloudFormation Rollback on Failure

```
Scenario: "CloudFormation update fails; how to get back to working state"

Default behavior:
  Stack update fails → automatic rollback to last stable state
  
When rollback also fails (stuck in UPDATE_ROLLBACK_FAILED):
  → Use "Continue Update Rollback" operation (skip failed resources)
  
Stack CREATION failure:
  Default: DELETE the stack (rollback = delete)
  With --on-failure DO_NOTHING: stack stays, you can inspect resources
  
Trap: "Stack is in ROLLBACK_COMPLETE state" → must DELETE the stack 
      before you can create a new stack with same name
```

### Trap: CloudFormation StackSet Self-Managed vs. Service-Managed

```
Self-managed StackSets:
  - Create AWSCloudFormationStackSetAdministrationRole in management account
  - Create AWSCloudFormationStackSetExecutionRole in EACH target account
  - NO automatic deployment to new accounts
  - Target: specific account IDs

Service-managed StackSets:
  - Organizations handles roles automatically
  - AutoDeployment: Enabled: true → new accounts joining OU get stack
  - Target: OUs or org root
  - Requires trusted access enabled for CloudFormation

Exam trap: "Deploy to all future accounts automatically" → service-managed + AutoDeployment
           "Deploy to specific account IDs" → either self or service-managed (but self is valid)
```

### Trap: AWS CDK vs. CloudFormation

```
CDK advantages over raw CloudFormation:
  - Programming language constructs (loops, conditions)
  - Higher-level abstractions (L2/L3 constructs)
  - Type safety + IDE completion
  - `cdk synth` outputs CloudFormation template
  
CDK is NOT a replacement for CloudFormation — it generates CloudFormation

Exam trap: "Cannot use CloudFormation looping" → use CDK or 
           CloudFormation TRANSFORM with Fn::ForEach (newer feature)
```

### Trap: SSM Parameter Store Hierarchy

```
Hierarchy: /app/env/key

GetParametersByPath: /app/production/ → returns all params under that path
GetParameter: /app/production/db-password → returns single param

Policies (Advanced tier):
  Expiration: auto-delete parameter after date
  ExpirationNotification: EventBridge event before expiration
  NoChangeNotification: EventBridge event if not changed for N days

Trap: Parameter policies only available in Advanced tier (not Standard)
      Standard tier = free; Advanced = $0.05/parameter/month
```

### Trap: Elastic Beanstalk Configuration Files

```
.ebextensions/*.config:
  - Must be in root of source bundle
  - YAML or JSON format
  - Executed during environment creation/update
  - Can install packages, configure files, run commands, set env vars

Platform hooks (newer):
  .platform/hooks/prebuild/ → run before build
  .platform/hooks/predeploy/ → run before deploy
  .platform/hooks/postdeploy/ → run after deploy

Immutable vs. Rolling with batch:
  Immutable: new instances ALWAYS (no updates to existing)
  Rolling with batch: updates existing instances in batches

Trap: Immutable is the SAFEST but MOST EXPENSIVE (double capacity temporarily)
```

---

## 4. Domain 3: Resilient Cloud Solutions Traps

### Trap: Route 53 Failover Without Health Check

```
Critical rule: Failover PRIMARY record MUST have health check
  If PRIMARY has no health check: Route 53 NEVER fails over to SECONDARY
  
Setup:
  PRIMARY:   Routing=Failover, Type=PRIMARY, HealthCheckId=required
  SECONDARY: Routing=Failover, Type=SECONDARY, HealthCheckId=optional

Calculated health check:
  Combines multiple child health checks
  Configure: "X of N child checks must be healthy"
  
CloudWatch alarm-based health check:
  Health check monitors a CloudWatch alarm
  If alarm is ALARM state → health check fails → failover occurs
  Use case: fail over when application metrics degrade (not just TCP)
```

### Trap: Auto Scaling Cooldown During Alarm

```
Scenario: "Instances being launched and terminated rapidly (thrashing)"

Cause: Scale-out alarm triggers, instances launch, then scale-in alarm triggers
       before instances warm up

Fix: 
  1. Increase cooldown period (default 300 seconds)
  2. Add instance warmup period (target tracking policies)
  3. Use step scaling with longer cooldown
  4. Use target tracking (handles this better automatically)

Trap: "Set cooldown to 0" is wrong — makes thrashing worse
      "Set cooldown to 3600" is safe but slows legitimate scaling
```

### Trap: Blue/Green Deployment Rollback Time

```
ECS Blue/Green (via CodeDeploy):
  - Traffic switch is instant (Route 53 or ALB listener update)
  - Rollback: re-route to blue (old) group — INSTANT
  - Old tasks kept running during deployment window (configurable: 1 hour default)
  
CodeDeploy EC2 Blue/Green:
  - Termination of old instances is configurable
  - Default: terminate old instances after 1 hour
  - Rollback: within the 1-hour window → re-route + old instances still exist
  - After window: no rollback to exact old instances (need redeployment)

Trap: "How long can you roll back Blue/Green?" → termination wait time (default 1 hour)
      After original instances terminated → rollback requires new deployment
```

### Trap: RDS Multi-AZ vs. Read Replica

```
Multi-AZ:
  - Synchronous replication
  - Automatic failover (60-120 seconds)
  - Standby is NOT readable (only for failover)
  - Use for: HA, automatic failover

Read Replica:
  - Asynchronous replication
  - Manual promotion (not automatic failover)
  - IS readable (offload read traffic)
  - Use for: read scaling, analytics

Multi-AZ + Read Replica:
  Can have both simultaneously
  Read replica does NOT provide automatic failover
  
Trap: "Read replica for disaster recovery" → can manually promote
      "Automatic failover" → must be Multi-AZ
```

---

## 5. Domain 4: Monitoring and Logging Traps

### Trap: CloudWatch Memory Metrics

```
EC2 memory utilization: NOT available in CloudWatch by default
EC2 disk space: NOT available by default

Requires CloudWatch Agent:
  - Install on EC2 (via SSM RunCommand or UserData)
  - Configure with memory and disk metrics
  - IAM role: CloudWatchAgentServerPolicy

Once installed: metrics appear under CWAgent namespace
Without agent: only CPU, Network, Disk I/O (NOT disk space, NOT memory)

Trap: "Alarm on memory" without mentioning CloudWatch Agent → answer is wrong
      Correct answer always mentions "install CloudWatch Agent"
```

### Trap: CloudWatch Logs Metric Filters

```
Metric filters only process NEW log events (after filter creation)
Historical log data is NOT processed by metric filters

To analyze historical data:
  → Use CloudWatch Logs Insights (queries historical data)
  → Or export to S3 + Athena

Metric filter limits:
  - Pattern syntax is simple (not full regex)
  - Max 100 metric filters per log group
  - Filter does not affect log storage (logs still stored)

Retention:
  Default = NEVER EXPIRE
  Setting retention ≠ deleting existing data (only affects future)
```

### Trap: X-Ray Sampling

```
Default sampling rule: 1 request/second + 5% of additional requests
100% sampling = expensive for high-throughput services

Custom sampling:
  - Higher rate for specific URLs (e.g., /health = 0%; /checkout = 100%)
  - Apply per service name, method, URL path

Lambda:
  - Always records "first request in invocation" = guaranteed sample
  - Subsequent requests follow sampling rules

Trace retention: 30 days (non-configurable)

Trap: "Why are some traces missing in X-Ray?" → sampling (not a bug)
      Solution: increase sampling rate for that path/service
```

### Trap: CloudWatch Alarms INSUFFICIENT_DATA State

```
Alarm states:
  OK: metric within threshold
  ALARM: metric breaches threshold
  INSUFFICIENT_DATA: not enough data points to evaluate

INSUFFICIENT_DATA is NOT the same as ALARM
An alarm in INSUFFICIENT_DATA does NOT trigger alarm actions (by default)

Treat missing data as:
  - breaching: INSUFFICIENT_DATA → treated as ALARM (conservative)
  - notBreaching: INSUFFICIENT_DATA → treated as OK (permissive)
  - ignore: stay in current state
  - missing: INSUFFICIENT_DATA state (default)

Exam trap: "Alarm not triggering when instance stops" → 
           instance stops → no metric data → INSUFFICIENT_DATA (not ALARM)
Fix: Set "treat missing data as breaching"
```

---

## 6. Domain 5: Incident and Event Response Traps

### Trap: EventBridge vs. CloudWatch Events

```
CloudWatch Events and EventBridge are the SAME service
Amazon EventBridge was renamed from Amazon CloudWatch Events

However:
  - CloudWatch Events console still exists (legacy)
  - EventBridge has additional features: custom buses, schema registry, partner sources
  - Event patterns and rule syntax are identical
  - Default event bus = same bus used by CloudWatch Events

Exam may say "CloudWatch Events" — treat as EventBridge
```

### Trap: GuardDuty Finding = Detection, Not Action

```
GuardDuty DETECTS threats (findings) but does NOT take action
To automate response:
  GuardDuty finding → EventBridge rule → Lambda (or SSM Automation)

GuardDuty does NOT:
  - Block IPs automatically
  - Quarantine instances automatically
  - Revoke IAM credentials automatically

All of these require custom Lambda triggered by EventBridge

Trap: "GuardDuty blocked the malicious IP" → WRONG
      "EventBridge detected GuardDuty finding → Lambda added IP to WAF IP set" → CORRECT
```

### Trap: Config Remediation Requires SSM Automation

```
Config auto-remediation workflow:
  Non-compliant resource detected
  → Config triggers SSM Automation document
  → SSM Automation fixes the resource

Config CANNOT directly modify resources
Config CAN trigger SSM Automation, which modifies resources

For Lambda-based remediation:
  Config → EventBridge → Lambda (custom remediation)
  (Config's built-in remediation only supports SSM Automation docs)

Trap: "Config Lambda rule" = custom evaluation logic (not remediation)
      "Config remediation" = SSM Automation document execution
```

### Trap: OpsCenter vs. Incident Manager

```
OpsCenter:
  - OpsItems: work items for operational issues
  - Lightweight: no escalation, no chat integration
  - Integrated with Config, Systems Manager, CloudWatch
  - Use for: non-urgent operational tasks

Incident Manager:
  - Full incident lifecycle: detect, respond, resolve
  - Contacts + escalation plans + response plans
  - ChatOps: PagerDuty, Slack, Chime
  - Post-incident analysis
  - Use for: high-severity production incidents

Trap: "On-call rotation and escalation" → Incident Manager
      "Track operational work items" → OpsCenter
```

---

## 7. Domain 6: Security and Compliance Traps

### Trap: SCP vs. IAM Policy

```
SCPs:
  - Applied to OU or account (not users/roles)
  - RESTRICT what IAM can allow (guardrails)
  - Do NOT grant permissions
  - Apply to all principals in account (except management account)
  - Evaluated BEFORE IAM policies

IAM Policies:
  - Applied to users, groups, roles
  - GRANT permissions
  - Subject to SCP restrictions

Scenario: "User has AdministratorAccess but can't create EC2"
  → Likely an SCP denying EC2:RunInstances at account/OU level

Trap: "Grant permission via SCP" → IMPOSSIBLE
      "Add AdministratorAccess to get permission to create EC2" → Wrong if SCP denies it
```

### Trap: KMS Key Policy Required

```
IAM policy alone is NOT sufficient for KMS
Both IAM policy AND KMS key policy must allow the action

Default key policy:
  Allows account root → IAM policies can then grant access
  Without this default → IAM policies have NO EFFECT on KMS

Cross-account KMS:
  Account A has key → Account B wants to use key
  1. Key policy: allow Account B (arn:aws:iam::AccountB:root)
  2. IAM policy in Account B: allow kms:Decrypt etc.
  BOTH required

Trap: "Why can't my Lambda decrypt using KMS?" → 
      Check both Lambda's IAM role policy AND the KMS key policy
```

### Trap: Shield Standard vs. Advanced

```
Shield Standard:
  - FREE, AUTOMATIC, NO SETUP
  - All AWS resources get it by default
  - Layer 3/4 DDoS protection
  - Cannot be disabled

Shield Advanced:
  - $3,000/month PER ORGANIZATION
  - Must explicitly enable
  - Layer 7 (when combined with WAF)
  - 24/7 DRT support
  - Cost protection for DDoS-induced scaling costs

Trap: "Enable DDoS protection" → Shield Standard already on (no action needed)
      "24/7 DRT support for DDoS" → Shield Advanced (paid)
      "DDoS cost protection" → Shield Advanced only
```

### Trap: Firewall Manager Requirements

```
Firewall Manager requires:
  1. AWS Organizations enabled (not just consolidated billing)
  2. Firewall Manager admin account designated
  3. AWS Config enabled in ALL member accounts
  4. Trusted access enabled for Firewall Manager

Without Config:
  Firewall Manager cannot evaluate policy compliance
  
Without Organizations:
  Firewall Manager won't work at all

Trap: "Why is Firewall Manager not applying WAF to new ALBs?" →
      Missing Config in member accounts
      OR RemediationEnabled=false (must be true for auto-apply)
```

### Trap: Inspector vs. GuardDuty for EC2

```
Inspector:
  - Scans for KNOWN VULNERABILITIES (CVEs) in installed software
  - Requires SSM Agent on EC2
  - Produces CVE findings with CVSS scores
  - "Missing patch for CVE-2023-xxxx" type findings

GuardDuty:
  - Behavioral threat detection (unusual activity)
  - Does NOT need agent on EC2
  - Uses VPC Flow Logs, DNS, CloudTrail
  - "EC2 communicating with known C2 server" type findings

Trap: "EC2 instance has an unpatched vulnerability" → Inspector
      "EC2 instance is communicating with malicious IP" → GuardDuty
```

---

## 8. Cross-Domain Scenario Traps

### Trap: "Most Cost-Effective" vs. "Most Automated"

```
Exam often presents both:
  Most cost-effective: usually simpler, less automated
  Most automated: usually more expensive (more services)

"Most automated": EventBridge + Lambda + SSM Automation
"Most cost-effective": Config built-in remediation (SSM) without Lambda

Learn to distinguish which the question asks for:
  "minimize operational overhead" → automation (more services OK)
  "cost-effective" → simpler solution
  "without code changes" → managed service approach
```

### Trap: "Existing Jenkins" Scenarios

```
When question mentions "existing Jenkins":
  Cannot replace Jenkins immediately
  Integrate AWS services with Jenkins:
    - Jenkins deploys using CodeDeploy plugin
    - Jenkins publishes artifacts to S3 or ECR
    - Jenkins triggers CodeDeploy deployments
    
Wrong answer: "Migrate from Jenkins to CodeBuild"
Correct answer: "Keep Jenkins for build, use CodeDeploy for deployment"
```

### Trap: "Minimize Downtime" vs. "Zero Downtime"

```
"Minimize downtime":
  Rolling update is acceptable (some instances down during update)
  
"Zero downtime":
  Must use Blue/Green or Canary
  Must validate before shifting traffic

"Instant rollback":
  Must use Blue/Green (old environment still exists)
  
"Fastest rollback":
  Blue/Green (traffic pointer switch — seconds)
  Rolling: must redeploy old version (minutes to hours)
```

### Trap: Direct S3 Event vs. EventBridge for S3

```
S3 has two notification mechanisms:
  1. S3 Event Notifications → directly to SNS, SQS, Lambda
  2. S3 → EventBridge → any target

Use EventBridge when:
  - Multiple targets needed (not possible with direct S3 notifications to one target)
  - Rich event filtering needed
  - Archive/replay needed
  - Cross-account event bus needed

Use direct S3 Event Notifications when:
  - Single target (SNS/SQS/Lambda)
  - Simpler setup, lower latency

Trap: "S3 upload → trigger Lambda AND SQS" → EventBridge (not S3 direct, which can only go to one type)
      Actually S3 can have multiple notification configs, but EventBridge is cleaner for complex routing
```

---

## 9. Summary: Master Trap List

### Quick Reference — Common Wrong Answers and Why

| Wrong Answer | Why Wrong | Correct Answer |
|-------------|-----------|----------------|
| "Shield protects against SQL injection" | Shield = DDoS; SQL injection = WAF | WAF with SQLi managed rule |
| "Config grants permissions" | Config = detection/compliance; not IAM | IAM policies grant permissions |
| "SCP grants AdministratorAccess" | SCPs restrict, never grant | IAM policies grant; SCPs restrict |
| "Lambda metrics include memory by default" | Only default CloudWatch metrics | Requires CloudWatch Agent |
| "GuardDuty auto-blocks malicious IPs" | GuardDuty only detects | EventBridge + Lambda does blocking |
| "Read replica for auto-failover" | Read replica = manual promotion | Multi-AZ for automatic failover |
| "CloudTrail real-time alerts" | CloudTrail → S3 is delayed | CloudTrail → CloudWatch Logs → metric filter → alarm |
| "Artifact downloads AWS compliance certs" | Partially correct | Artifact downloads AWS's certs; customer needs their own audit |
| "KMS IAM policy alone is sufficient" | KMS needs key policy too | Both IAM policy AND key policy |
| "Firewall Manager works without Config" | Config is required | Enable Config in all member accounts first |
| "Parameter Store auto-rotates secrets" | No built-in rotation | Secrets Manager for auto-rotation |
| "NACL tracks connection state" | NACLs are stateless | Security Groups are stateful |
| "Route 53 fails over without health check" | Primary needs health check | Must attach health check to primary record |
| "Stack in ROLLBACK_COMPLETE can be updated" | Must delete first | Delete and recreate the stack |
