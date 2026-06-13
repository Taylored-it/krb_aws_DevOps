# 15 - AWS OpsWorks (Chef and Puppet)

## 1. Overview

AWS OpsWorks is a **configuration management service** that provides managed instances of Chef and Puppet — two popular configuration management tools. It automates server configuration, deployment, and management.

**Three variants of OpsWorks:**
1. **OpsWorks for Chef Automate** — Managed Chef Automate server
2. **OpsWorks for Puppet Enterprise** — Managed Puppet Enterprise server
3. **OpsWorks Stacks** (Legacy) — AWS's custom stack-based deployment model

> **Exam note:** OpsWorks is a lower-priority topic on DOP-C02 compared to Systems Manager, CloudFormation, and CDK. Focus on key distinctions, use cases, and when to choose OpsWorks over alternatives.

**Where it fits:**
```
[Chef/Puppet Recipes/Manifests]
        |
        v
[OpsWorks Chef/Puppet Server]
        |
        | (agent-based configuration)
        v
[EC2 Instances / On-Premises Servers]
        |
        v
[Configured Application Servers]
```

---

## 2. Deep Dive

### OpsWorks for Chef Automate

**What it manages:**
- Provides a fully managed Chef Automate server
- Handles server patching, backups, and updates
- You manage: cookbooks (recipes), nodes, compliance profiles

**Key components:**
- **Chef Automate server** — Central management
- **Chef Infra client** — Agent on each managed node
- **Cookbooks** — Collections of recipes (like CloudFormation templates for config)
- **Recipes** — Instructions for configuring a server (install packages, configure files)
- **Nodes** — EC2 instances or on-premise servers managed by Chef

**Use cases:**
- Large-scale server configuration management
- Continuous compliance checking
- Existing Chef infrastructure migration to AWS

```
Chef Cookbook Example (Ruby DSL):
  package 'httpd' do
    action :install
  end
  
  service 'httpd' do
    action [:enable, :start]
  end
  
  template '/etc/httpd/conf.d/myapp.conf' do
    source 'httpd.conf.erb'
    variables(port: 8080)
  end
```

### OpsWorks for Puppet Enterprise

**What it manages:**
- Fully managed Puppet Enterprise server
- Puppet manifests and modules for configuration management
- Compliance reporting via Puppet's built-in tools

**Key components:**
- **Puppet server** — Central catalog server
- **Puppet agent** — On each node
- **Modules** — Reusable Puppet code
- **Manifests** — Puppet configuration code

**Use cases:**
- Existing Puppet infrastructure
- Windows server management (Puppet has strong Windows support)
- Compliance enforcement across large fleets

### OpsWorks Stacks (Legacy)

**OpsWorks Stacks** is AWS's proprietary stack-based model (built on top of Chef):

**Stack hierarchy:**
```
Stack (environment grouping: region, VPC, OS)
└── Layer (logical tier: web, app, database)
    └── Instances (EC2 instances in the layer)
        └── Apps (deployed applications)
```

**Lifecycle events in OpsWorks Stacks:**
1. `Setup` — When instance finishes booting
2. `Configure` — When instance enters/leaves online state, or elastic IP assigned
3. `Deploy` — When app is deployed
4. `Undeploy` — When app is removed
5. `Shutdown` — When instance is stopped

**Instance types:**
- **24/7 instances** — Always running
- **Time-based instances** — Run on schedule (e.g., 9 AM - 5 PM)
- **Load-based instances** — Auto-scale based on load metrics

> **Exam note:** OpsWorks Stacks is in maintenance mode. AWS recommends migrating to Systems Manager, CloudFormation, or ECS. The exam may test it in the context of legacy systems.

---

### When to Use OpsWorks vs. Systems Manager

| Scenario | Prefer |
|----------|--------|
| Existing Chef/Puppet infrastructure | OpsWorks (managed Chef/Puppet) |
| New greenfield infrastructure | Systems Manager |
| Windows + Linux mixed fleet | Puppet (better Windows support) |
| AWS-native automation | Systems Manager |
| Compliance-heavy (CIS benchmarks) | Chef Automate or Puppet (built-in compliance) |
| Simple scripts/commands at scale | Systems Manager Run Command |
| Patch management | Systems Manager Patch Manager |

---

## 3. Configuration & Code Examples

### OpsWorks Stacks in CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyStack:
    Type: AWS::OpsWorks::Stack
    Properties:
      Name: MyWebAppStack
      ServiceRoleArn: !GetAtt OpsWorksServiceRole.Arn
      DefaultInstanceProfileArn: !GetAtt OpsWorksInstanceProfile.Arn
      DefaultOs: Amazon Linux 2
      DefaultRootDeviceType: ebs
      VpcId: !Ref MyVPC
      DefaultSubnetId: !Ref PrivateSubnet
      ConfigurationManager:
        Name: Chef
        Version: '14'
      UseCustomCookbooks: true
      CustomCookbooksSource:
        Type: git
        Url: https://github.com/myorg/my-cookbooks.git
        Revision: main

  WebLayer:
    Type: AWS::OpsWorks::Layer
    Properties:
      StackId: !Ref MyStack
      Name: WebServer
      Type: custom
      Shortname: web
      EnableAutoHealing: true
      AutoAssignElasticIps: false
      AutoAssignPublicIps: false
      CustomRecipes:
        Setup:
          - 'myapp::setup'
        Configure:
          - 'myapp::configure'
        Deploy:
          - 'myapp::deploy'
        Undeploy:
          - 'myapp::undeploy'
        Shutdown:
          - 'myapp::shutdown'
```

---

## 4. DevOps Use Cases

### Use Case 1: Migrating On-Premises Chef Infrastructure
```
On-Premises Chef Server:
  → Migrate to OpsWorks for Chef Automate
  → Register existing EC2 instances as Chef nodes
  → Reuse existing cookbooks with minor modifications
  → Gain managed server (patches, backups, HA)
```

### Use Case 2: Compliance Enforcement
```
OpsWorks Chef Automate:
  → Apply CIS benchmark compliance profiles
  → Chef Automate dashboard shows compliance status per node
  → Failed compliance checks → alert via SNS
  → Auto-remediate via Chef recipe runs
```

### Use Case 3: Legacy OpsWorks Stacks Migration Path
```
Current: OpsWorks Stacks with Chef recipes
Migration:
  1. Convert recipes to Systems Manager Run Command documents
  2. Replace OpsWorks instance management with Auto Scaling Groups
  3. Replace app deployment with CodeDeploy
  4. Replace lifecycle events with EventBridge + SSM Automation
```

---

## 5. Integration Points

| Service | OpsWorks Integration |
|---------|---------------------|
| **EC2** | Managed nodes |
| **Auto Scaling** | OpsWorks Stacks load-based scaling |
| **ELB** | OpsWorks Stacks layer load balancing |
| **S3** | Cookbook storage, backups |
| **IAM** | Service role + instance profiles |
| **CloudTrail** | Audit OpsWorks API calls |
| **CloudWatch** | Instance metrics monitoring |

---

## 6. Exam Traps & Tips

### Trap 1: OpsWorks Stacks vs. Chef/Puppet Managed
- OpsWorks Stacks = AWS proprietary model (uses Chef internally but is its own thing)
- OpsWorks for Chef Automate = actual managed Chef Automate server
- These are different products within the "OpsWorks" family

### Trap 2: OpsWorks Stacks Lifecycle Events
- Five lifecycle events: Setup, Configure, Deploy, Undeploy, Shutdown
- `Configure` runs on ALL instances in a stack when ANY instance changes state
- This is how instances are notified about topology changes

### Trap 3: OpsWorks vs. Systems Manager
- The exam may present scenarios where either could work
- If question asks about "existing Chef/Puppet infrastructure" → OpsWorks
- If question asks about new AWS-native automation → Systems Manager
- If question asks about "patching" → Systems Manager Patch Manager

### Tip: OpsWorks is Being Phased Out
- OpsWorks Stacks end of life: May 26, 2024 (ended)
- OpsWorks for Chef Automate and Puppet Enterprise: Still available
- New workloads should prefer Systems Manager, CloudFormation, or ECS

---

## 7. Practice Questions

**Q1.** A company has been using Chef on-premises for 5 years to manage configuration of 500 Linux servers. They are migrating to AWS and want to continue using Chef with minimal changes to their cookbooks. Which AWS service should they use?

A) AWS Systems Manager with Run Command  
B) AWS OpsWorks Stacks  
C) AWS OpsWorks for Chef Automate  
D) AWS Elastic Beanstalk with custom AMI

**Answer: C**  
*Explanation:* OpsWorks for Chef Automate provides a fully managed Chef Automate server on AWS. Existing cookbooks can be used with minimal modifications. It handles the operational burden of managing the Chef server (HA, patching, backups). This is the path of least resistance for existing Chef users migrating to AWS.

---

**Q2.** In OpsWorks Stacks, a new application version is deployed to the web server layer. Which lifecycle event runs on all instances in the layer?

A) Setup  
B) Configure  
C) Deploy  
D) Undeploy

**Answer: C**  
*Explanation:* The `Deploy` lifecycle event runs on instances in a layer when an application is deployed via the OpsWorks console or API. The `Configure` event would also run on all instances in a stack when the stack's configuration changes, but deployment-specific actions are handled by `Deploy`.

---

**Q3.** A DevOps team has OpsWorks Stacks managing their EC2 fleet but wants to migrate away from OpsWorks Stacks (which is being deprecated). Which combination of AWS services provides the most equivalent functionality?

A) Elastic Beanstalk for application deployment + CloudWatch for monitoring  
B) Auto Scaling Groups + CodeDeploy for deployments + Systems Manager for configuration management  
C) ECS with Fargate + ECR for container management  
D) CloudFormation + Lambda for automation

**Answer: B**  
*Explanation:* OpsWorks Stacks provides instance management (ASG equivalent), deployment automation (CodeDeploy equivalent), and configuration management (Systems Manager equivalent). The most direct replacement combines these three services, giving the same capabilities with AWS-native tools that are actively developed.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- OpsWorks = 3 products: Stacks (legacy/deprecated), Chef Automate (managed), Puppet Enterprise (managed)
- OpsWorks Stacks lifecycle: Setup → Configure → Deploy → Undeploy → Shutdown
- `Configure` event = runs on ALL instances when ANY topology change occurs
- For new workloads → prefer Systems Manager over OpsWorks Stacks
- For existing Chef/Puppet users → OpsWorks for Chef Automate / Puppet Enterprise

### When to Choose OpsWorks

| Condition | Choice |
|-----------|--------|
| Existing Chef infrastructure | OpsWorks for Chef Automate |
| Existing Puppet infrastructure | OpsWorks for Puppet Enterprise |
| Windows configuration management | Puppet Enterprise |
| New AWS-native solution | Systems Manager + CloudFormation |
| Container workloads | ECS/EKS (not OpsWorks) |
