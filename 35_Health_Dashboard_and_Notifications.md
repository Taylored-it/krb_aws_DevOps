# 35 - AWS Health Dashboard and Notifications

## 1. Overview

AWS Health provides personalized information about AWS service health, scheduled maintenances, and account-specific issues. For DOP-C02, Health is important for automated response to AWS infrastructure issues, proactive maintenance planning, and integration with operational workflows.

**Two components:**
- **Service Health Dashboard** — Global AWS service status (public)
- **Account Health Dashboard** (Personal Health Dashboard) — Account-specific events and impact

---

## 2. Deep Dive

### Service Health vs. Account Health

```
Service Health Dashboard (health.aws.amazon.com):
  - Public information
  - Shows AWS service status across all regions
  - Not account-specific

Account Health Dashboard:
  - Personalized to YOUR account
  - Shows events affecting YOUR resources specifically
  - Includes: maintenance notifications, open issues, scheduled changes
  - Accessible via AWS console at phd.aws.amazon.com
  - Also available via AWS Health API
```

### Health Event Types

```
Issue events:
  - Active AWS infrastructure problems affecting your resources
  - Example: EC2 instance hardware impairment
  - Require immediate operational response

Scheduled Change events:
  - Planned maintenance affecting your resources
  - Example: RDS instance maintenance window
  - Allow proactive preparation

Account Notification events:
  - Informational alerts for your account
  - Example: security notifications, software updates
  - No action required but worth monitoring
```

### AWS Health API and EventBridge Integration

```
Account Health events → EventBridge (automatically)
  → Your EventBridge rule can match these events
  → Automate response to AWS infrastructure issues
```

**Health event structure:**
```json
{
  "version": "0",
  "source": "aws.health",
  "detail-type": "AWS Health Event",
  "detail": {
    "eventArn": "arn:aws:health:us-east-1::event/EC2/AWS_EC2_HARDWARE_MAINTENANCE_SCHEDULED/...",
    "service": "EC2",
    "eventTypeCode": "AWS_EC2_HARDWARE_MAINTENANCE_SCHEDULED",
    "eventTypeCategory": "scheduledChange",
    "startTime": "Mon, 15 Jan 2024 14:00:00 GMT",
    "endTime": "Mon, 15 Jan 2024 16:00:00 GMT",
    "eventDescription": [
      {
        "language": "en_US",
        "latestDescription": "AWS will perform hardware maintenance..."
      }
    ],
    "affectedEntities": [
      {
        "entityValue": "i-1234567890abcdef0",
        "statusCode": "IMPAIRED"
      }
    ]
  }
}
```

### AWS Health Organizational View

```
AWS Organizations:
  - Health aggregates events across ALL organization accounts
  - Management account (or delegated admin) sees all accounts' events
  - Available via Health API: DescribeEventsForOrganization
  - EventBridge: `detail.affectedAccount` field contains affected account ID
```

---

## 3. Configuration & Code Examples

### EventBridge Rules for Health Events

```yaml
# Alert on ANY AWS service issue affecting your account
AWSHealthIssueRule:
  Type: AWS::Events::Rule
  Properties:
    Name: aws-health-issue-notification
    State: ENABLED
    EventPattern:
      source:
        - aws.health
      detail-type:
        - AWS Health Event
      detail:
        eventTypeCategory:
          - issue
    Targets:
      - Id: OpsAlertTopic
        Arn: !Ref OpsAlertTopic
        InputTransformer:
          InputPathsMap:
            service: "$.detail.service"
            eventType: "$.detail.eventTypeCode"
            description: "$.detail.eventDescription[0].latestDescription"
            startTime: "$.detail.startTime"
          InputTemplate: |
            "AWS Health ISSUE: <service> - <eventType> starting <startTime>. Description: <description>"

# Alert on scheduled maintenance with affected instance IDs
ScheduledMaintenanceRule:
  Type: AWS::Events::Rule
  Properties:
    Name: aws-health-scheduled-maintenance
    State: ENABLED
    EventPattern:
      source:
        - aws.health
      detail-type:
        - AWS Health Event
      detail:
        eventTypeCategory:
          - scheduledChange
        service:
          - EC2
          - RDS
    Targets:
      - Id: MaintenanceLambda
        Arn: !GetAtt MaintenanceHandlerFunction.Arn

# EC2 hardware retirement: migrate instances proactively
EC2RetirementRule:
  Type: AWS::Events::Rule
  Properties:
    Name: ec2-retirement-auto-replace
    State: ENABLED
    EventPattern:
      source:
        - aws.health
      detail-type:
        - AWS Health Event
      detail:
        service:
          - EC2
        eventTypeCode:
          - AWS_EC2_INSTANCE_RETIREMENT_SCHEDULED
    Targets:
      - Id: AutoMigrateFunction
        Arn: !GetAtt EC2MigrationFunction.Arn
```

### Automated EC2 Maintenance Response

```python
import boto3

ec2 = boto3.client('ec2')
sns = boto3.client('sns')

def handler(event, context):
    """
    Auto-respond to EC2 scheduled maintenance events.
    Strategies:
    1. If in ASG: terminate and let ASG replace
    2. If standalone: notify owner and stop (if safe)
    """
    detail = event['detail']
    event_type = detail['eventTypeCode']
    affected_entities = detail.get('affectedEntities', [])
    
    instance_ids = [e['entityValue'] for e in affected_entities 
                    if e['entityValue'].startswith('i-')]
    
    print(f"Health event {event_type} affecting instances: {instance_ids}")
    
    for instance_id in instance_ids:
        handle_instance(instance_id, event_type)

def handle_instance(instance_id, event_type):
    """Decide how to handle each affected instance."""
    
    # Get instance details
    response = ec2.describe_instances(InstanceIds=[instance_id])
    instance = response['Reservations'][0]['Instances'][0]
    
    # Check if in Auto Scaling Group
    tags = {t['Key']: t['Value'] for t in instance.get('Tags', [])}
    asg_name = tags.get('aws:autoscaling:groupName')
    
    if asg_name:
        # Safe to terminate: ASG will replace it
        print(f"Instance {instance_id} in ASG {asg_name} — terminating for replacement")
        ec2.terminate_instances(InstanceIds=[instance_id])
    else:
        # Standalone instance: notify owner
        owner = tags.get('Owner', 'unknown')
        environment = tags.get('Environment', 'unknown')
        
        if environment == 'production':
            # Production standalone: escalate
            sns.publish(
                TopicArn='arn:aws:sns:us-east-1:123456789012:ops-critical',
                Subject=f'URGENT: Production EC2 Maintenance Required',
                Message=f'Instance {instance_id} (owner: {owner}) has scheduled maintenance. Manual action required.'
            )
        else:
            # Non-production: auto-stop
            ec2.stop_instances(InstanceIds=[instance_id])
            sns.publish(
                TopicArn='arn:aws:sns:us-east-1:123456789012:ops-info',
                Message=f'Stopped {environment} instance {instance_id} due to scheduled maintenance. Will restart after maintenance window.'
            )
```

### Multi-Account Health Monitoring

```python
import boto3

def get_org_health_events():
    """Get health events across all organization accounts."""
    health = boto3.client('health', region_name='us-east-1')  # Health API is global, us-east-1 endpoint
    
    # Enable organizational view first (do once):
    # health.enable_health_service_access_for_organization()
    
    events = []
    paginator = health.get_paginator('describe_events_for_organization')
    
    for page in paginator.paginate(
        filter={
            'eventStatusCodes': ['open', 'upcoming'],
            'eventTypeCategories': ['issue', 'scheduledChange']
        }
    ):
        events.extend(page['events'])
    
    # Get affected accounts for each event
    for event in events:
        accounts_response = health.describe_affected_accounts_for_organization(
            eventArn=event['arn']
        )
        event['affectedAccounts'] = accounts_response['affectedAccounts']
    
    return events
```

---

## 4. DevOps Use Cases

### Use Case 1: Proactive EC2 Retirement Response

```
AWS Health event: EC2 instance retirement scheduled in 2 weeks
  ↓
EventBridge rule matches: AWS_EC2_INSTANCE_RETIREMENT_SCHEDULED
  ↓
Lambda: Check if instance is in ASG
  - YES: Schedule termination 1 hour before maintenance window
          → ASG will launch replacement on healthy hardware
  - NO: Create Jira ticket, notify ops team
         → Manual replacement within SLA window
  ↓
SNS notification to ops team with affected instance IDs
  and timeline
```

### Use Case 2: Service Disruption Communication

```
AWS Health event: S3 regional disruption in eu-west-1
  ↓
EventBridge rule: service=S3, category=issue
  ↓
Lambda:
  1. Check if our S3 buckets are in affected region
  2. If YES:
     - Post to Slack #incidents: "AWS S3 eu-west-1 disruption in progress"
     - Create incident in PagerDuty
     - If we have multi-region S3 replication: switch to backup region
  3. Monitor for resolution event (eventStatusCode: closed)
  4. Post resolution message when event closes
```

### Use Case 3: Organization-Wide Health Dashboard

```
Central operations account:
  ↓
EventBridge rule: source=aws.health (all categories)
  ↓
Lambda: Process event with affectedAccount field
  → Store in DynamoDB: {eventId, accountId, service, severity, status, description}
  ↓
CloudWatch Dashboard: 
  - Current active health events by account
  - Historical event frequency by service
  
Weekly report Lambda:
  - Query DynamoDB for past week's events
  - Generate PDF report for management
```

---

## 5. Integration Points

| Service | Health Dashboard Integration |
|---------|------------------------------|
| **EventBridge** | Health events automatically flow to EventBridge |
| **SNS** | Notification target for health event alerts |
| **Lambda** | Automated response to maintenance and issue events |
| **Organizations** | Organization-wide health event aggregation |
| **Chatbot** | AWS Chatbot can forward health events to Slack/Chime |
| **Incident Manager** | Create incidents from critical health events |
| **SSM** | Run maintenance runbooks when scheduled events occur |

---

## 6. Exam Traps & Tips

### Trap 1: Health API Region
- AWS Health API endpoint is **global** but requests must go to `us-east-1`
- `boto3.client('health', region_name='us-east-1')` — always specify us-east-1
- EventBridge rules must be in us-east-1 for global Health events

### Trap 2: Organization Health vs. Account Health
- Default: Health Dashboard shows only events for the current account
- To see all org accounts: must enable organizational view via API
- `health.enable_health_service_access_for_organization()` — run once from management account

### Trap 3: Health vs. Service Health Dashboard
- **Service Health Dashboard** = public, global AWS status
- **Account Health Dashboard** = private, account-specific events
- For operational automation: use Account Health via EventBridge (not the public dashboard)

### Trap 4: Scheduled Change Events Lead Time
- AWS typically sends scheduled change events 2-4 weeks before maintenance
- Use this lead time to proactively migrate or prepare
- Don't wait for the maintenance window — automate early migration

---

## 7. Practice Questions

**Q1.** A DevOps team wants to automatically migrate EC2 instances when AWS schedules hardware maintenance on the underlying host. What is the most automated approach?

A) Monitor the Service Health Dashboard manually and migrate instances when needed  
B) Create an EventBridge rule matching `AWS_EC2_INSTANCE_RETIREMENT_SCHEDULED` Health events, trigger a Lambda that terminates instances in ASGs and notifies owners of standalone instances  
C) Set up a cron job to call the EC2 describe-instances API and check maintenance flags  
D) Enable enhanced EC2 monitoring to detect hardware issues

**Answer: B**  
*Explanation:* AWS Health automatically sends `AWS_EC2_INSTANCE_RETIREMENT_SCHEDULED` events to EventBridge when hardware retirement is planned (typically 2-4 weeks in advance). An EventBridge rule can trigger a Lambda that handles each case: terminate ASG instances (replaced automatically) and notify owners of standalone instances. This is fully automated and proactive.

---

**Q2.** An operations team in a central account wants to receive alerts for health events affecting ANY account in their AWS Organization. What must be configured?

A) Create an EventBridge rule in each member account forwarding to the central account  
B) Enable AWS Health organizational view using `EnableHealthServiceAccessForOrganization` from the management account, then use EventBridge with the `detail.affectedAccount` field to route events  
C) Create a CloudWatch Alarm on the Health Dashboard metrics  
D) Use AWS Config aggregator to collect health events

**Answer: B**  
*Explanation:* AWS Health organizational view must be explicitly enabled from the management account. Once enabled, Health events for all organization accounts appear in the EventBridge event stream with the `affectedAccount` field identifying which account is impacted. EventBridge rules in the management account can then match and route these events to a central operations workflow.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- AWS Health API endpoint = **us-east-1** (always)
- EventBridge rules for Health events must be in **us-east-1**
- Organization Health view requires enabling via management account API
- Event types: `issue` (active problems), `scheduledChange` (maintenance), `accountNotification` (info)
- Health events provide advance notice (2-4 weeks for hardware retirement)
- **Personal Health Dashboard** = account-specific; **Service Health Dashboard** = public

### Response Pattern

```
Health Event → EventBridge → Lambda
  EC2 retirement → terminate ASG instances (auto-replace)
  RDS maintenance → notify DBA team
  Service issue → post to incident channel
  Scheduled change → trigger maintenance runbook
```
