# 43 - Runbooks and Automation Documents

## 1. Overview

SSM Automation documents (runbooks) are the backbone of operational automation in AWS. For DOP-C02, you must understand how to write, chain, and execute automation documents for common operational tasks: patching, AMI creation, instance remediation, and incident response.

**SSM document types:**
- **Command documents** — Run commands on managed instances (Run Command)
- **Automation documents** — Orchestrate multi-step workflows across AWS services
- **Session documents** — Configure Session Manager sessions
- **Policy documents** — Control Session Manager access

---

## 2. Deep Dive

### Automation Document Schema

```yaml
schemaVersion: '0.3'
description: |
  Automation runbook description
  Explains what this document does and when to use it
parameters:
  InstanceId:
    type: String
    description: Target EC2 instance ID
  Environment:
    type: String
    default: production
    allowedValues:
      - production
      - staging
      - development
mainSteps:
  - name: StepName
    action: aws:ACTION_TYPE
    inputs:
      # action-specific parameters
    outputs:
      - Name: OutputName
        Selector: $.OutputPath
        Type: String
    nextStep: NextStepName     # explicit flow control
    isEnd: false               # isEnd: true = stop here
    onFailure: Abort           # Abort | Continue | step:StepName
```

### SSM Automation Actions

```
aws:executeAwsApi         — Call any AWS API
aws:executeScript         — Run Python/PowerShell/JavaScript
aws:runCommand            — Execute SSM Run Command document
aws:waitForAwsResourceProperty — Poll until condition is met
aws:changeInstanceState   — Start/stop/terminate instances
aws:createImage           — Create AMI from instance
aws:createSnapshot        — Create EBS snapshot
aws:createTags            — Add tags to resources
aws:invokeLambdaFunction  — Invoke Lambda function
aws:executeStateMachine   — Start Step Functions execution
aws:approvalsRequired     — Pause for human approval
aws:sleep                 — Wait for duration
aws:branch                — Conditional branching
aws:assertAwsResourceProperty — Assert resource property value
```

### Branching and Error Handling

```yaml
mainSteps:
  - name: CheckEnvironment
    action: aws:branch
    inputs:
      Choices:
        - NextStep: ProductionApproval
          Variable: '{{ Environment }}'
          StringEquals: production
        - NextStep: AutoApprove
          Variable: '{{ Environment }}'
          StringEquals: staging
      Default: AutoApprove

  - name: ProductionApproval
    action: aws:approvalsRequired
    inputs:
      NotificationArn: !Sub 'arn:aws:sns:${AWS::Region}:${AWS::AccountId}:change-approvals'
      Message: 'Approve production change for instance {{ InstanceId }}'
      RequiredApprovals: 2
      Approvers:
        - arn:aws:iam::123456789012:user/alice
        - arn:aws:iam::123456789012:user/bob
    nextStep: ExecuteChange

  - name: AutoApprove
    action: aws:executeScript
    inputs:
      Runtime: python3.8
      Handler: auto_approve
      Script: |
        def auto_approve(events, context):
            return {'message': 'Auto-approved for non-production'}
    nextStep: ExecuteChange

  - name: ExecuteChange
    action: aws:executeAwsApi
    inputs:
      Service: ec2
      Api: StopInstances
      InstanceIds:
        - '{{ InstanceId }}'
    isEnd: true
```

---

## 3. Configuration & Code Examples

### AMI Creation Runbook

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CreateGoldenAMIDocument:
    Type: AWS::SSM::Document
    Properties:
      DocumentType: Automation
      Name: CreateGoldenAMI
      Content:
        schemaVersion: '0.3'
        description: Create a patched golden AMI from a running instance
        parameters:
          SourceInstanceId:
            type: String
            description: Instance ID to create AMI from
          AMIName:
            type: String
            description: Name for the new AMI
            default: 'golden-ami-{{global:DATE}}'
          AutomationAssumeRole:
            type: String
        assumeRole: '{{ AutomationAssumeRole }}'
        mainSteps:
          - name: ApplyPatches
            action: aws:runCommand
            inputs:
              DocumentName: AWS-RunPatchBaseline
              InstanceIds:
                - '{{ SourceInstanceId }}'
              Parameters:
                Operation: Install
                RebootOption: NoReboot
            outputs:
              - Name: PatchCommandId
                Selector: $.CommandId
                Type: String

          - name: WaitForPatching
            action: aws:waitForAwsResourceProperty
            inputs:
              Service: ssm
              Api: GetCommandInvocation
              CommandId: '{{ ApplyPatches.PatchCommandId }}'
              InstanceId: '{{ SourceInstanceId }}'
              PropertySelector: $.Status
              DesiredValues:
                - Success

          - name: StopInstance
            action: aws:changeInstanceState
            inputs:
              InstanceIds:
                - '{{ SourceInstanceId }}'
              DesiredState: stopped

          - name: CreateAMI
            action: aws:createImage
            inputs:
              InstanceId: '{{ SourceInstanceId }}'
              ImageName: '{{ AMIName }}'
              NoReboot: true
            outputs:
              - Name: NewAMIId
                Selector: $.ImageId
                Type: String

          - name: TagAMI
            action: aws:createTags
            inputs:
              ResourceType: EC2
              ResourceIds:
                - '{{ CreateAMI.NewAMIId }}'
              Tags:
                - Key: PatchedOn
                  Value: '{{global:DATE}}'
                - Key: SourceInstance
                  Value: '{{ SourceInstanceId }}'
                - Key: GoldenAMI
                  Value: 'true'

          - name: RestartInstance
            action: aws:changeInstanceState
            inputs:
              InstanceIds:
                - '{{ SourceInstanceId }}'
              DesiredState: running
            isEnd: true
```

### Incident Response Runbook: Isolate Compromised Instance

```yaml
IsolateInstanceDocument:
  Type: AWS::SSM::Document
  Properties:
    DocumentType: Automation
    Name: IsolateCompromisedInstance
    Content:
      schemaVersion: '0.3'
      description: Isolate a potentially compromised EC2 instance for forensic analysis
      parameters:
        InstanceId:
          type: String
        IncidentId:
          type: String
          default: 'UNKNOWN'
      mainSteps:
        - name: TagAsCompromised
          action: aws:createTags
          inputs:
            ResourceType: EC2
            ResourceIds:
              - '{{ InstanceId }}'
            Tags:
              - Key: Quarantined
                Value: 'true'
              - Key: IncidentId
                Value: '{{ IncidentId }}'
              - Key: QuarantineTime
                Value: '{{global:DATE_TIME}}'

        - name: SnapshotVolumes
          action: aws:executeScript
          inputs:
            Runtime: python3.8
            Handler: snapshot_volumes
            InputPayload:
              instanceId: '{{ InstanceId }}'
              incidentId: '{{ IncidentId }}'
            Script: |
              import boto3
              def snapshot_volumes(events, context):
                  ec2 = boto3.client('ec2')
                  instance_id = events['instanceId']
                  incident_id = events['incidentId']
                  
                  instance = ec2.describe_instances(InstanceIds=[instance_id])
                  devices = instance['Reservations'][0]['Instances'][0]['BlockDeviceMappings']
                  
                  snapshot_ids = []
                  for device in devices:
                      vol_id = device['Ebs']['VolumeId']
                      snapshot = ec2.create_snapshot(
                          VolumeId=vol_id,
                          Description=f'Forensic snapshot for incident {incident_id}',
                          TagSpecifications=[{
                              'ResourceType': 'snapshot',
                              'Tags': [
                                  {'Key': 'ForensicCapture', 'Value': 'true'},
                                  {'Key': 'IncidentId', 'Value': incident_id}
                              ]
                          }]
                      )
                      snapshot_ids.append(snapshot['SnapshotId'])
                  
                  return {'SnapshotIds': snapshot_ids}
          outputs:
            - Name: ForensicSnapshotIds
              Selector: $.Payload.SnapshotIds
              Type: StringList

        - name: RemoveFromASG
          action: aws:executeAwsApi
          inputs:
            Service: autoscaling
            Api: DetachInstances
            InstanceIds:
              - '{{ InstanceId }}'
            ShouldDecrementDesiredCapacity: false
          onFailure: Continue    # Instance may not be in ASG

        - name: ApplyQuarantineSG
          action: aws:executeAwsApi
          inputs:
            Service: ec2
            Api: ModifyInstanceAttribute
            InstanceId: '{{ InstanceId }}'
            Groups:
              - sg-quarantine000000   # Pre-created quarantine SG
          isEnd: true
```

### Maintenance Runbook with Change Manager

```yaml
PatchMaintenanceDocument:
  Type: AWS::SSM::Document
  Properties:
    DocumentType: Automation
    Name: PatchProductionInstances
    Content:
      schemaVersion: '0.3'
      description: Patch production instances with change approval
      parameters:
        PatchGroup:
          type: String
          default: production
      mainSteps:
        - name: RequestApproval
          action: aws:approvalsRequired
          inputs:
            NotificationArn: 'arn:aws:sns:us-east-1:123456789012:change-approvals'
            Message: 'Approve production patching for group: {{ PatchGroup }}'
            RequiredApprovals: 1
            Approvers:
              - arn:aws:iam::123456789012:user/change-manager

        - name: RunPatching
          action: aws:executeAwsApi
          inputs:
            Service: ssm
            Api: StartAssociationsOnce
            AssociationIds:
              - !Ref PatchAssociation
          isEnd: true
```

---

## 4. DevOps Use Cases

### Use Case 1: Automated Golden AMI Pipeline

```
EventBridge Scheduler: every Sunday 1 AM UTC
  ↓
Invoke SSM Automation: CreateGoldenAMI
  1. Apply patches to base instance
  2. Stop instance
  3. Create AMI with date stamp
  4. Tag AMI as golden
  5. Restart instance
  ↓
EventBridge: AMI created event
  ↓
Lambda: update Launch Template to use new AMI
  ↓
All new ASG instances use patched golden AMI
```

### Use Case 2: Self-Healing Operations

```
CloudWatch Alarm: Application health check failing
  ↓
Alarm action → SSM Automation: DiagnoseAndRepair
  1. Check: ECS service running tasks
  2. Check: RDS connectivity from ECS
  3. Check: recent deployments (CodeDeploy)
  4. Branch: 
     - No running tasks → restart ECS service
     - DB unreachable → check RDS status, alert DBA
     - Bad deployment → trigger rollback
  5. Post result to SNS
  ↓
90% of incidents auto-resolved without human involvement
```

---

## 5. Integration Points

| Service | Runbook Integration |
|---------|-------------------|
| **EventBridge** | Triggers automation on events |
| **CloudWatch Alarms** | Alarm actions invoke automation |
| **Incident Manager** | Runbooks execute automatically during incidents |
| **Change Manager** | Approval gates in change-controlled runbooks |
| **Lambda** | `aws:invokeLambdaFunction` for custom logic |
| **Step Functions** | `aws:executeStateMachine` for complex workflows |
| **Config** | Auto-remediation uses SSM Automation |

---

## 6. Exam Traps & Tips

### Trap 1: assumeRole in Automation
- Automation runs as the IAM principal that starts it unless `assumeRole` is specified
- For EventBridge-triggered automation: must specify `assumeRole` with appropriate permissions
- Role must trust `ssm.amazonaws.com`

### Trap 2: aws:branch vs. aws:executeScript for Logic
- Simple condition → `aws:branch` (no code needed)
- Complex logic → `aws:executeScript` (Python/PowerShell)
- `aws:branch` evaluates parameter values; `aws:executeScript` can call APIs

### Trap 3: Parallel Execution
- Automation documents execute steps sequentially by default
- For parallel: use `aws:executeScript` to parallelize within a step
- Or chain multiple automations that start simultaneously

### Trap 4: Output Selector Format
- `Selector: $.ImageId` — dot-notation JSON path on the API response
- `Selector: $.Payload.key` — for `aws:executeScript` output
- Must match actual API response structure

---

## 7. Practice Questions

**Q1.** A team wants their SSM Automation runbook to wait for a CloudFormation stack to finish deploying before proceeding to the next step. Which action achieves this?

A) `aws:sleep` with a fixed duration  
B) `aws:waitForAwsResourceProperty` with `Service: cloudformation`, `Api: DescribeStacks`, `PropertySelector: $.Stacks[0].StackStatus`, `DesiredValues: CREATE_COMPLETE, UPDATE_COMPLETE`  
C) `aws:executeScript` with a polling loop  
D) `aws:assertAwsResourceProperty` to check the stack status

**Answer: B**  
*Explanation:* `aws:waitForAwsResourceProperty` polls the specified AWS API until the property matches one of the desired values. It's specifically designed for this polling-until-condition pattern. `aws:assertAwsResourceProperty` checks once and fails if not matched (no polling). `aws:sleep` doesn't actually check the condition.

---

**Q2.** An Automation document needs to take different actions based on whether a parameter value is "production" or "staging". Which SSM Automation action enables this branching logic?

A) `aws:executeScript` with an if/else statement  
B) `aws:branch` with Choices array  
C) `aws:runCommand` with conditional script  
D) `aws:invokeLambdaFunction` to determine the branch

**Answer: B**  
*Explanation:* `aws:branch` is specifically designed for conditional flow control in SSM Automation documents. It evaluates Choices (conditions on parameter values) and routes to the appropriate next step. This is the correct, native way to implement branching without requiring Lambda or custom scripting.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Automation documents use `aws:` action prefix
- `aws:executeAwsApi` = call any AWS service API
- `aws:waitForAwsResourceProperty` = poll until condition met (use for waits)
- `aws:branch` = conditional routing based on parameter values
- `aws:approvalsRequired` = human-in-the-loop approval gate
- `assumeRole` required for EventBridge-triggered automations
- `onFailure: Continue` = non-critical steps that may fail (e.g., DetachInstances if not in ASG)

### Common Step Action Reference

| Need | Action |
|------|--------|
| Call any AWS API | `aws:executeAwsApi` |
| Wait for resource | `aws:waitForAwsResourceProperty` |
| Run code | `aws:executeScript` |
| Conditional logic | `aws:branch` |
| Human approval | `aws:approvalsRequired` |
| Create AMI | `aws:createImage` |
| Stop/start instance | `aws:changeInstanceState` |
| Run commands on instances | `aws:runCommand` |
