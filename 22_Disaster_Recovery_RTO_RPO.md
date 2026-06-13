# 22 - Disaster Recovery: RTO and RPO

## 1. Overview

**Disaster Recovery (DR)** is the process of preparing for and recovering from a disaster — whether natural (region failure), technical (data corruption), or human error (accidental deletion). For DOP-C02, you need to understand DR strategies, their trade-offs, and how to automate DR workflows.

**Key Metrics:**
- **RTO (Recovery Time Objective)** — Maximum acceptable time to restore service after a disaster
- **RPO (Recovery Point Objective)** — Maximum acceptable data loss (how old can recovery data be?)

```
Timeline:
───────────────────────────────────►
    │                        │
 Disaster              Recovery Complete
    │                        │
    └────────── RTO ──────────┘

    │         │
  Last       Disaster
 Backup      Occurs
    │         │
    └── RPO ──┘
```

---

## 2. Deep Dive

### Four DR Strategies

#### Strategy 1: Backup and Restore

```
RPO: Hours    RTO: Hours

Production (us-east-1)
  ├── Automated backups → S3 cross-region replication
  ├── RDS automated backups → automated cross-region snapshots
  └── AMI snapshots → copied to DR region

Disaster:
  1. Restore from S3 backup
  2. Restore RDS from snapshot
  3. Launch EC2 from AMI
  4. Update DNS
  Recovery time: 1-8 hours
```

**Cost:** Lowest — only storage costs during normal operation

**Implementation:**
```bash
# Cross-region RDS snapshot copy (automated via Lambda)
aws rds copy-db-snapshot \
  --source-db-snapshot-identifier arn:aws:rds:us-east-1:123456789012:snapshot:prod-snapshot \
  --target-db-snapshot-identifier prod-snapshot-copy \
  --region us-west-2

# AMI cross-region copy
aws ec2 copy-image \
  --source-image-id ami-12345678 \
  --source-region us-east-1 \
  --region us-west-2 \
  --name "DR-AMI-copy"
```

#### Strategy 2: Pilot Light

```
RPO: Minutes    RTO: Hours (manual) / 10-30 min (automated)

Primary (us-east-1): Full production stack
  ├── ALB → EC2 ASG (running)
  └── RDS Primary

DR Region (us-west-2): Core data only
  ├── RDS Read Replica (synced in near real-time)
  └── EC2 AMI available (but no instances running)
  
Disaster:
  1. Promote RDS read replica → primary (5-30 min)
  2. Launch EC2 instances from AMI
  3. Configure load balancer
  4. Update Route53 DNS
  Recovery time: 10 minutes to 1 hour
```

**Cost:** Low — only data tier runs in DR region

#### Strategy 3: Warm Standby

```
RPO: Seconds    RTO: Minutes

Primary (us-east-1): Full production stack at full scale
DR Region (us-west-2): Scaled-down (minimum) production stack
  ├── ALB → EC2 ASG (Min=1, Max=10, but running at Min=1)
  └── RDS Multi-AZ (or read replica)

Disaster:
  1. Route53 failover → DR region
  2. Auto Scaling scales out DR region to full capacity
  3. RDS promoted (if replica) or already primary (if Multi-AZ replica)
  Recovery time: 2-10 minutes
```

**Cost:** Medium — small production-like stack running 24/7 in DR region

#### Strategy 4: Multi-Site Active-Active

```
RPO: Near-zero    RTO: Near-zero

Primary (us-east-1): Serving 50% traffic
Secondary (us-west-2): Serving 50% traffic
  ├── Route53 Weighted/Latency routing
  ├── DynamoDB Global Tables (bidirectional sync)
  └── Aurora Global Database (1 primary + 1 secondary)

Disaster:
  1. Route53 health check detects failure
  2. Traffic automatically shifts to healthy region
  Recovery time: < 1 minute (DNS propagation)
  Data loss: near-zero (DynamoDB Global Tables sub-second sync)
```

**Cost:** Highest — full production stack in multiple regions

### DR Strategy Comparison

| Strategy | RTO | RPO | Cost | Complexity |
|----------|-----|-----|------|-----------|
| Backup & Restore | Hours | Hours | Lowest ($) | Low |
| Pilot Light | 1 hr | Minutes | Low ($$) | Medium |
| Warm Standby | Minutes | Seconds | Medium ($$$) | Medium |
| Multi-Site Active-Active | Seconds | ~0 | Highest ($$$$) | High |

---

### Automating DR with AWS Services

#### Route53 Health Checks and Failover

```yaml
# Automated DNS failover
PrimaryHealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: HTTPS
      FullyQualifiedDomainName: !Sub '${AWS::StackName}-alb.us-east-1.elb.amazonaws.com'
      Port: 443
      ResourcePath: /health
      RequestInterval: 10    # Every 10 seconds
      FailureThreshold: 3    # 3 failures = unhealthy

PrimaryDNS:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    Failover: PRIMARY
    HealthCheckId: !Ref PrimaryHealthCheck
    AliasTarget:
      DNSName: !GetAtt PrimaryALB.DNSName
      HostedZoneId: !GetAtt PrimaryALB.CanonicalHostedZoneID
    TTL: 60

SecondaryDNS:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    Failover: SECONDARY
    AliasTarget:
      DNSName: !GetAtt SecondaryALB.DNSName
      HostedZoneId: !GetAtt SecondaryALB.CanonicalHostedZoneID
    TTL: 60
```

#### RDS Automated Cross-Region Backups

```yaml
# Lambda: Nightly cross-region RDS snapshot copy
def handler(event, context):
    rds = boto3.client('rds', region_name='us-east-1')
    rds_dr = boto3.client('rds', region_name='us-west-2')
    
    # Get latest automated snapshot
    snapshots = rds.describe_db_snapshots(
        DBInstanceIdentifier='prod-database',
        SnapshotType='automated'
    )['DBSnapshots']
    latest = sorted(snapshots, key=lambda x: x['SnapshotCreateTime'], reverse=True)[0]
    
    # Copy to DR region
    rds_dr.copy_db_snapshot(
        SourceDBSnapshotIdentifier=latest['DBSnapshotArn'],
        TargetDBSnapshotIdentifier=f"dr-copy-{datetime.now().strftime('%Y%m%d')}",
        CopyTags=True,
        KmsKeyId='arn:aws:kms:us-west-2:123456789012:key/dr-key'
    )
```

#### Automated Failover Lambda (Pilot Light)

```python
import boto3
import json

def failover_handler(event, context):
    """
    Triggered by Route53 health check failure via SNS/EventBridge
    """
    rds_dr = boto3.client('rds', region_name='us-west-2')
    asg_dr = boto3.client('autoscaling', region_name='us-west-2')
    route53 = boto3.client('route53')
    
    # Step 1: Promote RDS read replica
    rds_dr.promote_read_replica(
        DBInstanceIdentifier='dr-replica',
        BackupRetentionPeriod=7
    )
    
    # Wait for promotion (poll or use EventBridge)
    waiter = rds_dr.get_waiter('db_instance_available')
    waiter.wait(DBInstanceIdentifier='dr-replica')
    
    # Step 2: Scale up DR ASG
    asg_dr.update_auto_scaling_group(
        AutoScalingGroupName='dr-web-asg',
        MinSize=2,
        MaxSize=10,
        DesiredCapacity=4
    )
    
    # Step 3: Route53 is already handled by health check failover
    # But we can also manually update if needed:
    # route53.change_resource_record_sets(...)
    
    # Step 4: Notify team
    sns = boto3.client('sns')
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:dr-alerts',
        Subject='DR FAILOVER INITIATED',
        Message=f'Failed over to us-west-2 at {datetime.now()}'
    )
```

### Aurora Global Database Failover

```bash
# Promote Aurora Global Database secondary (< 1 minute RTO)
aws rds promote-read-replica-db-cluster \
  --db-cluster-identifier dr-secondary-cluster \
  --region us-west-2
```

**Aurora Global Database managed failover:**
```bash
# New managed planned failover (no data loss)
aws rds failover-global-cluster \
  --global-cluster-identifier my-global-cluster \
  --target-db-cluster-identifier secondary-cluster-arn
```

### DR Testing Approaches

**GameDay (scheduled DR test):**
1. Announce test date to team
2. Simulate failure (block Route53, stop primary ASG)
3. Measure actual RTO (time to recovery)
4. Compare vs. RTO target
5. Document gaps, remediate

**Chaos Engineering (automated failure injection):**
```python
# AWS FIS (Fault Injection Service) experiment
experiment_template = {
    "description": "Terminate primary region ASG instances",
    "targets": {
        "primaryInstances": {
            "resourceType": "aws:ec2:instance",
            "resourceTags": {"Region": "primary"},
            "selectionMode": "COUNT(2)"
        }
    },
    "actions": {
        "terminateInstances": {
            "actionId": "aws:ec2:terminate-instances",
            "targets": {"Instances": "primaryInstances"}
        }
    },
    "stopConditions": [
        {
            "source": "aws:cloudwatch:alarm",
            "value": "arn:aws:cloudwatch:us-east-1:...:alarm:DRThreshold"
        }
    ],
    "roleArn": "arn:aws:iam::123456789012:role/FISRole"
}
```

### Backup Strategies

**AWS Backup:** Centralized backup service

```yaml
BackupPlan:
  Type: AWS::Backup::BackupPlan
  Properties:
    BackupPlan:
      BackupPlanName: ProductionBackupPlan
      BackupPlanRule:
        - RuleName: DailyBackup
          TargetBackupVault: !Ref BackupVault
          ScheduleExpression: cron(0 2 * * ? *)  # 2 AM daily
          StartWindowMinutes: 60
          CompletionWindowMinutes: 120
          Lifecycle:
            DeleteAfterDays: 35  # Keep 35 days
          CopyActions:
            - Lifecycle:
                DeleteAfterDays: 90
              DestinationBackupVaultArn: !Sub 'arn:aws:backup:us-west-2:${AWS::AccountId}:backup-vault:DR-Vault'
        - RuleName: WeeklyBackup
          TargetBackupVault: !Ref BackupVault
          ScheduleExpression: cron(0 3 ? * SUN *)  # Sundays 3 AM
          Lifecycle:
            DeleteAfterDays: 365

BackupSelection:
  Type: AWS::Backup::BackupSelection
  Properties:
    BackupPlanId: !Ref BackupPlan
    BackupSelection:
      SelectionName: AllProductionResources
      IamRoleArn: !GetAtt BackupRole.Arn
      ListOfTags:
        - ConditionType: STRINGEQUALS
          ConditionKey: Environment
          ConditionValue: production
```

---

## 3. Configuration & Code Examples

### DR Readiness Check with Route53 Application Recovery Controller

```bash
# Check DR readiness
aws route53-recovery-readiness get-readiness-check-status \
  --readiness-check-name production-readiness-check

# Result:
{
  "Messages": [],
  "Readiness": "READY",  # or "NOT_READY"
  "Resources": [
    {
      "ComponentId": "component-id",
      "LastCheckedTimestamp": "2024-01-15T10:00:00Z",
      "Readiness": "READY",
      "ResourceArn": "arn:aws:rds:us-east-1:..."
    }
  ]
}
```

**Route53 Application Recovery Controller:**
- Readiness checks: Continuously monitors if DR environment can handle production traffic
- Recovery clusters: Manage traffic routing via routing controls
- Routing controls: "Switches" to control traffic flow during failover

---

## 4. DevOps Use Cases

### Use Case 1: Financial Services (RTO=15min, RPO=0)
```
Strategy: Multi-Site Active-Active

Infrastructure:
  - DynamoDB Global Tables (sub-second replication)
  - Aurora Global Database (primary us-east-1, secondary us-west-2)
  - ECS in both regions
  - Route53 latency routing (50/50 split)
  
Failover: Automatic via Route53 health check (<1 min)
Data Loss: Near-zero (DynamoDB sub-second, Aurora <1 second)
Cost: ~2x infrastructure
```

### Use Case 2: SaaS Application (RTO=1hr, RPO=15min)
```
Strategy: Warm Standby

Infrastructure:
  - Primary: Full scale production
  - DR: Minimal (1 instance, running)
  - RDS: Read replica in DR region (15 min lag)
  - Daily Lambda: Copy RDS snapshots to DR region
  
Failover process:
  1. Route53 health check fails → DNS switches to DR region (2 min)
  2. Auto Scaling scales DR to production capacity (10 min)
  3. Promote RDS read replica (15-30 min)
  Total: ~45 minutes (within 1 hour RTO)
```

---

## 5. Integration Points

| Service | DR Integration |
|---------|---------------|
| **Route53** | Failover routing, health checks, ARC routing controls |
| **CloudWatch** | Health check monitoring, alarm-triggered failover |
| **AWS Backup** | Centralized cross-region backups |
| **RDS** | Automated backups, cross-region snapshots, read replicas |
| **Aurora** | Global Database, managed failover |
| **DynamoDB** | Global Tables |
| **S3** | Cross-region replication, versioning |
| **Lambda** | Automated failover orchestration |
| **Step Functions** | Complex failover orchestration |
| **EventBridge** | Trigger failover automation on health events |
| **SNS** | DR alert notifications |

---

## 6. Exam Traps & Tips

### Trap 1: RTO vs. RPO Confusion
- **RTO** = downtime tolerance (how long can service be down?)
- **RPO** = data loss tolerance (how old can recovery data be?)
- Low RTO + Low RPO = Multi-Site Active-Active (most expensive)

### Trap 2: RDS Read Replica Promotion
- RDS read replica promotion: manual, takes 5-30 minutes
- NOT automatic — must be triggered (Lambda, manual)
- Aurora Global Database managed failover: ~1 minute, can be managed failover (no data loss)

### Trap 3: Route53 Health Check = Required for Failover
- Route53 failover routing ONLY routes to SECONDARY if PRIMARY health check is unhealthy
- If no health check → no automatic failover
- Health check endpoint must return HTTP 2xx within timeout

### Trap 4: Backup and Restore RPO
- RPO = time since last backup
- If nightly backups: RPO = up to 24 hours
- For lower RPO: use continuous backup (RDS PITR, DynamoDB PITR)

### Trap 5: Pilot Light Data Tier
- Pilot light: ONLY core data tier runs in DR region
- Application tier (EC2, containers) is stopped/minimal
- The "light" = the data tier is the pilot light keeping things warm

---

## 7. Practice Questions

**Q1.** A company has an RTO of 4 hours and an RPO of 1 hour for their database. Which DR strategy is MOST cost-effective while meeting these requirements?

A) Multi-Site Active-Active with DynamoDB Global Tables  
B) Backup and Restore with hourly RDS automated backups + cross-region snapshot copy  
C) Warm Standby with a continuously running RDS instance in the DR region  
D) Pilot Light with an RDS read replica and nightly backups

**Answer: B**  
*Explanation:* Backup and Restore with hourly automated backups meets RPO=1 hour (last backup is at most 1 hour old). RDS restore takes typically 1-4 hours, meeting RTO=4 hours. This is the most cost-effective strategy (only storage cost). Warm Standby (C) would have lower RTO but is more expensive. Active-Active (A) vastly over-engineers the requirement.

---

**Q2.** A disaster strikes the primary AWS region. The company has set up Route53 failover but the traffic doesn't switch to the secondary region. Which is the MOST likely cause?

A) Route53 failover doesn't support ALB endpoints  
B) No Route53 health check is configured on the PRIMARY record  
C) The secondary region's instances aren't running  
D) The TTL on the DNS record is too high

**Answer: B**  
*Explanation:* Route53 failover routing only switches to the SECONDARY record if the health check associated with the PRIMARY record reports unhealthy. Without a health check, Route53 continues routing to PRIMARY regardless of its actual health. A health check MUST be attached to the PRIMARY record for automatic failover to work.

---

**Q3.** A company needs RPO of 1 second and RTO of 1 minute for their database. Their traffic comes from North America and Europe. Which database solution meets these requirements?

A) RDS Multi-AZ (same region)  
B) RDS cross-region read replica with manual promotion  
C) Aurora Global Database with managed planned failover  
D) DynamoDB Global Tables

**Answer: D (or C)**  
*Explanation:* DynamoDB Global Tables provides sub-second replication between regions (RPO ~1 second) and is already active-active (RTO ~0 for reads, near-instant for writes). Aurora Global Database (C) also meets these requirements: RPO <1 second, RTO ~1 minute with managed failover. For active-active (writes in both regions), DynamoDB is the only option. For a traditional database, Aurora Global with managed failover satisfies both requirements.

---

**Q4.** A company uses AWS Backup to back up RDS instances daily in us-east-1. They want the backups to also be available in us-west-2 for DR. What is the most efficient configuration?

A) Set up a Lambda function to copy backups to us-west-2 nightly  
B) Configure backup plan copy actions in AWS Backup to automatically copy to a vault in us-west-2  
C) Enable RDS automated backups with a cross-region destination  
D) Use S3 CRR to replicate the backup files

**Answer: B**  
*Explanation:* AWS Backup plans support copy actions that automatically copy backups to another region's vault as part of the same backup plan. This is the native, managed solution that requires no Lambda maintenance. Configure `CopyActions` in the backup rule pointing to a backup vault in us-west-2.

---

## 8. Summary / Key Operational Rules

### DR Strategy Quick Selection

| RTO | RPO | Strategy |
|-----|-----|---------|
| Hours | Hours | Backup & Restore |
| 1 hour | Minutes | Pilot Light |
| Minutes | Seconds | Warm Standby |
| Seconds | ~0 | Multi-Site Active-Active |

### Must-Remember Facts
- **RPO** = data loss tolerance (backup frequency determines RPO)
- **RTO** = downtime tolerance (strategy complexity determines RTO)
- Route53 failover = MUST have health check on PRIMARY record
- RDS read replica promotion: 5-30 minutes (manual)
- Aurora Global failover: ~1 minute (managed)
- DynamoDB Global Tables: active-active, sub-second sync
- S3 CRR: existing objects NOT replicated automatically
- AWS Backup: supports cross-region copy via copy actions

### Data Replication Technologies

| Service | Replication Type | RPO |
|---------|----------------|-----|
| RDS Automated Backups | Periodic | Hours |
| RDS Read Replica | Near real-time | Seconds-Minutes |
| Aurora Global Database | Storage-level | <1 second |
| DynamoDB Global Tables | Active-active | <1 second |
| S3 CRR | Asynchronous | Minutes |
| EFS Replication | Near real-time | Minutes |
