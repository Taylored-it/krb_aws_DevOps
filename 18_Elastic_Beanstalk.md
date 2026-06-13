# 18 - AWS Elastic Beanstalk

## 1. Overview

AWS Elastic Beanstalk is a **Platform-as-a-Service (PaaS)** that handles the deployment, scaling, monitoring, and management of web applications. You provide the code; Beanstalk provisions the infrastructure automatically.

**Where it fits:**
```
Developer pushes code
        |
        v
Elastic Beanstalk
  ├── Provisions: EC2, Load Balancer, Auto Scaling, RDS
  ├── Configures: Environment settings, OS, runtime
  ├── Manages: Health monitoring, logs, updates
  └── You control: Application code + .ebextensions
```

**Supported platforms:**
- Node.js, Python, Ruby, Go, PHP, Java (Tomcat, SE), .NET, Docker

**Key fact:** Beanstalk is free — you pay only for the underlying resources (EC2, RDS, ALB, etc.)

---

## 2. Deep Dive

### Core Concepts

```
Application
└── Environment (Web Server or Worker)
    ├── Environment Tier (web or worker)
    ├── Platform (Node.js 18, Python 3.11, Docker, etc.)
    ├── Environment Variables
    ├── Resources (EC2, ALB, ASG, RDS, ElastiCache)
    └── Versions (deployed application bundles)

Application Versions
└── S3 bucket: contains versioned deployment bundles
```

**Environment tiers:**
- **Web Server tier** — HTTP requests via ALB → EC2 instances
- **Worker tier** — Processes tasks from SQS queue (batch processing)

```
Web Server Tier:
  Client → ALB → EC2 instances (ASG) → RDS

Worker Tier:
  SQS Queue → Worker Process on EC2 → DynamoDB/RDS
```

### Deployment Policies

| Policy | Description | Downtime | Rollback |
|--------|-------------|----------|---------|
| All at once | Deploy to all instances | YES | Re-deploy |
| Rolling | Deploy in batches (batch size: % or count) | No (capacity reduced) | Re-deploy old version |
| Rolling with additional batch | Deploy new batch first, then rolling | No | Re-deploy |
| Immutable | Deploy to new ASG, swap when healthy | No | Terminate new ASG |
| Traffic splitting | Canary (% to new version) | No | Shift traffic back |
| Blue/Green | Swap environment URLs | No (DNS TTL) | Swap URLs back |

> **Exam trap:** Blue/Green in Elastic Beanstalk = **CNAME swap** (DNS-based), not instant ALB swap. DNS TTL affects some clients.

### .ebextensions

Configuration files in `.ebextensions/` folder at the root of your application bundle. Files are processed in alphabetical order.

```
myapp.zip
├── application-code/
├── .ebextensions/
│   ├── 01-environment.config
│   ├── 02-packages.config
│   ├── 03-files.config
│   └── 04-commands.config
└── Procfile
```

**Syntax:** YAML or JSON

```yaml
# .ebextensions/01-environment.config
option_settings:
  aws:elasticbeanstalk:environment:
    LoadBalancerType: application
  
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 10
  
  aws:elasticbeanstalk:environment:process:default:
    HealthCheckPath: /health
    MatcherHTTPCode: '200'
  
  aws:elb:loadbalancer:
    CrossZone: true
  
  aws:elasticbeanstalk:cloudwatch:logs:
    StreamLogs: true
    DeleteOnTerminate: false
    RetentionInDays: 30
  
  aws:elasticbeanstalk:application:environment:
    NODE_ENV: production
    LOG_LEVEL: INFO
```

```yaml
# .ebextensions/02-packages.config
packages:
  yum:
    git: []
    nginx: []

commands:
  01_configure_nginx:
    command: "echo 'server config' > /etc/nginx/conf.d/custom.conf"
    test: "[ ! -f /etc/nginx/conf.d/custom.conf ]"

container_commands:
  01_migrate_database:
    command: "python manage.py migrate"
    leader_only: true  # Only run on one instance during deploy

files:
  /etc/nginx/conf.d/proxy.conf:
    mode: '000644'
    owner: root
    group: root
    content: |
      upstream backend {
        server 127.0.0.1:8080;
      }
```

**`commands` vs. `container_commands`:**
- `commands` — Run before the application is extracted
- `container_commands` — Run after the application is extracted but before deployment
- `leader_only: true` — Only run on the first instance (use for DB migrations)

### Environment Configuration

**Saved Configurations:**
```bash
# Save current environment config as a template
eb config save prod-config --cfg prod-backup

# Create environment from saved config
eb create new-env --cfg prod-backup

# Apply saved config to running environment
eb config put prod-config
```

**Platform versions:** EB platforms are versioned. You should keep platforms updated:
```bash
eb platform show
eb upgrade  # Upgrade to latest platform version
```

### Managed Platform Updates

Beanstalk can automatically update to new platform versions:
```yaml
# .ebextensions/managed-updates.config
option_settings:
  aws:elasticbeanstalk:managedactions:
    ManagedActionsEnabled: true
    PreferredStartTime: "Sun:02:00"
  
  aws:elasticbeanstalk:managedactions:platformupdate:
    UpdateLevel: minor  # patch | minor
    InstanceRefreshEnabled: true
```

### Beanstalk with Docker

**Single Container:**
- `Dockerrun.aws.json` (v1) or use a `Dockerfile`
- Beanstalk runs a single container per instance

**Multi-Container (ECS):**
- `Dockerrun.aws.json` (v2) 
- Creates an ECS cluster
- Multiple containers per EC2 instance

```json
// Dockerrun.aws.json v2 (ECS-based)
{
  "AWSEBDockerrunVersion": 2,
  "containerDefinitions": [
    {
      "name": "app",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest",
      "essential": true,
      "memory": 512,
      "portMappings": [{"hostPort": 80, "containerPort": 8080}],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/eb/myapp",
          "awslogs-region": "us-east-1"
        }
      }
    },
    {
      "name": "nginx-proxy",
      "image": "nginx:latest",
      "essential": true,
      "memory": 128,
      "portMappings": [{"hostPort": 80, "containerPort": 80}]
    }
  ]
}
```

### Worker Tier and SQS

```
[Producer (Web App)] ---> [SQS Queue] ---> [Worker Tier EC2]
                                                    |
                                          Beanstalk sqsd (daemon)
                                          polls SQS and posts to
                                          http://localhost/
```

The Worker tier has a built-in `sqsd` daemon that:
- Polls the SQS queue
- POSTs messages to `http://localhost/` (configurable URL)
- On 200 response: deletes message from SQS
- On non-200: message becomes visible again for retry

### Health Monitoring

**Basic health:** HTTP response codes from instances
**Enhanced health:** More detailed metrics (CPU, memory, load)

```yaml
option_settings:
  aws:elasticbeanstalk:healthreporting:system:
    SystemType: enhanced  # basic | enhanced

  aws:elasticbeanstalk:application:
    Application Healthcheck URL: /health
```

Health states: `Severe`, `Degraded`, `Warning`, `Info`, `Ok`, `Pending`, `Unknown`

---

## 3. Configuration & Code Examples

### Beanstalk Environment via CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyApp:
    Type: AWS::ElasticBeanstalk::Application
    Properties:
      ApplicationName: MyWebApp
      Description: "My web application"

  AppVersion:
    Type: AWS::ElasticBeanstalk::ApplicationVersion
    Properties:
      ApplicationName: !Ref MyApp
      Description: "v1.0.0"
      SourceBundle:
        S3Bucket: my-deployments
        S3Key: myapp-v1.0.0.zip

  ConfigTemplate:
    Type: AWS::ElasticBeanstalk::ConfigurationTemplate
    Properties:
      ApplicationName: !Ref MyApp
      SolutionStackName: "64bit Amazon Linux 2 v5.8.0 running Node.js 18"
      OptionSettings:
        - Namespace: aws:autoscaling:asg
          OptionName: MinSize
          Value: '2'
        - Namespace: aws:autoscaling:asg
          OptionName: MaxSize
          Value: '10'
        - Namespace: aws:elasticbeanstalk:environment
          OptionName: EnvironmentType
          Value: LoadBalanced
        - Namespace: aws:elasticbeanstalk:environment:process:default
          OptionName: HealthCheckPath
          Value: /health

  ProdEnvironment:
    Type: AWS::ElasticBeanstalk::Environment
    Properties:
      ApplicationName: !Ref MyApp
      EnvironmentName: prod
      TemplateName: !Ref ConfigTemplate
      VersionLabel: !Ref AppVersion
      Tags:
        - Key: Environment
          Value: production
```

### eb CLI Common Commands

```bash
# Initialize
eb init my-app --platform "node.js-18" --region us-east-1

# Create environment
eb create prod-env --tier WebServer --elb-type application

# Deploy
eb deploy prod-env

# View health
eb health prod-env

# SSH into instance
eb ssh prod-env

# View logs
eb logs prod-env

# Run status
eb status prod-env

# Swap environment URLs (Blue/Green)
eb swap prod-blue --destination_name prod-green

# Terminate environment
eb terminate prod-env
```

---

## 4. DevOps Use Cases

### Use Case 1: Blue/Green with Beanstalk

```
Blue (production): myapp.us-east-1.elasticbeanstalk.com
Green (staging):   myapp-green.us-east-1.elasticbeanstalk.com

Steps:
1. Deploy new version to Green environment
2. Test Green environment at staging URL
3. Run smoke tests + performance tests on Green
4. eb swap prod-blue --destination_name prod-green
   (CNAME swap: myapp URL now points to Green)
5. Keep Blue for quick rollback (swap back if needed)
6. After confidence period: terminate Blue
```

### Use Case 2: Immutable Deployment for Safety

```yaml
# Safest deployment for production
option_settings:
  aws:elasticbeanstalk:command:
    DeploymentPolicy: Immutable
    HealthThreshold: Ok
    IgnoreHealthCheck: false
```

Use case: Database schema migrations where you can't have mixed version instances

### Use Case 3: Worker Tier for Background Processing

```
Web App → SQS → Worker Tier
  POST /resize-image → SQS message → Worker processes → stores in S3
```

---

## 5. Integration Points

| Service | Elastic Beanstalk Integration |
|---------|------------------------------|
| **CodePipeline** | Deploy stage action (ElasticBeanstalk provider) |
| **CodeBuild** | Build source code → ZIP artifact for EB |
| **S3** | Application version storage |
| **RDS** | Can create RDS inside EB environment (not recommended for production) |
| **ElastiCache** | Configure via .ebextensions |
| **CloudWatch** | Enhanced health monitoring, log streaming |
| **SNS** | Environment event notifications |
| **IAM** | EC2 instance profile, service role |
| **Route 53** | CNAME for Blue/Green swap |

---

## 6. Exam Traps & Tips

### Trap 1: RDS in Elastic Beanstalk Environment
- Creating RDS INSIDE an EB environment = RDS is tied to the environment lifecycle
- Terminating the environment = deletes the RDS (data loss!)
- Best practice: Create RDS OUTSIDE EB, provide endpoint via environment variables

### Trap 2: Blue/Green = CNAME Swap
- EB Blue/Green uses `eb swap` which swaps CNAME records
- NOT an instant ALB swap
- DNS TTL means some clients may still hit old environment for a period

### Trap 3: .ebextensions Processing Order
- Files processed alphabetically: `01-xxx.config` before `02-xxx.config`
- Use numbered prefixes to control order
- `container_commands` with `leader_only: true` only runs on one instance

### Trap 4: Saved Configurations vs. Application Versions
- Saved Configuration = environment settings template (no code)
- Application Version = code bundle (no settings)
- Deploying requires both a platform choice AND an application version

### Trap 5: Worker Tier Default URL
- Worker tier sqsd POSTs to `http://localhost/` by default
- Change with `aws:elasticbeanstalk:sqsd:HttpPath` option
- If your worker app isn't at `/`, change this setting

### Tip: Beanstalk for Containerized Apps
- For single containers: Beanstalk + Docker is viable
- For multi-container or Kubernetes: use ECS/EKS (more control)
- Beanstalk Docker = ECS under the hood (v2 Dockerrun.aws.json)

---

## 7. Practice Questions

**Q1.** A company uses Elastic Beanstalk with a single RDS database instance created inside the Beanstalk environment. A developer accidentally terminates the staging environment. What happens to the database?

A) The database is retained because of RDS deletion protection  
B) The database is deleted along with the environment because it's managed by Beanstalk  
C) The database is moved to a default VPC  
D) The database enters a stopped state until the environment is recreated

**Answer: B**  
*Explanation:* When RDS is created inside a Beanstalk environment (as part of the environment configuration), it's tied to the environment's lifecycle. Terminating the environment terminates the RDS instance. Best practice is to create RDS outside of Beanstalk and pass the endpoint as an environment variable, decoupling the database lifecycle from the application environment.

---

**Q2.** A team wants to deploy a new application version to Elastic Beanstalk in a way that maintains full capacity throughout the deployment, allows quick rollback, but requires no new instances to be launched. Which deployment policy meets these requirements?

A) All at once  
B) Rolling with additional batch  
C) Immutable  
D) Blue/Green

**Answer: B**  
*Explanation:* "Rolling with additional batch" adds a new batch of instances (with the new version) BEFORE replacing old instances. Full capacity is maintained throughout. Rollback is done by redeploying the old version. No permanent new instances needed (the extra batch is eventually removed). Immutable (C) also maintains capacity but requires double the instances temporarily and uses a new ASG.

---

**Q3.** A database migration script must run exactly once when a new application version is deployed to Elastic Beanstalk, not on every instance. How should this be configured in .ebextensions?

A) Use `commands` with a `test` condition that checks if the migration was run  
B) Use `container_commands` with `leader_only: true`  
C) Use a separate Lambda function triggered by the deployment  
D) Use `container_commands` with `ignoreErrors: true`

**Answer: B**  
*Explanation:* `container_commands` in .ebextensions run after the application is extracted (so they have access to the new code). Setting `leader_only: true` ensures the command only runs on one instance (the "leader") while other instances wait. This is the standard pattern for database migrations in Beanstalk deployments.

---

**Q4.** An Elastic Beanstalk environment uses the "Blue/Green" deployment approach (CNAME swap). After swapping, the monitoring team reports that some API calls are still hitting the old environment. What is the most likely cause?

A) The Elastic Load Balancer hasn't updated its routing table  
B) DNS TTL caching on clients still resolving the old CNAME  
C) The environment variable wasn't updated after the swap  
D) The new environment's health checks are failing

**Answer: B**  
*Explanation:* Elastic Beanstalk Blue/Green deployment is implemented as a CNAME swap. DNS resolution is cached based on TTL values. Clients that cached the old DNS record continue to hit the old environment until their cache expires. Reducing the TTL before the swap minimizes this window, but some clients may still see the old environment briefly.

---

**Q5.** A Beanstalk worker tier application is not processing SQS messages. The instances are healthy and the application logs show no errors. Which configuration might be causing this?

A) The SQS visibility timeout is too low  
B) The worker tier's `HttpPath` doesn't match the application's URL path  
C) The application needs to be in a web server tier, not worker tier  
D) SQS polling requires internet access but the instances are in a private subnet

**Answer: B**  
*Explanation:* The Beanstalk worker tier's `sqsd` daemon polls SQS and POSTs messages to `http://localhost/` by default. If the application's handler is at a different path (e.g., `/process`), the sqsd won't find it, and messages will appear unprocessed (500 errors from the application, which sqsd sees as failures). Configure `aws:elasticbeanstalk:sqsd:HttpPath` to the correct path.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Beanstalk = PaaS; you provide code, EB manages infrastructure
- Blue/Green in EB = CNAME swap (DNS-based, not instant)
- RDS inside EB = tied to environment lifecycle (data loss risk on termination)
- `.ebextensions` = configuration as code; processed alphabetically
- `container_commands` + `leader_only: true` = run-once per deployment (DB migrations)
- Worker tier: `sqsd` daemon polls SQS → POSTs to `http://localhost/`
- Immutable = safest deployment; Rolling = reduced capacity but no new instances

### Deployment Policy Decision Guide

| Need | Policy |
|------|--------|
| Fast, acceptable downtime | All at once |
| Reduced risk, accept capacity reduction | Rolling |
| Full capacity, no new instances | Rolling with additional batch |
| Safest, new instances, fast rollback | Immutable |
| Canary traffic testing | Traffic splitting |
| Isolated test, DNS-based swap | Blue/Green |

### .ebextensions Key Sections
```yaml
option_settings:   # Beanstalk/AWS service configuration
packages:          # OS packages to install
files:             # Files to create on the instance
commands:          # Commands before app extraction
container_commands: # Commands after app extraction (with leader_only)
services:          # System services to start/stop/enable
```
