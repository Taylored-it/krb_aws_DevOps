# 45 - Event-Driven Operations

## 1. Overview

Event-driven operations replaces scheduled polling and manual intervention with reactive automation triggered by actual state changes. For DOP-C02, this is the overarching operational philosophy that ties together EventBridge, Lambda, Step Functions, SSM, and SNS into cohesive operational workflows.

**Core principle: "Something happened → automatically respond"**

---

## 2. Deep Dive

### Event-Driven Operations vs. Scheduled Operations

```
Scheduled Operations (polling):
  "Every 5 minutes, check if instances need patching"
  "Every hour, scan for non-compliant resources"
  
Problems:
  - Delay between event and response (up to 5 minutes/1 hour)
  - Wasted compute for checking when nothing changed
  - Scale issues: more resources = more checks

Event-Driven Operations:
  "Instance launched → check compliance immediately"
  "Config rule violated → remediate immediately"
  "GuardDuty HIGH finding → isolate within seconds"
  
Benefits:
  - Near-instant response (<1 minute typically)
  - Zero compute cost when no events
  - Scales automatically
  - Audit trail from EventBridge event history
```

### Event Sources in AWS

```
Infrastructure events:
  EC2: instance state changes, spot interruptions, retirement
  Auto Scaling: scale in/out, lifecycle hooks
  ECS: task state changes, service deployment events
  Lambda: function creation, invocation failures
  
Service events:
  RDS: snapshots, failovers, maintenance
  S3: object creates, deletes, lifecycle transitions
  DynamoDB: capacity changes, replica creation
  
Pipeline events:
  CodeCommit: repository changes, PR events
  CodeBuild: build state changes
  CodeDeploy: deployment state changes
  CodePipeline: stage/action state changes
  ECR: image pushes, scan results
  
Security events:
  GuardDuty: threat findings
  Config: compliance violations
  CloudTrail: API calls (via EventBridge)
  Inspector: vulnerability findings
  Macie: sensitive data findings
  IAM Access Analyzer: access findings
  
AWS account events:
  Health: service disruptions, maintenance
  Billing: cost anomalies
  Organizations: account changes
  Service Quotas: quota increases
```

### Building Event Pipelines

```
Event Pipeline:
Source → Router → Filter → Transform → Action → Feedback

Example:
EC2 Launch (source)
  → EventBridge (router)
  → Rule: filter for non-tagged instances
  → Input Transform: extract instance ID
  → Lambda (action): check tags, add missing tags, notify
  → CloudWatch Metric (feedback): TagComplianceEvents counter
```

### Event Bus Architecture

```
Default Bus:
  All AWS service events
  CloudTrail API call events
  Most automation rules here

Custom Bus:
  Custom application events
  Cross-service internal events
  Partner events (SaaS integrations)

Partner Bus:
  SaaS: Salesforce, Zendesk, PagerDuty
  Auto-receives events from partner applications

Cross-Account:
  Account A default bus → Rule → Account B custom bus
  Used for multi-account centralized event processing
```

---

## 3. Configuration & Code Examples

### Complete Operational Event Pipeline

```yaml
# EventBridge rule for EC2 compliance check on launch
EC2LaunchComplianceRule:
  Type: AWS::Events::Rule
  Properties:
    Name: ec2-launch-compliance-check
    State: ENABLED
    EventPattern:
      source:
        - aws.ec2
      detail-type:
        - EC2 Instance State-change Notification
      detail:
        state:
          - running
    Targets:
      - Id: ComplianceCheck
        Arn: !GetAtt ComplianceCheckFunction.Arn

# Rule for Auto Scaling lifecycle hook processing
ASGLifecycleRule:
  Type: AWS::Events::Rule
  Properties:
    Name: asg-lifecycle-configure
    State: ENABLED
    EventPattern:
      source:
        - aws.autoscaling
      detail-type:
        - EC2 Instance-launch Lifecycle Action
    Targets:
      - Id: ConfigureNewInstance
        Arn: !GetAtt InstanceConfigFunction.Arn

# Rule for deployment notifications
DeploymentCompleteRule:
  Type: AWS::Events::Rule
  Properties:
    Name: deployment-complete-notification
    State: ENABLED
    EventPattern:
      source:
        - aws.codedeploy
      detail-type:
        - CodeDeploy Deployment State-change Notification
      detail:
        state:
          - SUCCESS
          - FAILURE
    Targets:
      - Id: DeploymentNotification
        Arn: !Ref DeploymentNotificationTopic
        InputTransformer:
          InputPathsMap:
            app: "$.detail.application"
            group: "$.detail.deploymentGroup"
            state: "$.detail.state"
            deployId: "$.detail.deploymentId"
          InputTemplate: |
            "Deployment <state>: <app>/<group> (ID: <deployId>)"
```

### Lambda: Multi-Action Event Handler

```python
import boto3
import json
from datetime import datetime

def handler(event, context):
    """Central event handler routing to appropriate operations."""
    
    source = event.get('source')
    detail_type = event.get('detail-type')
    detail = event.get('detail', {})
    
    handlers = {
        ('aws.ec2', 'EC2 Instance State-change Notification'): handle_ec2_state_change,
        ('aws.autoscaling', 'EC2 Instance-launch Lifecycle Action'): handle_asg_launch,
        ('aws.codedeploy', 'CodeDeploy Deployment State-change Notification'): handle_deployment,
        ('aws.config', 'Config Rules Compliance Change'): handle_compliance_change,
    }
    
    handler_fn = handlers.get((source, detail_type))
    if handler_fn:
        return handler_fn(event, detail)
    else:
        print(f"No handler for {source}/{detail_type}")
        return {'status': 'unhandled'}

def handle_ec2_state_change(event, detail):
    """Handle EC2 state changes."""
    instance_id = detail['instance-id']
    state = detail['state']
    
    if state == 'running':
        # Check compliance on new instance
        check_and_enforce_tags(instance_id)
        check_security_group_compliance(instance_id)
        register_with_monitoring(instance_id)
    elif state == 'terminated':
        # Cleanup
        deregister_from_monitoring(instance_id)
        archive_instance_records(instance_id)

def handle_asg_launch(event, detail):
    """Handle ASG lifecycle hook - configure new instance."""
    instance_id = detail['EC2InstanceId']
    asg_name = detail['AutoScalingGroupName']
    lifecycle_hook_name = detail['LifecycleHookName']
    
    asg = boto3.client('autoscaling')
    
    try:
        # Install and configure agents via SSM
        ssm = boto3.client('ssm')
        ssm.send_command(
            InstanceIds=[instance_id],
            DocumentName='AWS-RunShellScript',
            Parameters={
                'commands': [
                    'yum install -y amazon-cloudwatch-agent',
                    '/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a start'
                ]
            }
        )
        
        # Signal lifecycle hook: CONTINUE (allow instance into service)
        asg.complete_lifecycle_action(
            LifecycleHookName=lifecycle_hook_name,
            AutoScalingGroupName=asg_name,
            InstanceId=instance_id,
            LifecycleActionResult='CONTINUE'
        )
    except Exception as e:
        print(f"Failed to configure instance {instance_id}: {e}")
        # Signal ABANDON: remove instance from service
        asg.complete_lifecycle_action(
            LifecycleHookName=lifecycle_hook_name,
            AutoScalingGroupName=asg_name,
            InstanceId=instance_id,
            LifecycleActionResult='ABANDON'
        )

def handle_deployment(event, detail):
    """Handle CodeDeploy deployment completion."""
    state = detail['state']
    deployment_id = detail.get('deploymentId')
    application = detail.get('application')
    
    if state == 'FAILURE':
        # Create incident
        ssm = boto3.client('ssm-incidents')
        ssm.start_incident(
            title=f'Deployment Failed: {application}',
            impact=2,
            responsePlanArn='arn:aws:ssm-incidents::123456789012:responseplan/deployment-failure'
        )
    
    # Update deployment record
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('DeploymentAuditLog')
    table.put_item(Item={
        'deploymentId': deployment_id,
        'application': application,
        'state': state,
        'timestamp': datetime.utcnow().isoformat(),
        'eventDetail': json.dumps(detail)
    })

def handle_compliance_change(event, detail):
    """Handle AWS Config compliance change."""
    new_status = detail.get('newEvaluationResult', {}).get('complianceType')
    resource_id = detail.get('resourceId')
    resource_type = detail.get('resourceType')
    rule_name = detail.get('configRuleName')
    
    if new_status == 'NON_COMPLIANT':
        publish_metric('ComplianceViolations', 1, rule_name)
        create_ops_item(resource_id, resource_type, rule_name)

def publish_metric(metric_name, value, dimension_value):
    cw = boto3.client('cloudwatch')
    cw.put_metric_data(
        Namespace='OperationalMetrics',
        MetricData=[{
            'MetricName': metric_name,
            'Value': value,
            'Unit': 'Count',
            'Dimensions': [{'Name': 'Source', 'Value': dimension_value}]
        }]
    )
```

### Event Bus: Cross-Account Operational Events

```yaml
# Central operations account: custom event bus
OperationalEventBus:
  Type: AWS::Events::EventBus
  Properties:
    Name: central-operations

# Allow all org accounts to send events
OperationalBusPolicy:
  Type: AWS::Events::EventBusPolicy
  Properties:
    EventBusName: !Ref OperationalEventBus
    StatementId: AllowOrgAccounts
    Action: events:PutEvents
    Principal: '*'
    Condition:
      Type: StringEquals
      Key: aws:PrincipalOrgID
      Value: !Ref OrganizationId

# Source account: forward deployment events to central bus
ForwardDeploymentEvents:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source:
        - aws.codedeploy
        - aws.codepipeline
    Targets:
      - Id: CentralOpsBus
        Arn: !Sub 'arn:aws:events:us-east-1:CENTRAL_ACCOUNT:event-bus/central-operations'
        RoleArn: !GetAtt EventForwardingRole.Arn
```

---

## 4. DevOps Use Cases

### Use Case 1: Zero-Touch Operations

```
Goal: Operations team handles alerts, not routine tasks

Routine tasks now automated:
  ✓ Instance launched → automatically tagged, monitored, configured
  ✓ Config violation → automatically remediated
  ✓ Certificate expiring in 30 days → automatically renewed
  ✓ EC2 retirement scheduled → automatically migrated
  ✓ Deployment succeeded → automatically update CMDB
  ✓ Cost anomaly detected → automatically notify finance team

Operations team focuses on:
  - Architecture improvements
  - Incident analysis (not firefighting)
  - Automation gap analysis
  - Capacity planning

Result: Operations team handles 80% fewer tickets
```

### Use Case 2: Operational Intelligence Dashboard

```
All operational events → central custom event bus
  → Lambda: categorize and store in DynamoDB
  → DynamoDB Streams → Lambda → aggregate metrics
  → CloudWatch custom namespace: OperationalEvents
  
Dashboard:
  - Events per hour by category (deployments, incidents, compliance)
  - Auto-remediation success rate
  - Mean time between incidents
  - Operations automation coverage %
  - Alert: event rate anomaly (too many failures = potential incident)
```

---

## 5. Integration Points

| Pattern | Services |
|---------|---------|
| Detect infrastructure events | EventBridge, CloudWatch |
| Route and filter | EventBridge rules, Input Transformers |
| Execute actions | Lambda, SSM Automation, Step Functions |
| Notify teams | SNS, AWS Chatbot |
| Track and audit | DynamoDB, CloudWatch Metrics, CloudTrail |
| Human escalation | Incident Manager, OpsCenter |

---

## 6. Exam Traps & Tips

### Trap 1: EventBridge is Not Polling
- EventBridge delivers events within seconds of occurrence
- No polling interval — purely reactive
- For CloudTrail events: slight delay (~15 min from actual API call to EventBridge delivery)
- For native service events (EC2 state, ECS, etc.): near-instant

### Trap 2: Custom Event Buses Require Explicit Policies
- Default bus: all AWS services can publish automatically
- Custom buses: only allowed sources can publish (set via EventBusPolicy)
- Cross-account: source account needs permission to publish to target bus

### Trap 3: EventBridge Retry Behavior
- Default: retry for up to 24 hours with exponential backoff
- Can configure DLQ per rule target for failed deliveries
- Lambda target must succeed within 5 minutes (Lambda timeout limit)

### Trap 4: Event Ordering Not Guaranteed
- EventBridge delivers events but does NOT guarantee strict ordering
- For ordered processing: use SQS FIFO as an intermediary
- Design event handlers to be idempotent (handle duplicate or out-of-order events)

---

## 7. Practice Questions

**Q1.** A DevOps team wants to automatically install the CloudWatch Agent on every EC2 instance as it joins an Auto Scaling Group, before the instance starts receiving traffic. What pattern achieves this?

A) EC2 user data script that runs on boot  
B) ASG Lifecycle Hook (LAUNCHING) → Lambda → SSM Run Command to install agent → Complete lifecycle action → instance allowed into service  
C) EventBridge rule on EC2 running state → Lambda installs agent  
D) AWS Config rule that checks for CloudWatch Agent and installs it if missing

**Answer: B**  
*Explanation:* ASG Lifecycle Hooks pause the instance in a PENDING:WAIT state before it joins the target group. This allows setup tasks (installing agents, configuring software) to complete before the instance receives traffic. Option C (EventBridge on running state) happens AFTER the instance is in service and could already be receiving traffic. Lifecycle Hooks guarantee setup before service.

---

**Q2.** A company wants all operational events (deployments, incidents, compliance violations) from 20 AWS accounts to be visible in a single operations dashboard. What architecture achieves this?

A) Create cross-account IAM roles for the operations team to check each account  
B) Create a custom event bus in the central operations account with an EventBusPolicy allowing all org accounts; in each source account, create EventBridge rules forwarding relevant events to the central bus  
C) Use CloudWatch cross-account dashboards to pull metrics from each account  
D) Configure SNS topics in each account that forward to a central SNS topic

**Answer: B**  
*Explanation:* A custom event bus in the central account with `aws:PrincipalOrgID` condition in the EventBusPolicy allows all organization accounts to publish events. Each source account has EventBridge rules forwarding relevant events to the central bus. The central account then processes all events from a single bus, enabling unified dashboards and automation. This scales automatically as new accounts join the organization.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Event-driven = reactive (triggered by events) vs. scheduled (polling)
- EventBridge is the routing layer; Lambda/SSM is the execution layer
- Custom event buses require explicit `EventBusPolicy` for allowed publishers
- ASG Lifecycle Hooks = setup before serving traffic (LAUNCHING) or cleanup before removal (TERMINATING)
- Events are at-least-once; design handlers to be **idempotent**
- EventBridge retry: up to 24 hours with exponential backoff

### Operational Event Pipeline

```
AWS Service Event
    ↓
EventBridge (filter + route)
    ↓
Target: Lambda / SSM / Step Functions
    ↓
Action: remediate / notify / record
    ↓
Feedback: CloudWatch metric / DynamoDB audit log
```
