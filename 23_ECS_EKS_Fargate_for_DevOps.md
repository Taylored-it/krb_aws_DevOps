# 23 - ECS, EKS, and Fargate for DevOps

## 1. Overview

Container services are central to modern DevOps. For DOP-C02, focus on **how to deploy, manage, and operate** containerized workloads — not just what the services do.

**Service overview:**
- **ECS (Elastic Container Service)** — AWS-native container orchestration
- **EKS (Elastic Kubernetes Service)** — Managed Kubernetes
- **Fargate** — Serverless compute for containers (works with ECS and EKS)
- **ECR (Elastic Container Registry)** — Managed Docker registry

---

## 2. Deep Dive

### ECS Architecture

```
ECS Cluster
├── EC2 Launch Type (you manage EC2 instances)
│   └── EC2 instances with ECS agent
├── Fargate Launch Type (serverless)
│   └── No EC2 management required
└── External (ECS Anywhere - on-prem)

Services (long-running)
  └── Task Definition
        └── Container definitions

Tasks (one-off jobs)
  └── Task Definition
```

**Task Definition:**
```json
{
  "family": "my-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/myAppTaskRole",
  "containerDefinitions": [
    {
      "name": "my-app",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.2.3",
      "portMappings": [{"containerPort": 8080, "protocol": "tcp"}],
      "environment": [
        {"name": "NODE_ENV", "value": "production"}
      ],
      "secrets": [
        {"name": "DB_PASSWORD", "valueFrom": "arn:aws:ssm:us-east-1:123456789012:parameter/db-password"},
        {"name": "API_KEY", "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:api-key"}
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "app"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 60
      }
    }
  ]
}
```

**Key roles for ECS:**
- `ecsTaskExecutionRole` — Used by ECS agent to pull images, write logs, get secrets
- Task Role — Used by application code to call AWS services

### ECS Deployment in CI/CD Pipeline

**Method 1: Rolling Update (native ECS)**
```yaml
# CodePipeline ECS deploy action
- Name: Deploy
  Actions:
    - Name: DeployToECS
      ActionTypeId:
        Category: Deploy
        Owner: AWS
        Provider: ECS
        Version: '1'
      Configuration:
        ClusterName: production-cluster
        ServiceName: my-app-service
        FileName: imagedefinitions.json  # From build stage
        DeploymentTimeout: '15'  # Minutes
      InputArtifacts:
        - Name: BuildOutput
```

**imagedefinitions.json (from CodeBuild):**
```json
[
  {
    "name": "my-app",
    "imageUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:abc1234"
  }
]
```

**Method 2: CodeDeploy Blue/Green**
```yaml
# imagedefinitions.json not used; use taskdef.json + appspec.yml
# taskdef.json: full task definition
# appspec.yml: hooks and container/port mappings

# appspec.yml for ECS Blue/Green
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: "my-app"
          ContainerPort: 8080
Hooks:
  AfterAllowTestTraffic: "arn:aws:lambda:us-east-1:123456789012:function:validate-deployment"
  AfterAllowTraffic: "arn:aws:lambda:us-east-1:123456789012:function:post-deploy-check"
```

**Blue/Green requires:**
- Application Load Balancer with two target groups (Blue and Green)
- Two listener rules (production on 443, test on 8080)
- CodeDeploy application + deployment group for ECS

### ECS Service Auto Scaling

```yaml
ECSAutoScaling:
  Type: AWS::ApplicationAutoScaling::ScalableTarget
  Properties:
    ServiceNamespace: ecs
    ScalableDimension: ecs:service:DesiredCount
    ResourceId: !Sub 'service/${ClusterName}/${ServiceName}'
    MinCapacity: 2
    MaxCapacity: 100

CPUScalingPolicy:
  Type: AWS::ApplicationAutoScaling::ScalingPolicy
  Properties:
    PolicyName: CPUTargetTracking
    PolicyType: TargetTrackingScaling
    ScalingTargetId: !Ref ECSAutoScaling
    TargetTrackingScalingPolicyConfiguration:
      PredefinedMetricSpecification:
        PredefinedMetricType: ECSServiceAverageCPUUtilization
      TargetValue: 70.0
      ScaleInCooldown: 300
      ScaleOutCooldown: 60
```

### ECR (Elastic Container Registry)

```yaml
# CloudFormation: ECR Repository
MyECRRepo:
  Type: AWS::ECR::Repository
  Properties:
    RepositoryName: my-application
    ImageScanningConfiguration:
      ScanOnPush: true          # Scan for CVEs on push
    ImageTagMutability: IMMUTABLE  # Prevent tag overwriting
    LifecyclePolicy:
      LifecyclePolicyText: |
        {
          "rules": [
            {
              "rulePriority": 1,
              "description": "Keep last 30 production images",
              "selection": {
                "tagStatus": "tagged",
                "tagPrefixList": ["prod-"],
                "countType": "imageCountMoreThan",
                "countNumber": 30
              },
              "action": {"type": "expire"}
            },
            {
              "rulePriority": 2,
              "description": "Delete untagged images after 1 day",
              "selection": {
                "tagStatus": "untagged",
                "countType": "sinceImagePushed",
                "countUnit": "days",
                "countNumber": 1
              },
              "action": {"type": "expire"}
            }
          ]
        }
```

**ECR login in CodeBuild:**
```bash
aws ecr get-login-password --region $AWS_DEFAULT_REGION | \
  docker login --username AWS \
  --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
```

### EKS Overview for DevOps

**EKS components:**
```
EKS Cluster (managed Kubernetes control plane)
├── Node Groups
│   ├── Managed Node Group (AWS manages EC2 lifecycle)
│   └── Self-Managed Node Group (you manage EC2)
└── Fargate Profiles (serverless pods)
```

**CI/CD for EKS (CodePipeline + kubectl):**
```yaml
# buildspec.yml for EKS deployment
post_build:
  commands:
    # Configure kubectl
    - aws eks update-kubeconfig --name my-cluster --region us-east-1
    
    # Update image in deployment
    - kubectl set image deployment/my-app \
        my-app=$ECR_URI:$IMAGE_TAG \
        --namespace production
    
    # Wait for rollout
    - kubectl rollout status deployment/my-app --namespace production
    
    # Verify
    - kubectl get pods --namespace production -l app=my-app
```

**FluxCD / ArgoCD (GitOps):**
```
Git Repository (desired state)
  └── Kubernetes manifests
        ↑
        | GitOps operator polls/watches
        ↓
EKS Cluster (actual state)
  └── Flux/ArgoCD reconciles actual → desired
```

### ECS Anywhere and EKS Anywhere

**ECS Anywhere:** Run ECS tasks on on-premises servers
```bash
# Install SSM agent and ECS agent on on-prem server
# Register as ECS external instance

aws ecs register-external-instance \
  --activation-id $ACTIVATION_ID \
  --activation-code $ACTIVATION_CODE \
  --region us-east-1
```

**Use cases:** Hybrid cloud, data sovereignty, edge computing

---

## 3. Configuration & Code Examples

### Complete ECS Fargate Service with CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  ECSCluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: production-cluster
      ClusterSettings:
        - Name: containerInsights
          Value: enabled

  TaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: my-app
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: 512
      Memory: 1024
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      TaskRoleArn: !GetAtt TaskRole.Arn
      ContainerDefinitions:
        - Name: my-app
          Image: !Sub '${AWS::AccountId}.dkr.ecr.${AWS::Region}.amazonaws.com/my-app:latest'
          PortMappings:
            - ContainerPort: 8080
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: /ecs/my-app
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: app

  ECSService:
    Type: AWS::ECS::Service
    DependsOn: ALBListener
    Properties:
      ServiceName: my-app-service
      Cluster: !Ref ECSCluster
      TaskDefinition: !Ref TaskDefinition
      LaunchType: FARGATE
      DesiredCount: 2
      DeploymentConfiguration:
        MaximumPercent: 200
        MinimumHealthyPercent: 100
        DeploymentCircuitBreaker:
          Enable: true      # Auto-rollback on repeated failures
          Rollback: true
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnet1, !Ref PrivateSubnet2]
          SecurityGroups: [!Ref ECSSecurityGroup]
      LoadBalancers:
        - ContainerName: my-app
          ContainerPort: 8080
          TargetGroupArn: !Ref ALBTargetGroup
      ServiceRegistries:
        - RegistryArn: !GetAtt ServiceDiscovery.Arn
      EnableExecuteCommand: true  # For ECS Exec (interactive debugging)
```

### ECS Deployment Circuit Breaker

```yaml
DeploymentConfiguration:
  DeploymentCircuitBreaker:
    Enable: true   # Enable circuit breaker
    Rollback: true  # Auto-rollback when circuit trips
```

**How the circuit breaker works:**
- Tracks task start failures and health check failures
- If enough failures in a deployment → deployment rolls back
- Prevents bad deployments from overwhelming the service
- Works for native ECS rolling updates (not CodeDeploy Blue/Green)

### ECS Exec for Debugging

```bash
# Execute interactive shell in running container (no SSH needed)
aws ecs execute-command \
  --cluster production-cluster \
  --task task-id \
  --container my-app \
  --command "/bin/sh" \
  --interactive

# Requirements:
# - EnableExecuteCommand: true on ECS service
# - SSM Session Manager VPC endpoints (or internet access)
# - Task role: ssmmessages:CreateControlChannel, ssmmessages:CreateDataChannel
```

---

## 4. DevOps Use Cases

### Use Case 1: Blue/Green ECS Deployment Pipeline

```
Source → Build (docker build + push ECR) → 
  → Generate taskdef.json + appspec.yml →
  → CodeDeploy Blue/Green ECS deployment
     - Creates new task set (Green)
     - Routes test traffic (port 8080) to Green
     - Lambda AfterAllowTestTraffic: validates Green
     - Shifts production traffic to Green
     - Deregisters Blue tasks
```

### Use Case 2: Automated Image Vulnerability Response

```
ECR Push → Scan trigger → Inspector scans image
  → If CRITICAL CVE found:
    → EventBridge → Lambda
    → Lambda: block deployment (update CodePipeline to Failed state)
    → Lambda: notify security team via SNS
    → Lambda: block ECR image (tag as VULNERABLE)
```

### Use Case 3: GitOps with ArgoCD

```
Developer commits Kubernetes manifest to Git
  → ArgoCD detects drift between Git and cluster
  → ArgoCD syncs cluster to match Git state
  → ArgoCD reports sync status (Synced/OutOfSync)
  → Slack notification on sync

Benefits:
  - Git is single source of truth
  - All changes reviewed via PR
  - Automatic rollback by reverting Git commit
```

---

## 5. Integration Points

| Service | Container Integration |
|---------|----------------------|
| **CodePipeline** | Deploy stage: ECS or CodeDeploy (B/G) |
| **CodeBuild** | Build Docker images, push to ECR |
| **CodeDeploy** | Blue/Green deployments for ECS |
| **ECR** | Image registry; pull in task definitions |
| **ALB** | Load balancing for ECS services |
| **CloudWatch** | Container Insights, logs via awslogs driver |
| **X-Ray** | Distributed tracing (sidecar container) |
| **AppMesh** | Service mesh for ECS/EKS |
| **Secrets Manager / SSM** | Inject secrets into containers |
| **IAM** | Task execution role + task role |

---

## 6. Exam Traps & Tips

### Trap 1: Execution Role vs. Task Role
- **executionRoleArn** (execution role): ECS agent uses this to pull ECR images, write logs, get secrets from SSM/Secrets Manager
- **taskRoleArn** (task role): Your application code uses this to call AWS services (S3, DynamoDB, etc.)
- Don't confuse these! Wrong permissions → container can't start (execution role) or app can't call AWS (task role)

### Trap 2: imagedefinitions.json vs. taskdef.json
- `imagedefinitions.json` — Used for native ECS rolling update deployment
- `taskdef.json` + `appspec.yml` — Used for CodeDeploy Blue/Green ECS deployment
- Using the wrong file type → deployment fails

### Trap 3: Blue/Green ECS Requirements
- Requires ALB with TWO target groups
- Requires TWO listeners (production + test)
- Requires CodeDeploy application + deployment group configured for ECS
- Without these, CodeDeploy Blue/Green can't work

### Trap 4: ECS Deployment Circuit Breaker
- Only works with native ECS rolling updates (NOT CodeDeploy Blue/Green)
- `Rollback: true` requires `Enable: true`
- Circuit trips when failure threshold is exceeded during a single deployment

### Trap 5: Fargate vs. EC2 Launch Type
- Fargate: no instance management, runs fine if task completes; can't use GPU or privileged mode
- EC2: you manage instances, enables privileged containers, GPU, host networking
- Fargate costs more per CPU/memory than EC2 but eliminates instance overhead

### Tip: ECS Exec for Production Debugging
- `EnableExecuteCommand: true` + task role has SSM permissions
- Allows connecting to running containers for debugging
- Does NOT require SSH or open ports
- Prefer over SSH for security and auditability

---

## 7. Practice Questions

**Q1.** A CodePipeline deploy stage needs to deploy a new container image to an ECS service using a rolling update. The build stage pushes the image to ECR. What file must the build stage produce for the ECS deploy action?

A) `appspec.yml` with the new image URI  
B) `imagedefinitions.json` mapping container names to new image URIs  
C) `taskdef.json` with the full updated task definition  
D) `buildspec.yml` with the deployment commands

**Answer: B**  
*Explanation:* For native ECS rolling update deployments in CodePipeline, the build stage must produce an `imagedefinitions.json` file that maps container names to their new image URIs. The CodePipeline ECS deploy action reads this file to update the task definition and initiate a rolling update.

---

**Q2.** An ECS Fargate service's containers are crashing on startup. A developer needs to connect to a running container to investigate. The VPC has no internet access. What is the MOST appropriate solution?

A) Add an SSH key to the task definition and open port 22 in the security group  
B) Enable ECS Exec on the service (EnableExecuteCommand: true) and ensure SSM VPC endpoints are configured  
C) Pull the container locally and debug on their laptop  
D) Add print statements to the code and redeploy to check logs

**Answer: B**  
*Explanation:* ECS Exec provides interactive access to running containers without SSH. It uses SSM Session Manager under the hood. With `EnableExecuteCommand: true` on the service and SSM VPC endpoints (`ssmmessages`, `ssm`) configured for the private VPC, developers can run `aws ecs execute-command` to get a shell in the container. No ports need to be opened.

---

**Q3.** A team uses CodeDeploy Blue/Green for ECS deployments. After deploying a new version, they want to validate the new containers by sending test traffic to port 8080 before shifting production traffic. What lifecycle hook should they use?

A) `BeforeInstall`  
B) `AfterAllowTestTraffic`  
C) `BeforeAllowTraffic`  
D) `ValidateService`

**Answer: B**  
*Explanation:* For ECS Blue/Green deployments, CodeDeploy routes test traffic to the new task set via the test listener (port 8080). The `AfterAllowTestTraffic` hook runs AFTER test traffic is routed but BEFORE production traffic shifts. This is the validation point to run tests against the new version. If the hook fails, CodeDeploy rolls back.

---

**Q4.** An ECS service is being updated but each new deployment results in tasks that briefly start then fail health checks, causing repeated rollback attempts. How can automatic rollback be configured to stop retrying after enough consecutive failures?

A) Set `DeploymentConfiguration.MaximumPercent: 0`  
B) Enable the ECS deployment circuit breaker with `Enable: true` and `Rollback: true`  
C) Configure a CloudWatch Alarm to stop the ECS service on health check failures  
D) Use CodeDeploy with a CloudWatch Alarm to rollback

**Answer: B**  
*Explanation:* The ECS Deployment Circuit Breaker (`DeploymentCircuitBreaker`) monitors task failures during a deployment. When enough tasks fail consecutively (circuit trips), ECS automatically rolls back the service to the last successful task definition. This prevents repeated failed deployments from constantly cycling. It works with native ECS rolling updates.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **executionRoleArn** = ECS agent (pull images, write logs, get secrets)
- **taskRoleArn** = application code (call AWS services)
- `imagedefinitions.json` = native ECS rolling update
- `taskdef.json` + `appspec.yml` = CodeDeploy Blue/Green ECS
- Blue/Green ECS requires: ALB + 2 target groups + 2 listeners + CodeDeploy
- ECS circuit breaker: auto-rollback on repeated deployment failures
- ECS Exec = SSH replacement for Fargate debugging
- `ScanOnPush: true` = automatic ECR vulnerability scanning

### ECS vs EKS Selection Guide

| Use Case | Service |
|----------|---------|
| Simple container workloads | ECS |
| Existing Kubernetes expertise/tools | EKS |
| Serverless containers (no infra) | ECS Fargate |
| Microservices at scale | Either (EKS for K8s ecosystem) |
| Windows containers | ECS (EC2 launch type) |
| GitOps workflow | EKS (ArgoCD/FluxCD) |
| AWS-native simplicity | ECS |

### ECS Deployment Methods

| Method | File | Strategy |
|--------|------|---------|
| Native ECS | `imagedefinitions.json` | Rolling update |
| CodeDeploy | `taskdef.json` + `appspec.yml` | Blue/Green |
| kubectl (EKS) | Kubernetes manifests | Rolling/Canary |
