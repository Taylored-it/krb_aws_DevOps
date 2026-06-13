# 21 - Multi-Region Architecture

## 1. Overview

Multi-region architecture distributes application components across multiple AWS regions for high availability, disaster recovery, latency optimization, and compliance with data residency requirements. For DOP-C02, focus on how to design, deploy, and operate multi-region systems in a DevOps context.

**Why multi-region?**
- **High availability** — Continue operating if a region goes down
- **Disaster recovery** — Meet RTO/RPO requirements
- **Latency** — Serve users from the nearest region
- **Compliance** — Data residency regulations
- **Gradual rollout** — Deploy to one region first, then expand

---

## 2. Deep Dive

### Multi-Region Deployment Patterns

#### Pattern 1: Active-Passive (Pilot Light)

```
Primary Region (Active):
  ALB → EC2 ASG → RDS Primary
        ↑
    Route53 (routing 100% traffic)

Secondary Region (Passive/Pilot Light):
  Minimal resources (EC2 stopped, RDS read replica)
  Route53 failover record (health-check based)

Failover:
  1. Primary region ALB health check fails
  2. Route53 routes to secondary
  3. Secondary scales up
  4. RDS replica promoted to primary
```

#### Pattern 2: Active-Active (Multi-Region)

```
Region A (us-east-1):
  ALB → ECS → DynamoDB Global Table (primary)
  ↑
Route53 Latency-Based Routing

Region B (eu-west-1):
  ALB → ECS → DynamoDB Global Table (replica)
  ↑
Route53 Latency-Based Routing

Users automatically routed to nearest region
Data replicated bidirectionally via DynamoDB Global Tables
```

#### Pattern 3: Read Regional, Write Global

```
Reads: Route to nearest region (DynamoDB Global Tables, Aurora Global Database)
Writes: Route to primary region (or any region for DynamoDB)

Route53:
  Reads (GET /products):  Latency-based → nearest region
  Writes (POST /orders):  Geolocation/weighted → primary region
```

### Multi-Region Services Reference

| Service | Multi-Region Feature |
|---------|---------------------|
| **DynamoDB** | Global Tables (active-active, multi-region) |
| **Aurora** | Aurora Global Database (1 primary, 5 secondaries) |
| **RDS** | Cross-region read replicas (not automatic promotion) |
| **S3** | Cross-Region Replication (CRR) |
| **Route53** | Latency, Geolocation, Failover, Weighted routing |
| **CloudFront** | CDN with 400+ edge locations globally |
| **Parameter Store** | Not global; must replicate manually |
| **Secrets Manager** | Cross-region replication |
| **CodePipeline** | Cross-region deploy actions + replication buckets |
| **ECR** | Cross-region replication |
| **ACM** | Certificates per region (must request in each region) |
| **KMS** | Multi-region keys (replicate key material) |

### Route 53 Routing Policies for Multi-Region

```yaml
# Latency-based routing
USEast1Record:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    SetIdentifier: us-east-1
    Region: us-east-1
    AliasTarget:
      DNSName: !GetAtt USEastALB.DNSName
      HostedZoneId: !GetAtt USEastALB.CanonicalHostedZoneID

EUWest1Record:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    SetIdentifier: eu-west-1
    Region: eu-west-1
    AliasTarget:
      DNSName: !GetAtt EUWestALB.DNSName
      HostedZoneId: !GetAtt EUWestALB.CanonicalHostedZoneID
```

```yaml
# Failover routing (active-passive)
PrimaryRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    SetIdentifier: primary
    Failover: PRIMARY
    HealthCheckId: !Ref PrimaryHealthCheck
    AliasTarget:
      DNSName: !GetAtt PrimaryALB.DNSName
      HostedZoneId: !GetAtt PrimaryALB.CanonicalHostedZoneID

SecondaryRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    Name: api.example.com
    Type: A
    SetIdentifier: secondary
    Failover: SECONDARY
    AliasTarget:
      DNSName: !GetAtt SecondaryALB.DNSName
      HostedZoneId: !GetAtt SecondaryALB.CanonicalHostedZoneID
```

### Multi-Region CI/CD Pipeline

```
Central Pipeline (Tooling Region: us-east-1)
  Source → Build → Test
       ↓
  Deploy us-east-1 (primary)
       ↓
  Integration tests pass
       ↓
  Deploy eu-west-1 (parallel with ap-southeast-1)  ← Cross-region actions
  Deploy ap-southeast-1                             ← Same RunOrder
```

```yaml
# Pipeline with cross-region deploy actions
- Name: ProductionDeploy
  Actions:
    - Name: DeployUSEast1
      ActionTypeId:
        Category: Deploy
        Provider: CloudFormation
        Version: '1'
      Region: us-east-1
      InputArtifacts:
        - Name: BuildOutput
      Configuration:
        StackName: MyApp-Production
        ActionMode: CREATE_UPDATE
      RunOrder: 1
    
    - Name: DeployEUWest1
      ActionTypeId:
        Category: Deploy
        Provider: CloudFormation
        Version: '1'
      Region: eu-west-1  # Different region
      InputArtifacts:
        - Name: BuildOutput
      Configuration:
        StackName: MyApp-Production
        ActionMode: CREATE_UPDATE
      RunOrder: 1  # Same RunOrder = parallel with US deploy
```

> **Requirement:** A replication S3 bucket must exist in each target region for cross-region CodePipeline actions.

### DynamoDB Global Tables

```yaml
# Global table with multiple replicas
MyGlobalTable:
  Type: AWS::DynamoDB::GlobalTable
  Properties:
    TableName: MyGlobalTable
    BillingMode: PAY_PER_REQUEST
    AttributeDefinitions:
      - AttributeName: pk
        AttributeType: S
    KeySchema:
      - AttributeName: pk
        KeyType: HASH
    Replicas:
      - Region: us-east-1
      - Region: eu-west-1
      - Region: ap-southeast-1
    StreamSpecification:
      StreamViewType: NEW_AND_OLD_IMAGES
    SSESpecification:
      SSEEnabled: true
```

**DynamoDB Global Tables key facts:**
- Active-active: reads and writes in ANY region
- Sub-second replication between regions
- Conflict resolution: last-writer-wins (based on timestamp)
- Requires DynamoDB Streams enabled

### Aurora Global Database

```yaml
AuroraGlobalDatabase:
  Type: AWS::RDS::GlobalCluster
  Properties:
    GlobalClusterIdentifier: my-global-db
    Engine: aurora-postgresql
    EngineVersion: '14.5'

PrimaryCluster:
  Type: AWS::RDS::DBCluster
  Properties:
    GlobalClusterIdentifier: !Ref AuroraGlobalDatabase
    Engine: aurora-postgresql
    DBClusterIdentifier: primary-cluster
    MasterUsername: admin
    MasterUserPassword: !Sub '{{resolve:secretsmanager:db-password}}'

# Secondary cluster in another region (created in that region's CFN stack)
SecondaryCluster:
  Type: AWS::RDS::DBCluster
  Properties:
    GlobalClusterIdentifier: my-global-db  # References global cluster
    Engine: aurora-postgresql
    DBClusterIdentifier: secondary-cluster
    # No master credentials (read replica of primary)
```

**Aurora Global Database facts:**
- 1 primary cluster (read/write), up to 5 secondary clusters (read-only)
- <1 second lag for secondary replicas
- Promoted secondary becomes new primary in ~1 minute (RPO: <1s, RTO: ~1 min)
- Data replicated at storage layer (not application layer)

### S3 Cross-Region Replication (CRR)

```yaml
SourceBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: source-bucket-us-east-1
    VersioningConfiguration:
      Status: Enabled  # Required for CRR
    ReplicationConfiguration:
      Role: !GetAtt S3ReplicationRole.Arn
      Rules:
        - Id: ReplicateAll
          Status: Enabled
          Destination:
            Bucket: arn:aws:s3:::destination-bucket-eu-west-1
            StorageClass: STANDARD_IA  # Can change storage class
            ReplicationTime:
              Status: Enabled
              Time:
                Minutes: 15  # Replication Time Control (99.99% within 15 min)
            Metrics:
              Status: Enabled
              EventThreshold:
                Minutes: 15
          DeleteMarkerReplication:
            Status: Enabled  # Replicate delete markers
```

**CRR requirements:**
- Versioning enabled on BOTH source and destination
- IAM role with `s3:ReplicateObject`, `s3:ReplicateTags`, `s3:ReplicateDelete`
- Replication is asynchronous (not instant)
- Existing objects are NOT replicated (only new objects after CRR is enabled)

> **Exam trap:** CRR only replicates NEW objects. Use S3 Batch Operations to replicate existing objects.

### KMS Multi-Region Keys

```yaml
# Primary KMS key
PrimaryKey:
  Type: AWS::KMS::Key
  Properties:
    MultiRegion: true  # Enable multi-region
    Description: "Multi-region key primary"
    KeyPolicy:
      Statement:
        - Effect: Allow
          Principal:
            AWS: !Sub 'arn:aws:iam::${AWS::AccountId}:root'
          Action: 'kms:*'
          Resource: '*'

# Replica in another region (deployed in that region's stack)
ReplicaKey:
  Type: AWS::KMS::ReplicaKey
  Properties:
    PrimaryKeyArn: !Sub 'arn:aws:kms:us-east-1:${AWS::AccountId}:key/primary-key-id'
    Description: "Multi-region key replica in EU"
```

**Multi-region KMS key facts:**
- Same key material in multiple regions (different ARNs)
- Can decrypt data encrypted with related key in another region
- Useful for cross-region SSE-KMS with S3 CRR
- NOT the same as a regular key copied to another region

---

## 3. Configuration & Code Examples

### Health Check for Route53 Failover

```yaml
PrimaryHealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: HTTPS
      FullyQualifiedDomainName: primary-alb.us-east-1.elb.amazonaws.com
      ResourcePath: /health
      Port: 443
      RequestInterval: 10   # Check every 10 seconds
      FailureThreshold: 3   # 3 consecutive failures = unhealthy
      EnableSNI: true
    HealthCheckTags:
      - Key: Name
        Value: PrimaryRegionHealthCheck
```

### Automated Multi-Region Deployment with CodePipeline

```yaml
MultiRegionPipeline:
  Type: AWS::CodePipeline::Pipeline
  Properties:
    Name: GlobalDeploymentPipeline
    ArtifactStores:
      - Region: us-east-1
        ArtifactStore:
          Type: S3
          Location: !Ref ArtifactBucketUSEast1
      - Region: eu-west-1          # Replication bucket
        ArtifactStore:
          Type: S3
          Location: !Ref ArtifactBucketEUWest1
      - Region: ap-southeast-1
        ArtifactStore:
          Type: S3
          Location: !Ref ArtifactBucketAPSE1
    Stages:
      # ... Source and Build stages
      - Name: Deploy-US-East-1
        Actions:
          - Name: DeployPrimary
            Region: us-east-1
            # ...
      - Name: Deploy-Global-Secondary
        Actions:
          - Name: DeployEU
            Region: eu-west-1
            RunOrder: 1
          - Name: DeployAP
            Region: ap-southeast-1
            RunOrder: 1  # Parallel
```

---

## 4. DevOps Use Cases

### Use Case 1: Global API with Latency Routing
```
Users in Asia → Route53 latency → ap-southeast-1 ECS cluster
Users in Europe → Route53 latency → eu-west-1 ECS cluster
Users in Americas → Route53 latency → us-east-1 ECS cluster

Each region:
  - ECS Fargate cluster
  - Aurora Global Database secondary (read)
  - Writes go to global primary (us-east-1) via API routing

Deployment:
  - CodePipeline deploys to us-east-1 first
  - Smoke tests pass → parallel deploy to eu-west-1 + ap-southeast-1
```

### Use Case 2: Active-Passive Disaster Recovery
```
Primary (us-east-1): Active, serving all traffic
Secondary (us-west-2): Minimal (Aurora read replica, ASG min=0)

Failure detection:
  - Route53 health check on primary ALB
  - If 3 consecutive failures → failover DNS change

Failover procedure (automated):
  1. Route53 switches to secondary
  2. Lambda triggered by Route53 health check failure:
     a. Promote Aurora read replica to primary
     b. Scale up ASG in us-west-2
     c. Update DNS records
     d. Notify ops team
```

---

## 5. Integration Points

| Service | Multi-Region Integration |
|---------|-------------------------|
| **Route53** | DNS routing (latency, failover, weighted, geo) |
| **CloudFront** | CDN front for regional backends |
| **DynamoDB Global Tables** | Active-active multi-region data |
| **Aurora Global Database** | Primary + secondary clusters |
| **S3 CRR** | Object replication across regions |
| **CodePipeline** | Cross-region deploy actions |
| **KMS Multi-Region** | Consistent encryption across regions |
| **Secrets Manager** | Cross-region secret replication |
| **EventBridge** | Cross-region event routing |

---

## 6. Exam Traps & Tips

### Trap 1: S3 CRR Existing Objects
- CRR only replicates objects created AFTER replication is configured
- Existing objects require S3 Batch Operations with `S3PutObjectCopy` operation
- This is a classic exam trap

### Trap 2: Aurora Global Failover Speed
- Promoting Aurora Global Database secondary: ~1 minute
- RDS cross-region read replica promotion: ~5-30 minutes (more manual)
- DynamoDB Global Tables: instant (already active-active)

### Trap 3: Route53 Health Checks and Failover
- Route53 health checks must be configured separately from the routing policy
- For ALB targets: use Route53 health checks on the ALB DNS endpoint
- Failover only happens if `PRIMARY` record fails its health check

### Trap 4: CodePipeline Cross-Region Requirements
- Each target region needs its own S3 artifact bucket
- The bucket names are configured in the `ArtifactStores` array in the pipeline
- Cross-region deploy actions require the target region to be bootstrapped (for CDK)

### Trap 5: DynamoDB Global Table Conflicts
- Last-writer-wins conflict resolution (based on item timestamp)
- If two regions write to the same item simultaneously, the most recent write wins
- Design applications to avoid concurrent writes to the same item across regions

---

## 7. Practice Questions

**Q1.** A company needs to deploy their application to us-east-1 and eu-west-1 simultaneously. They use CodePipeline in us-east-1. What is required for the cross-region eu-west-1 deployment?

A) A separate CodePipeline in eu-west-1 triggered by EventBridge  
B) Cross-region deploy actions in the us-east-1 pipeline with a replication S3 bucket in eu-west-1  
C) A Lambda function that copies the artifact to eu-west-1 and triggers CloudFormation  
D) CodePipeline supports multi-region automatically without additional configuration

**Answer: B**  
*Explanation:* CodePipeline supports cross-region deploy actions by specifying `Region: eu-west-1` in the action configuration. However, this requires an S3 artifact bucket in the target region (eu-west-1) listed in the pipeline's `ArtifactStores` array. CodePipeline automatically replicates necessary artifacts to the regional bucket.

---

**Q2.** An application uses S3 for document storage. Documents stored in us-east-1 need to be available in eu-west-1 for European users. After enabling Cross-Region Replication, the team notices documents uploaded before CRR was enabled are not replicated. What should they do?

A) Re-upload all documents — CRR will detect them as new  
B) Use S3 Batch Operations with a manifest of existing objects to copy them to the destination bucket  
C) Enable versioning — it will retroactively replicate all objects  
D) Wait 24 hours — CRR retroactively replicates existing objects with a delay

**Answer: B**  
*Explanation:* S3 CRR only replicates objects created AFTER CRR is enabled. Existing objects are NOT automatically replicated. The solution is S3 Batch Operations with the `S3PutObjectCopy` operation and a manifest file listing all existing objects. This triggers a batch copy operation to the destination bucket.

---

**Q3.** A global e-commerce application needs to provide both high availability and low latency for users in North America, Europe, and Asia. Data must be readable and writable from all regions. Which database solution is MOST appropriate?

A) RDS Multi-AZ with cross-region read replicas  
B) Aurora Global Database with promotion configured  
C) DynamoDB Global Tables  
D) ElastiCache with cross-region replication

**Answer: C**  
*Explanation:* DynamoDB Global Tables provides active-active multi-region deployment where reads AND writes can occur in any region. Aurora Global Database (B) has a primary (writes) + secondary (reads-only) model — writes must go to the primary region. For true active-active with writes in all regions, DynamoDB Global Tables is the answer.

---

**Q4.** A Route53 failover routing policy has a PRIMARY record in us-east-1 and a SECONDARY record in us-west-2. The us-east-1 ALB is experiencing issues and returning HTTP 503. Does Route53 automatically failover?

A) Yes, Route53 monitors the ALB and switches immediately  
B) Only if a Route53 health check is configured on the PRIMARY record and is reporting unhealthy  
C) Yes, Route53 uses global anycast to detect regional failures  
D) Route53 failover only works with IP addresses, not ALB endpoints

**Answer: B**  
*Explanation:* Route53 failover routing only switches to the SECONDARY record if the health check associated with the PRIMARY record is unhealthy. If no health check is configured on the PRIMARY record, Route53 will NOT failover regardless of what's happening with the underlying resource. The health check must be configured and attached to the PRIMARY record.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- S3 CRR: only new objects; existing = S3 Batch Operations
- DynamoDB Global Tables: active-active (read/write everywhere)
- Aurora Global Database: 1 primary + 5 secondaries (secondaries = read-only)
- Route53 failover: ONLY works with health checks on PRIMARY record
- CodePipeline cross-region: needs replication S3 bucket per target region
- KMS Multi-Region: same key material, different ARNs, can decrypt cross-region
- CRR requires versioning on BOTH source and destination buckets

### Multi-Region Strategy Selection

| RTO/RPO | Strategy |
|---------|---------|
| Hours/Hours | Backup & Restore |
| Hours/Minutes | Pilot Light |
| Minutes/Seconds | Warm Standby |
| <1min/<1sec | Multi-Site Active-Active |

### Service Multi-Region Support

| Service | Multi-Region Capability |
|---------|------------------------|
| DynamoDB | Global Tables (active-active) |
| Aurora | Global Database (primary + read replicas) |
| RDS | Manual cross-region read replicas |
| S3 | CRR (async replication) |
| ECS/Lambda | Deploy in each region separately |
| ACM | Request cert in each region |
| KMS | Multi-region keys |
| Secrets Manager | Cross-region replication |
