# 42 - AWS Systems Manager Incident Manager

## 1. Overview

AWS Systems Manager Incident Manager is an incident management service that helps teams prepare for, detect, respond to, and recover from operational incidents. For DOP-C02, Incident Manager integrates with CloudWatch Alarms, EventBridge, and OpsCenter to automate incident creation, escalation, and remediation runbooks.

**Core capabilities:**
- Automated incident creation from CloudWatch Alarms, EventBridge rules, or manually
- Runbook execution (SSM Automation) during incidents
- Escalation plans with on-call rotation integration
- Post-incident analysis (COE — Correction of Error reports)
- Contact and escalation management (SNS + SMS + voice)

---

## 2. Deep Dive

### Incident Manager Components

```
Contacts:
  - Individual contacts with notification channels
  - Channels: Email, SMS, voice call
  - Engagement plans: notification after X minutes, escalate if not acknowledged

Escalation Plans:
  - Stage 1: Alert primary on-call (5 min)
  - Stage 2: Alert secondary + team lead (15 min)
  - Stage 3: Alert VP + management (30 min)

Response Plans:
  - Template for incidents of a specific type
  - Defines: title, impact, contacts, runbooks, ChatOps channel
  - Used by EventBridge/CloudWatch to create standardized incidents

Incidents:
  - Created automatically or manually
  - Tracks: timeline, metrics, runbook executions, related findings
  - Dashboard with chat channel (Slack/Chime) integration

Post-Incident Analysis:
  - Timeline of events
  - Contributing factors
  - Action items with owners and due dates
```

### Incident Lifecycle

```
1. Detection:
   CloudWatch Alarm (ALARM state) → Incident Manager
   EventBridge rule → Incident Manager
   Manual creation via console/API

2. Engagement:
   Incident Manager → Contact plan → notify on-call
   If not acknowledged within timeout → escalate

3. Response:
   Runbook execution (SSM Automation)
   Team collaboration in incident channel (Slack/Chime)
   Timeline tracking

4. Resolution:
   Team resolves the issue
   Incident closed with resolution notes

5. Post-Incident:
   Incident Manager → Post-incident analysis document
   Action items created and assigned
```

### ChatOps Integration

```
Incident created → Slack channel notification
  - Incident title, severity, impact
  - Link to incident dashboard
  
Team collaborates in channel:
  - /ssmincidents list → see open incidents
  - /ssmincidents acknowledge → acknowledge alert
  - Auto-posted: runbook progress updates
  - Auto-posted: metric graphs showing issue
```

---

## 3. Configuration & Code Examples

### CloudFormation: Response Plan and Integration

```yaml
# Contact with escalation
OnCallEngineer:
  Type: AWS::SSMContacts::Contact
  Properties:
    Alias: oncall-engineer
    DisplayName: On-Call Engineer
    Type: PERSONAL
    Plan:
      - DurationInMinutes: 5
        Targets:
          - ChannelTargetInfo:
              ContactChannelId: !Ref EngineerEmailChannel
              RetryIntervalInMinutes: 2
      - DurationInMinutes: 10
        Targets:
          - ChannelTargetInfo:
              ContactChannelId: !Ref EngineerSMSChannel
              RetryIntervalInMinutes: 5

EngineerEmailChannel:
  Type: AWS::SSMContacts::ContactChannel
  Properties:
    ContactId: !Ref OnCallEngineer
    ChannelName: engineer-email
    ChannelType: EMAIL
    DeliveryAddress:
      SimpleAddress: engineer@company.com

EscalationPlan:
  Type: AWS::SSMContacts::Contact
  Properties:
    Alias: production-escalation
    DisplayName: Production Escalation
    Type: ESCALATION
    Plan:
      - DurationInMinutes: 15
        Targets:
          - ContactTargetInfo:
              ContactId: !Ref OnCallEngineer
              IsEssential: true
      - DurationInMinutes: 30
        Targets:
          - ContactTargetInfo:
              ContactId: !Ref TeamLead
              IsEssential: true

# Response plan for production incidents
ProductionResponsePlan:
  Type: AWS::SSMIncidents::ResponsePlan
  Properties:
    Name: production-incident
    IncidentTemplate:
      Title: Production Incident
      Impact: 1    # 1=critical, 2=high, 3=medium, 4=low, 5=informational
      Summary: Production environment experiencing issues
      NotificationTargets:
        - SnsTopicArn: !Ref IncidentNotificationTopic
    Engagements:
      - !GetAtt EscalationPlan.Arn
    Actions:
      - SsmAutomation:
          DocumentName: !Ref DiagnosticsRunbook
          RoleArn: !GetAtt IncidentAutomationRole.Arn
          DocumentVersion: $DEFAULT
    ChatChannel:
      ChatbotSns:
        - !Ref IncidentNotificationTopic

# CloudWatch Alarm → Incident Manager
ProductionAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: production-service-down
    MetricName: HealthyHostCount
    Namespace: AWS/ApplicationELB
    Statistic: Minimum
    Period: 60
    EvaluationPeriods: 2
    Threshold: 1
    ComparisonOperator: LessThanThreshold
    AlarmActions:
      - !Sub 'arn:aws:ssm-incidents::${AWS::AccountId}:responseplan/production-incident'
```

### SSM Automation Runbook for Incident Response

```yaml
# Diagnostics runbook that runs automatically when incident is created
DiagnosticsRunbook:
  Type: AWS::SSM::Document
  Properties:
    DocumentType: Automation
    Content:
      schemaVersion: '0.3'
      description: Automated diagnostics for production incident
      parameters:
        IncidentArn:
          type: String
      mainSteps:
        - name: GatherECSMetrics
          action: aws:executeScript
          inputs:
            Runtime: python3.8
            Handler: gather_metrics
            Script: |
              import boto3
              def gather_metrics(events, context):
                  ecs = boto3.client('ecs')
                  cw = boto3.client('cloudwatch')
                  
                  # Get ECS service health
                  services = ecs.describe_services(
                      cluster='production',
                      services=['web-api']
                  )['services']
                  
                  status_summary = {}
                  for service in services:
                      status_summary[service['serviceName']] = {
                          'runningCount': service['runningCount'],
                          'desiredCount': service['desiredCount'],
                          'pendingCount': service['pendingCount']
                      }
                  
                  return {'serviceStatus': status_summary}
        
        - name: UpdateIncidentWithDiagnostics
          action: aws:executeAwsApi
          inputs:
            Service: ssm-incidents
            Api: UpdateRelatedItems
            IncidentRecordArn: '{{ IncidentArn }}'
            RelatedItemsUpdate:
              itemToAdd:
                title: Diagnostics Report
                identifier:
                  value:
                    url: 'https://console.aws.amazon.com/cloudwatch'
                  type: URL
```

### EventBridge to Incident Manager

```yaml
# EventBridge rule: create incident on GuardDuty HIGH finding
GuardDutyIncidentRule:
  Type: AWS::Events::Rule
  Properties:
    Name: guardduty-high-to-incident
    State: ENABLED
    EventPattern:
      source:
        - aws.guardduty
      detail-type:
        - GuardDuty Finding
      detail:
        severity:
          - numeric:
              - ">="
              - 7.0
    Targets:
      - Id: CreateIncident
        Arn: !Sub 'arn:aws:ssm-incidents::${AWS::AccountId}:responseplan/security-incident'
        RoleArn: !GetAtt EventBridgeIncidentRole.Arn
        InputTransformer:
          InputPathsMap:
            title: "$.detail.title"
            severity: "$.detail.severity"
          InputTemplate: |
            {
              "title": "GuardDuty HIGH Finding: <title>",
              "impact": 2
            }
```

---

## 4. DevOps Use Cases

### Use Case 1: Full Incident Response Automation

```
CloudWatch Alarm: ALB healthy hosts drops to 0
  ↓
Incident Manager: creates incident automatically
  ├── Sends SNS notification to #prod-incidents Slack channel
  ├── Starts escalation: pages on-call engineer via SMS
  └── Runs diagnostic runbook automatically:
      - Collect ECS service status
      - Collect recent CloudWatch metrics
      - Check recent deployments in CodeDeploy
      - Post summary to incident timeline

On-call engineer acknowledges:
  - Reviews auto-collected diagnostics
  - Determines: bad deployment 2 hours ago
  - Triggers rollback via Incident Manager action
  - Incident resolved → closed with resolution notes

Post-incident:
  Incident Manager → auto-generates COE template
  Team fills in: root cause, contributing factors, action items
  Action items assigned with owners and due dates
```

### Use Case 2: Security Incident Response

```
GuardDuty HIGH finding: InstanceCredentialExfiltration
  ↓
EventBridge → Incident Manager response plan "security-incident"
  ├── Engage: security on-call, CISO
  ├── Run runbook: isolate-instance (SSM Automation)
  └── Post to #security-incidents Slack channel

Security team investigates via Detective
  - Timeline: credentials stolen at 14:23
  - Actions taken with credentials: 5 S3 GetObject calls
  - Data accessed: non-sensitive logs (low impact)

Incident closed at 15:45 (82 minutes)
COE document: how to prevent credential theft
```

---

## 5. Integration Points

| Service | Incident Manager Integration |
|---------|------------------------------|
| **CloudWatch Alarms** | Alarm action: directly creates incidents |
| **EventBridge** | Rules target response plans to create incidents |
| **SSM Automation** | Runbooks execute automatically during incidents |
| **OpsCenter** | OpsItems created alongside incidents |
| **AWS Chatbot** | Slack/Chime channel for incident collaboration |
| **SNS** | Contact notification via SNS |
| **GuardDuty/Security Hub** | Security findings create security incidents |
| **Step Functions** | Complex response workflows |

---

## 6. Exam Traps & Tips

### Trap 1: Incident Manager ≠ OpsCenter
- **OpsCenter**: tracks operational issues as OpsItems (single service, simple tracking)
- **Incident Manager**: full incident lifecycle (engagement, runbooks, escalation, post-mortem)
- For complex multi-stakeholder incidents → Incident Manager
- For simple operational tasks/issues → OpsCenter

### Trap 2: Response Plans = Templates
- Response plans define the template for incident response
- CloudWatch alarms and EventBridge rules reference response plan ARNs
- One response plan can be used by many different alarm/event triggers

### Trap 3: Incident Manager vs. AWS Health
- AWS Health = external AWS infrastructure events affecting your account
- Incident Manager = internal application/operational incidents you create/manage
- Both can be wired together: Health event → EventBridge → Incident Manager

---

## 7. Practice Questions

**Q1.** A company wants to ensure that when any production CloudWatch Alarm fires, an incident is automatically created, the on-call engineer is paged via SMS, and a diagnostic runbook runs automatically. Which service and configuration achieves this?

A) CloudWatch Alarm → SNS → Lambda → PagerDuty  
B) CloudWatch Alarm action set to Incident Manager Response Plan ARN; Response Plan configured with escalation contacts and SSM Automation runbook  
C) EventBridge rule targeting Step Functions with a state machine for incident management  
D) CloudWatch Alarm → OpsCenter OpsItem with notification

**Answer: B**  
*Explanation:* CloudWatch Alarms support Incident Manager Response Plan ARNs as alarm actions. When the alarm fires, Incident Manager automatically creates an incident, engages the contacts defined in the response plan's escalation schedule (which can include SMS via SSM Contacts), and executes the specified SSM Automation runbook. This is a native, fully integrated solution.

---

**Q2.** What is the key difference between AWS Systems Manager OpsCenter and Incident Manager?

A) OpsCenter handles security incidents; Incident Manager handles operational incidents  
B) OpsCenter is for tracking and managing individual operational issues; Incident Manager provides a complete incident response lifecycle including engagement, escalation, runbooks, and post-incident analysis  
C) OpsCenter is real-time; Incident Manager is used post-incident  
D) They are functionally equivalent

**Answer: B**  
*Explanation:* OpsCenter manages individual OpsItems (work items for operations teams) with investigation and runbook association. Incident Manager provides the full incident management lifecycle: detection, automatic engagement/paging, escalation plans, collaborative response with ChatOps, and post-incident analysis (COE). Incident Manager is built for high-severity, time-sensitive incidents requiring coordinated team response.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Incident Manager = **full incident lifecycle** (detection → response → post-mortem)
- CloudWatch Alarm action can directly target a Response Plan ARN
- Response Plans are **templates** referenced by multiple triggers
- SSM Automation runbooks can run automatically when incidents are created
- Post-incident analysis creates structured COE documents with action items
- Contacts can be engaged via: email, SMS, voice call
- ChatOps integration via AWS Chatbot (Slack/Chime)

### Incident Response Chain

```
CloudWatch Alarm ALARM state
    ↓
Incident Manager Response Plan
    ├── Create incident record
    ├── Engage escalation contacts (SMS/email)
    ├── Execute SSM Automation runbook
    └── Post to Slack/Chime channel
         ↓
Team responds → resolves issue
         ↓
Incident closed → Post-incident analysis
         ↓
Action items → prevent recurrence
```
