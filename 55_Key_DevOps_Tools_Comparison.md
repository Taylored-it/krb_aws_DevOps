# 55 - Key DevOps Tools Comparison

## 1. Overview

The DOP-C02 exam frequently tests your ability to choose the RIGHT AWS service for a given scenario. This reference file provides comparison tables across all major DevOps service categories so you can quickly identify the correct tool under exam pressure.

**Categories covered:**
- Deployment tools comparison
- CI/CD build tools
- Secret/configuration storage
- Monitoring and observability
- Security scanning tools
- Logging destinations
- Notification and event routing
- Container orchestration
- Database deployment patterns

---

## 2. Deep Dive

### Deployment Tools Comparison

| Criteria | CodeDeploy | CloudFormation | Elastic Beanstalk | ECS/Fargate | Lambda Versions |
|----------|-----------|----------------|-------------------|-------------|-----------------|
| **What it deploys** | Application code (EC2, Lambda, ECS) | Infrastructure + code | Full environment (infra + code) | Container workloads | Serverless functions |
| **Blue/Green** | Yes (EC2, Lambda, ECS) | Yes (via CodeDeploy) | Yes (immutable) | Yes (via CodeDeploy) | Yes (via aliases) |
| **Rollback** | Automatic (alarm-based) | Stack rollback | Environment swap | Redeploy | Alias pointer |
| **Zero-downtime** | Yes (all-at-once risky; use B/G) | Depends on resource | Yes | Yes | Yes |
| **IaC** | No | Yes | Partial | No | No |
| **Target audience** | Application teams | Platform/infra | Full-stack devs | Container teams | Serverless teams |

### CodeDeploy Deployment Configuration Comparison

| Config | Description | Use Case |
|--------|-------------|----------|
| `CodeDeployDefault.AllAtOnce` | Deploy to all at once | Fast, risky; dev/test only |
| `CodeDeployDefault.HalfAtATime` | 50% of fleet at a time | Balanced speed/safety |
| `CodeDeployDefault.OneAtATime` | One instance at a time | Slowest, safest |
| `Linear10PercentEvery1Minute` | Lambda: 10% per minute | 10 minutes to full rollout |
| `Canary10Percent5Minutes` | Lambda: 10% for 5min, then 90% | Quick canary validation |
| Custom | Define own min healthy % | Org-specific SLA requirements |

### CI/CD Build Tools Comparison

| Feature | CodeBuild | Jenkins | GitHub Actions | GitLab CI |
|---------|-----------|---------|----------------|-----------|
| **Infrastructure** | Fully managed | Self-managed EC2 | GitHub managed | GitLab managed |
| **Cost model** | Pay per build minute | Always-on EC2 cost | Minutes per month free, then paid | Similar to GitHub |
| **AWS integration** | Native (IAM, VPC, ECR) | Via plugins + IAM roles | Via OIDC federation | Via OIDC federation |
| **Scaling** | Automatic | Manual (configure agents) | Automatic | Automatic |
| **VPC support** | Yes (run in private subnet) | Yes (EC2 in VPC) | Self-hosted runners | Self-hosted runners |
| **Exam preference** | AWS native → prefer this | "Existing Jenkins" scenario | "GitHub Actions" scenario | Not typically tested |

### Secret and Configuration Storage Comparison

| Feature | Secrets Manager | Parameter Store Standard | Parameter Store Advanced | Environment Variables |
|---------|----------------|--------------------------|--------------------------|----------------------|
| **Cost** | $0.40/secret/month + API | Free | $0.05/parameter/month | Free |
| **Auto-rotation** | Yes (built-in + custom Lambda) | No | No | No |
| **Encryption** | Always KMS | Optional KMS | Optional KMS | Optional KMS |
| **Max size** | 64KB | 4KB | 8KB | Varies |
| **Versioning** | Yes (AWSCURRENT/AWSPREVIOUS) | Yes | Yes | No |
| **Cross-account** | Yes | No | No | No |
| **Use case** | Database passwords, API keys | Config values, feature flags | Large configs, parameter policies | Simple non-sensitive config |
| **CloudFormation dynamic** | `{{resolve:secretsmanager:...}}` | `{{resolve:ssm:...}}` | `{{resolve:ssm:...}}` | Inline value |

### Monitoring and Observability Comparison

| Tool | What It Monitors | Data Type | Key Use Case |
|------|-----------------|-----------|--------------|
| **CloudWatch Metrics** | AWS service + custom app metrics | Time-series numbers | Alarms, dashboards, auto-scaling |
| **CloudWatch Logs** | Log files, application output | Text log events | Centralized logging, metric filters |
| **CloudWatch Synthetics** | Synthetic user flows (scripted) | Pass/fail + timing | Proactive availability monitoring |
| **CloudWatch RUM** | Real user sessions in browser | User experience data | Actual UX performance |
| **X-Ray** | Distributed traces | Request traces + spans | Latency debugging, service map |
| **CloudTrail** | API calls to AWS | Management/data events | Security audit, who changed what |
| **VPC Flow Logs** | Network packets | Accept/reject + metadata | Network security, bandwidth analysis |
| **Inspector** | CVEs in code/containers/EC2 | Vulnerability findings | Security scanning |
| **GuardDuty** | Threat detection (ML) | Security findings | Anomaly and attack detection |

### Logging Destination Comparison

| Destination | Latency | Cost | Best For | Searchable? |
|------------|---------|------|----------|-------------|
| **CloudWatch Logs** | Near-real-time | Storage + ingestion costs | Operational logs, metric filters, alarms | Yes (Logs Insights) |
| **S3** | Buffer (60s-15min via Firehose) | Cheapest storage | Long-term archival, Athena analysis | Yes (Athena) |
| **Kinesis Data Streams** | Milliseconds | Per shard per hour | Real-time processing, fan-out | No (need consumer) |
| **Kinesis Firehose** | 60s-900s buffer | Per GB ingested | S3/Redshift/OpenSearch delivery | No (delivery only) |
| **OpenSearch Service** | Near-real-time | Cluster cost | Full-text search, Kibana dashboards | Yes (full-text) |
| **DynamoDB** | Milliseconds | Per RCU/WCU | Custom log processing | Yes (table scans) |

### Security Services Comparison

| Service | Role | Data Source | Response |
|---------|------|-------------|----------|
| **GuardDuty** | Threat detection | CloudTrail, VPC Flow Logs, DNS | Findings → EventBridge |
| **Security Hub** | Findings aggregation + posture | GuardDuty, Inspector, Macie, Config | Compliance score + EventBridge |
| **Inspector** | Vulnerability scanning | ECR images, EC2 OS, Lambda functions | CVE findings → EventBridge |
| **Macie** | Data classification | S3 objects | Sensitive data findings |
| **Detective** | Investigation | GuardDuty findings + sources | Behavior graphs, investigation |
| **Config** | Configuration compliance | Resource configuration history | Compliance status + remediation |
| **IAM Access Analyzer** | Access analysis | IAM policies, resource policies | External access findings |

### Notification and Event Routing Comparison

| Service | Use Case | Subscribers | Filtering |
|---------|----------|-------------|-----------|
| **SNS** | Fan-out notifications | Email, SQS, Lambda, HTTP, SMS | By message attributes |
| **SQS** | Queue for async processing | One consumer group | By message attributes |
| **EventBridge** | Event routing with pattern matching | 20+ target types | Rich event pattern matching |
| **EventBridge Pipes** | Point-to-point with enrichment | Single target | Filtering + enrichment |
| **Step Functions** | Workflow orchestration | AWS services | State machine logic |
| **Kinesis** | Real-time streaming | Multiple consumers | Shard-based |

### Container Orchestration Comparison

| Feature | ECS (Fargate) | ECS (EC2) | EKS (Fargate) | EKS (EC2) |
|---------|---------------|-----------|----------------|-----------|
| **Control plane** | AWS managed | AWS managed | AWS managed | AWS managed |
| **Data plane** | AWS managed | You manage EC2 | AWS managed | You manage EC2 |
| **Cost** | Pay per vCPU/memory | EC2 instance cost | Pay per vCPU/memory + cluster fee | EC2 + cluster fee |
| **Kubernetes** | No | No | Yes | Yes |
| **Burst scaling** | Fast | Slow (EC2 provision) | Fast | Slow |
| **Exam trigger** | "managed containers" | "EC2 flexibility needed" | "existing Kubernetes" | "K8s + EC2 control" |

### Deployment Strategy Decision Matrix

```
Question: "How do I deploy with zero downtime?"
  → Multiple strategies work; pick based on constraints:

Blue/Green:
  ✓ Instant rollback
  ✓ Zero downtime
  ✗ Double capacity cost during deployment
  Use when: cost OK, rollback speed critical, traffic shift needed

Rolling:
  ✓ Lower cost (no double capacity)
  ✓ Zero downtime (with min healthy % > 0)
  ✗ Slower rollback (must redeploy old version)
  Use when: cost sensitive, rollback speed less critical

Canary:
  ✓ Low blast radius (test on small % first)
  ✓ Data-driven rollout decision
  ✗ More complex monitoring needed
  Use when: risk reduction priority, metrics available for validation

All-at-Once:
  ✓ Fastest deployment
  ✗ Downtime during deployment
  ✗ No partial validation
  Use when: dev/test only, downtime acceptable
```

---

## 3. Configuration & Code Examples

### Service Selection Logic (Python pseudocode)

```python
def select_deployment_tool(scenario):
    """Decision tree for deployment tool selection."""
    
    if scenario.get('infrastructure_as_code'):
        return 'CloudFormation or CDK'
    
    if scenario.get('full_environment_needed'):
        return 'Elastic Beanstalk'
    
    if scenario.get('workload_type') == 'container':
        if scenario.get('kubernetes_required'):
            return 'EKS'
        else:
            return 'ECS'
    
    if scenario.get('workload_type') == 'lambda':
        return 'CodeDeploy (Lambda deployment type) or SAM'
    
    if scenario.get('workload_type') == 'ec2':
        if scenario.get('in_place_ok'):
            return 'CodeDeploy (EC2 in-place)'
        else:
            return 'CodeDeploy (Blue/Green)'
    
    return 'CodeDeploy'


def select_secret_storage(scenario):
    """Decision tree for secret/config storage."""
    
    if scenario.get('auto_rotation_required'):
        return 'Secrets Manager'
    
    if scenario.get('cross_account_access'):
        return 'Secrets Manager'
    
    if scenario.get('sensitive') and scenario.get('size_kb') <= 4:
        return 'Parameter Store SecureString (free KMS)'
    
    if scenario.get('sensitive') and scenario.get('size_kb') > 4:
        return 'Secrets Manager or Parameter Store Advanced'
    
    if not scenario.get('sensitive'):
        return 'Parameter Store Standard (free)'
    
    return 'Parameter Store Standard'


def select_monitoring_tool(scenario):
    """Decision tree for monitoring tool selection."""
    
    if scenario.get('distributed_tracing'):
        return 'X-Ray'
    
    if scenario.get('api_call_audit'):
        return 'CloudTrail'
    
    if scenario.get('real_user_monitoring'):
        return 'CloudWatch RUM'
    
    if scenario.get('synthetic_monitoring'):
        return 'CloudWatch Synthetics'
    
    if scenario.get('metrics_and_alarms'):
        return 'CloudWatch Metrics + Alarms'
    
    if scenario.get('log_analysis'):
        return 'CloudWatch Logs Insights'
    
    if scenario.get('threat_detection'):
        return 'GuardDuty'
    
    if scenario.get('vulnerability_scanning'):
        return 'Inspector'
    
    if scenario.get('data_classification'):
        return 'Macie'
```

### Quick Reference: "Which service when" Cheatsheet

```
WHEN YOU SEE:                           USE:
"SQL injection on ALB"                  → WAF with SQLi managed rule
"DDoS attack"                           → Shield (Standard free; Advanced $3K/month)
"centralized WAF across all accounts"   → Firewall Manager
"CVEs in container images"              → Inspector (ECR enhanced scanning)
"who made this API call"                → CloudTrail
"unusual login behavior"                → GuardDuty
"sensitive data in S3"                  → Macie
"compliance dashboard"                  → Security Hub
"investigate a finding"                 → Detective
"encrypt data at rest"                  → KMS
"rotate database password"              → Secrets Manager (auto-rotation)
"feature flag / non-sensitive config"   → Parameter Store Standard
"deploy to 50 accounts"                 → CloudFormation StackSets
"prevent action across org"             → SCP
"limit what IAM can grant"              → Permission Boundary
"new account baseline"                  → Control Tower + StackSets AutoDeployment
"CI/CD pipeline"                        → CodePipeline
"build stage"                           → CodeBuild
"deploy to EC2"                         → CodeDeploy
"deploy to ECS"                         → CodeDeploy (ECS) or ECS rolling
"deploy serverless"                     → SAM or CDK Pipelines
"artifact repository"                   → CodeArtifact
"container registry"                    → ECR
"scan code for vulnerabilities"         → CodeGuru Reviewer / Bandit / Semgrep
"trace request across microservices"    → X-Ray
"alert on metric threshold"             → CloudWatch Alarm → SNS
"route events to multiple targets"      → EventBridge
"queue for async processing"            → SQS
"fan-out notifications"                 → SNS
"stream real-time data"                 → Kinesis Data Streams
"deliver logs to S3"                    → Kinesis Firehose
"run SSM without internet"              → SSM Session Manager + VPC endpoints
"lambda in private VPC"                 → VPC endpoints or NAT Gateway
"centralize logs from all accounts"     → CloudWatch Logs → Kinesis → S3
"blue/green with instant rollback"      → CodeDeploy Blue/Green
"canary deployment Lambda"              → CodeDeploy Canary config
"immutable deployment"                  → Elastic Beanstalk immutable
"infrastructure as code"                → CloudFormation or CDK
"compliance evidence for auditors"      → Audit Manager
"AWS compliance certificates"           → Artifact
"continuous resource compliance"        → Config + conformance packs
```

---

## 4. DevOps Use Cases

### Use Case: Choosing Between SNS, SQS, and EventBridge

```
Scenario 1: CI/CD pipeline failure notification to team
  → SNS (fan-out to email + Slack webhook + PagerDuty)
  → Simple notification, no retry, no filtering needed

Scenario 2: Order processing where orders must be processed exactly once
  → SQS (FIFO queue with deduplication)
  → Queue provides retry, dead-letter queue for failures

Scenario 3: GuardDuty HIGH finding → multiple automated responses
  → EventBridge (pattern match GuardDuty event → Lambda + SNS + SSM Automation)
  → Rich routing, multiple targets, no producer code change

Scenario 4: CodeCommit push → trigger build only for specific branches
  → EventBridge with pattern matching on branch ref
  → Not SNS (can't filter on event content)

Scenario 5: Process 1M events/day with multiple consumers
  → Kinesis Data Streams (multiple consumer groups, replay capability)
  → Not SQS (single consumer; no replay)
```

### Use Case: Choosing Between CodeDeploy and CloudFormation for Deployments

```
Use CodeDeploy when:
  - Deploying application CODE (not infrastructure)
  - Need blue/green traffic shifting with validation hooks
  - Need alarm-based automatic rollback
  - Target: EC2 fleet, ECS service, Lambda function
  
Use CloudFormation when:
  - Deploying or updating INFRASTRUCTURE
  - Creating new resources (VPC, RDS, IAM roles)
  - Need stack-level rollback (all or nothing)
  - IaC-driven workflow

Use BOTH when:
  - CodePipeline: CloudFormation deploys infrastructure first,
    then CodeDeploy deploys application to newly created fleet
  - Pattern: CloudFormation ChangeSet → Deploy → CodeDeploy
```

---

## 5. Integration Points

### Service Integration Decision Map

```
CodeCommit → CodeBuild → CodeDeploy → CodePipeline
    ↓              ↓           ↓
 Trigger        Build       Deploy
EventBridge   Reports      Rollback
```

| Integration | Description |
|-------------|-------------|
| **CodePipeline + CodeBuild** | Build stage runs CodeBuild project |
| **CodePipeline + CodeDeploy** | Deploy stage runs CodeDeploy deployment |
| **CodePipeline + CloudFormation** | Deploy/update stacks as pipeline stage |
| **CodePipeline + Lambda** | Custom logic gates in pipeline |
| **CodePipeline + Manual Approval** | Human gate before production |
| **EventBridge + CodePipeline** | Start pipeline on external event |
| **Config + SSM Automation** | Auto-remediate non-compliant resources |
| **GuardDuty + EventBridge + Lambda** | Automated incident response |
| **Inspector + EventBridge + CodePipeline** | Block deployment on new CVE |
| **Security Hub + EventBridge** | Single pane for all security automation |

---

## 6. Exam Traps & Tips

### Trap 1: Secrets Manager vs. Parameter Store Auto-Rotation
- Only **Secrets Manager** supports automatic rotation with Lambda
- Parameter Store = NO built-in rotation; manual process
- If exam says "auto-rotate credentials" → Secrets Manager

### Trap 2: EventBridge vs. SNS for Event Routing
- SNS: simple pub/sub, cannot filter on event content fields
- EventBridge: pattern matching on any field in the event body
- If filtering needed → EventBridge

### Trap 3: CodeDeploy vs. ECS Rolling Update
- ECS Rolling Update = native ECS, no CodeDeploy needed
- CodeDeploy ECS Blue/Green = separate target groups, traffic shifting, hooks
- If "traffic shifting" or "deployment hooks" mentioned → CodeDeploy
- If "just update the service" → ECS Rolling Update

### Trap 4: CloudWatch vs. X-Ray
- CloudWatch: metrics, alarms, logs — what and when something happened
- X-Ray: distributed traces — WHERE in the request flow the problem is
- "Which service is slow in my microservices?" → X-Ray
- "Alert when error rate > 5%" → CloudWatch

### Trap 5: GuardDuty vs. Inspector vs. Config
- GuardDuty: behavioral threat detection (ML) — "something strange is happening"
- Inspector: vulnerability scanning — "known CVEs in my code/containers/EC2"
- Config: configuration compliance — "are my resources configured correctly?"
- All three are needed for comprehensive security posture

### Trap 6: Kinesis Data Streams vs. Firehose
- **Kinesis Data Streams**: real-time, milliseconds, multiple consumers, replay
- **Kinesis Firehose**: delivery service, 60s-900s buffer, goes to S3/Redshift/OpenSearch
- "Real-time processing with multiple consumers" → Data Streams
- "Deliver logs to S3" → Firehose

---

## 7. Practice Questions

**Q1.** A company needs to implement automatic rotation of their RDS database password every 30 days. The application should not require code changes when rotation occurs. Which solution meets these requirements?

A) Use Parameter Store SecureString and a scheduled Lambda that rotates the password  
B) Use Secrets Manager with automatic rotation enabled for RDS; configure the application to retrieve the secret by name (not by version); Secrets Manager updates `AWSCURRENT` transparently  
C) Store the password in an environment variable and use a CloudFormation update to rotate  
D) Use KMS key rotation which automatically rotates the encryption key

**Answer: B**  
*Explanation:* Secrets Manager has built-in RDS rotation support. When the application retrieves the secret by name (not hardcoded ARN/version), it always gets `AWSCURRENT`. During rotation, Secrets Manager creates the new password in RDS, tests it, then marks it `AWSCURRENT`. The application transparently gets the new password on the next retrieval. Parameter Store (A) has no built-in rotation. KMS rotation (D) rotates encryption keys, not secrets content.

---

**Q2.** A DevOps team's application has microservices where one service call occasionally takes 10 seconds instead of 100ms. They want to identify WHICH service is slow. Which AWS tool should they use?

A) CloudWatch Logs Insights to search for slow requests  
B) AWS X-Ray to view distributed traces and identify the slow service in the service map  
C) CloudWatch Synthetics to run proactive canary tests  
D) VPC Flow Logs to analyze network latency

**Answer: B**  
*Explanation:* X-Ray provides distributed tracing — each request generates a trace spanning all microservices it touches. The service map shows average latency per service, and individual traces show exactly which segment (service) took the most time. CloudWatch Logs (A) can find slow requests but can't show which microservice caused it. Synthetics (C) tests from the outside; Flow Logs (D) are network-level with no application context.

---

**Q3.** A security engineer needs to ensure that if any EC2 instance in the organization becomes publicly accessible due to a security group misconfiguration, it is automatically remediated within minutes. Which approach is most automated?

A) Set up CloudWatch Events to monitor security groups and send email alerts  
B) Create a Config rule `restricted-ssh` with automatic remediation using SSM Automation `AWS-DisablePublicAccessForSecurityGroup`; set `RemediationEnabled: true`  
C) Enable GuardDuty to detect the exposure and notify security team  
D) Run a daily Lambda that scans security groups for public rules

**Answer: B**  
*Explanation:* AWS Config `restricted-ssh` evaluates security groups against the rule. With automatic remediation configured using the `AWS-DisablePublicAccessForSecurityGroup` SSM Automation document and `RemediationEnabled: true`, non-compliant security groups are automatically remediated without human intervention. Config continuously evaluates (not daily like Lambda D), so remediation happens within minutes. GuardDuty (C) detects threats but doesn't remediate configurations.

---

## 8. Summary / Key Operational Rules

### The Master Decision Framework

```
DEPLOY → What are you deploying?
  Code to EC2/Lambda/ECS → CodeDeploy
  Infrastructure → CloudFormation/CDK
  Full environment → Elastic Beanstalk
  Containers → ECS or EKS

STORE SECRETS → Rotation needed?
  Yes → Secrets Manager
  No, sensitive → Parameter Store SecureString
  No, non-sensitive → Parameter Store Standard

MONITOR → What are you monitoring?
  Metrics/Alarms → CloudWatch
  Logs → CloudWatch Logs
  Distributed traces → X-Ray
  API audit → CloudTrail
  Network → VPC Flow Logs
  Real users → RUM
  Synthetic → Synthetics

SECURE → What's the threat?
  Behavioral/ML threat → GuardDuty
  CVEs/vulnerabilities → Inspector
  Configuration drift → Config
  Data classification → Macie
  Incident investigation → Detective
  Centralized view → Security Hub

NOTIFY → What's the pattern?
  Simple notification → SNS
  Queue for processing → SQS
  Event routing with filters → EventBridge
  Real-time streaming → Kinesis
```

### Cost Anchors (Common Exam Distractors)

| Free / Cheaper Option | Paid / More Expensive |
|-----------------------|-----------------------|
| Shield Standard | Shield Advanced ($3,000/month) |
| S3 Gateway Endpoint | Interface Endpoints ($0.01/hr/AZ) |
| Parameter Store Standard | Secrets Manager ($0.40/secret/month) |
| CloudWatch basic monitoring (5min) | Detailed monitoring (1min) |
| Config managed rules | Config custom Lambda rules |
| CodeBuild (pay per minute) | Always-on Jenkins EC2 |
