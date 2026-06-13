# 26 - Route 53 Failover and Health Checks

## 1. Overview

Route 53 is AWS's DNS service that provides highly available and scalable routing for traffic across regions, availability zones, and endpoints. For DOP-C02, focus on **health-check-driven failover**, routing policies for multi-region architectures, and integration with Application Recovery Controller for operational resilience.

**Core capabilities:**
- Multiple routing policies for traffic shaping
- Health checks that drive automatic failover
- Private hosted zones for VPC DNS
- DNSSEC for domain signing
- Application Recovery Controller (ARC) for coordinated failover

---

## 2. Deep Dive

### Routing Policies

| Policy | Use Case | Health Check Support |
|--------|----------|---------------------|
| **Simple** | Single resource, no failover | No |
| **Failover** | Active-passive DR | YES (required on PRIMARY) |
| **Weighted** | Canary releases, A/B testing | YES |
| **Latency** | Route to lowest-latency region | YES |
| **Geolocation** | Route by geographic origin | YES |
| **Geoproximity** | Route by proximity + bias | YES (Traffic Flow only) |
| **Multivalue Answer** | Simple load balance (not LB replacement) | YES (returns healthy records only) |
| **IP-based** | Route by CIDR block | Limited |

### Health Checks

**Three types of health checks:**

```
1. Endpoint Health Check
   - HTTP/HTTPS/TCP checks to endpoints
   - Checks every 10s (standard) or 30s (default)
   - Threshold: 3 consecutive failures = unhealthy
   - 15 global health checkers in different regions

2. Calculated Health Check
   - Combine multiple child health checks
   - AND/OR logic with threshold
   - Useful: "healthy if 3 of 5 endpoints are healthy"

3. CloudWatch Alarm Health Check
   - Monitors CW alarm state
   - Enables health checking of non-HTTP resources
   - Example: check DynamoDB replication lag
```

**Health check configuration:**
```
Fast: 10-second interval (higher cost)
Standard: 30-second interval
Threshold: 1-10 consecutive failures
Protocol: HTTP (port 80), HTTPS (port 443), TCP
String matching: Optional, checks response body (first 5120 bytes)
```

> **Exam trap:** For Failover routing, health check on PRIMARY record is REQUIRED. If PRIMARY has no health check and it fails, Route 53 won't failover automatically.

### Failover Routing Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                    Route 53 Hosted Zone                      │
│                                                              │
│  api.example.com (Failover - PRIMARY)                        │
│  ├── Target: ALB in us-east-1                               │
│  └── Health Check: HTTP /health (required!)                  │
│                                                              │
│  api.example.com (Failover - SECONDARY)                      │
│  ├── Target: ALB in eu-west-1                               │
│  └── Health Check: optional (always serves if primary down)  │
└─────────────────────────────────────────────────────────────┘

Flow:
1. Health check polls ALB in us-east-1 every 30s
2. If 3 consecutive failures → PRIMARY marked unhealthy
3. Route 53 returns SECONDARY record IP instead
4. Automatic recovery when primary becomes healthy again
```

### Weighted Routing for Canary Deployments

```
api.example.com
├── Record Set A: Weight 90 → old version ALB
└── Record Set B: Weight 10 → new version ALB

Formula: Traffic % = (record weight / sum of all weights) × 100
Weight 0 = no traffic routed to that record
Weight 0 on ALL records = equal distribution
```

### Latency-Based Routing

```
api.example.com
├── us-east-1: 20ms from New York users
├── eu-west-1: 18ms from London users  
└── ap-southeast-1: 15ms from Singapore users

Route 53 routes each user to the lowest-latency region
(based on AWS latency data, not real-time measurement)
```

### Geolocation Routing

```
api.example.com
├── Continent: Europe → EU servers (GDPR compliance)
├── Country: US → US servers
├── Country: CN → China-specific endpoint
└── Default → global fallback (MUST configure default)
```

> **Exam trap:** Geolocation routing MUST have a default record. If user's location doesn't match any rule and no default exists, Route 53 returns NXDOMAIN.

### Multivalue Answer Routing

```
api.example.com (Multivalue)
├── 10.0.1.5 → Health Check: HEALTHY
├── 10.0.2.5 → Health Check: HEALTHY
├── 10.0.3.5 → Health Check: UNHEALTHY (excluded)
└── 10.0.4.5 → Health Check: HEALTHY

Response: Returns up to 8 healthy records (randomly shuffled)
Client picks one and retries if it fails

NOT a replacement for ALB/NLB — no session affinity, no weighted distribution
```

### Private Hosted Zones

```yaml
# DNS resolution within VPC only
VPC Settings Required:
  - enableDnsSupport: true   (enabled by default)
  - enableDnsHostnames: true (must explicitly enable)

Use cases:
- Internal service discovery
- Override public DNS for internal endpoints
- Split-horizon DNS (same name, different IPs internally)
```

---

## 3. Configuration & Code Examples

### Route 53 Failover with Health Check

```yaml
# CloudFormation: Active-Passive Failover Setup
PrimaryHealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: HTTPS
      FullyQualifiedDomainName: !Sub 'primary-alb.${AWS::Region}.elb.amazonaws.com'
      Port: 443
      ResourcePath: /health
      RequestInterval: 30
      FailureThreshold: 3
      EnableSNI: true
    HealthCheckTags:
      - Key: Name
        Value: primary-endpoint-health

PrimaryRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: api.example.com
    Type: A
    Failover: PRIMARY
    SetIdentifier: primary-us-east-1
    HealthCheckId: !Ref PrimaryHealthCheck
    AliasTarget:
      DNSName: !GetAtt PrimaryALB.DNSName
      HostedZoneId: !GetAtt PrimaryALB.CanonicalHostedZoneID
      EvaluateTargetHealth: true

SecondaryRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: api.example.com
    Type: A
    Failover: SECONDARY
    SetIdentifier: secondary-eu-west-1
    AliasTarget:
      DNSName: !GetAtt SecondaryALB.DNSName
      HostedZoneId: !GetAtt SecondaryALB.CanonicalHostedZoneID
      EvaluateTargetHealth: true
```

### Calculated Health Check (AND Logic)

```yaml
AppHealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: CALCULATED
      ChildHealthChecks:
        - !Ref DatabaseHealthCheck
        - !Ref APIHealthCheck
        - !Ref CacheHealthCheck
      HealthThreshold: 3        # ALL 3 must be healthy
      # HealthThreshold: 2      # 2 of 3 healthy = overall healthy

DatabaseHealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: CLOUDWATCH_METRIC
      AlarmIdentifier:
        Region: us-east-1
        Name: !Ref DatabaseAlarm
      InsufficientDataHealthStatus: Unhealthy
```

### Weighted Routing for Traffic Shifting

```yaml
BlueRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: app.example.com
    Type: A
    SetIdentifier: blue-v1
    Weight: 90
    AliasTarget:
      DNSName: !GetAtt BlueALB.DNSName
      HostedZoneId: !GetAtt BlueALB.CanonicalHostedZoneID
      EvaluateTargetHealth: true

GreenRecord:
  Type: AWS::Route53::RecordSet
  Properties:
    HostedZoneId: !Ref HostedZone
    Name: app.example.com
    Type: A
    SetIdentifier: green-v2
    Weight: 10
    AliasTarget:
      DNSName: !GetAtt GreenALB.DNSName
      HostedZoneId: !GetAtt GreenALB.CanonicalHostedZoneID
      EvaluateTargetHealth: true
```

### Lambda: Automate Weight Shifting

```python
import boto3

def shift_traffic(hosted_zone_id: str, blue_id: str, green_id: str, green_weight: int):
    """
    Gradually shift traffic from blue to green.
    green_weight: 0-100 (percentage for green)
    """
    r53 = boto3.client('route53')
    blue_weight = 100 - green_weight

    r53.change_resource_record_sets(
        HostedZoneId=hosted_zone_id,
        ChangeBatch={
            'Changes': [
                {
                    'Action': 'UPSERT',
                    'ResourceRecordSet': {
                        'Name': 'app.example.com',
                        'Type': 'A',
                        'SetIdentifier': 'blue-v1',
                        'Weight': blue_weight,
                        'AliasTarget': {
                            'HostedZoneId': 'BLUE_ALB_ZONE_ID',
                            'DNSName': 'blue-alb.us-east-1.elb.amazonaws.com',
                            'EvaluateTargetHealth': True
                        }
                    }
                },
                {
                    'Action': 'UPSERT',
                    'ResourceRecordSet': {
                        'Name': 'app.example.com',
                        'Type': 'A',
                        'SetIdentifier': 'green-v2',
                        'Weight': green_weight,
                        'AliasTarget': {
                            'HostedZoneId': 'GREEN_ALB_ZONE_ID',
                            'DNSName': 'green-alb.us-east-1.elb.amazonaws.com',
                            'EvaluateTargetHealth': True
                        }
                    }
                }
            ]
        }
    )
```

### Application Recovery Controller (ARC)

```yaml
# ARC Routing Control for coordinated failover
RecoveryGroup:
  Type: AWS::Route53RecoveryReadiness::RecoveryGroup
  Properties:
    RecoveryGroupName: my-app-recovery-group

ControlPanel:
  Type: AWS::Route53RecoveryControl::ControlPanel
  Properties:
    ClusterArn: !Ref Cluster
    Name: my-app-control-panel

PrimaryRoutingControl:
  Type: AWS::Route53RecoveryControl::RoutingControl
  Properties:
    ControlPanelArn: !Ref ControlPanel
    Name: primary-routing-control

SecondaryRoutingControl:
  Type: AWS::Route53RecoveryControl::RoutingControl
  Properties:
    ControlPanelArn: !Ref ControlPanel
    Name: secondary-routing-control

# Safety Rule: Ensure at least one region is active
SafetyRule:
  Type: AWS::Route53RecoveryControl::SafetyRule
  Properties:
    ControlPanelArn: !Ref ControlPanel
    Name: min-one-region-active
    AssertionRule:
      AssertedControls:
        - !GetAtt PrimaryRoutingControl.RoutingControlArn
        - !GetAtt SecondaryRoutingControl.RoutingControlArn
      WaitPeriodMs: 5000
    RuleConfig:
      Type: ATLEAST
      Value: 1
      Inverted: false
```

---

## 4. DevOps Use Cases

### Use Case 1: Multi-Region Active-Passive DR

```
Normal Operation:
  Users → Route 53 (Failover PRIMARY) → us-east-1 ALB → App

Failure Scenario:
  1. us-east-1 ALB /health returns 503
  2. Route 53 health checker detects 3 consecutive failures (~90s)
  3. Route 53 marks PRIMARY unhealthy
  4. Route 53 returns SECONDARY record (eu-west-1 ALB)
  5. DNS TTL expires on clients (set TTL to 60s for fast failover)
  6. Traffic routes to eu-west-1

Recovery:
  1. us-east-1 comes back healthy
  2. Route 53 health checker detects recovery
  3. PRIMARY automatically becomes active again
  4. Route 53 returns PRIMARY record
```

### Use Case 2: Blue/Green Deployment via DNS Weight Shifting

```
Phase 1: Deploy Green (Weight 0)
  Blue: 100, Green: 0 — no traffic to new version

Phase 2: Canary (Weight 10)
  Blue: 90, Green: 10 — 10% canary traffic
  Monitor: error rates, latency in CloudWatch

Phase 3: Gradual Increase
  Blue: 50, Green: 50 — half traffic
  Blue: 0, Green: 100 — full cutover

Phase 4: Cleanup
  Remove Blue records after monitoring period
  Blue ALB/instances terminated

Key consideration: DNS TTL means rollback is not instant
- Set TTL to 60s before shifting traffic
- After stable, increase TTL to reduce DNS query costs
```

### Use Case 3: Geolocation + Compliance Routing

```
GDPR Compliance:
  EU users → eu-west-1 (data stays in Europe)
  US users → us-east-1
  All others → default record

Route 53 config:
  europe.api.example.com → eu-west-1 ALB
  *.api.example.com → us-east-1 ALB (default)

Geolocation records:
  Continent EU → eu-west-1
  Default → us-east-1
```

---

## 5. Integration Points

| Service | Route 53 Integration |
|---------|---------------------|
| **ALB/NLB** | Alias records (no extra charges, automatic IP updates) |
| **CloudFront** | Alias records for CDN endpoints |
| **S3 static sites** | Alias records for S3 website endpoints |
| **API Gateway** | Custom domain names with alias records |
| **Elastic Beanstalk** | CNAME or alias for EB environment URL |
| **CloudWatch** | Alarm-based health checks |
| **ARC** | Routing controls for coordinated failover |
| **ACM** | TLS certificates for domain validation |
| **VPC** | Private hosted zones for internal DNS |

---

## 6. Exam Traps & Tips

### Trap 1: Failover PRIMARY Health Check Mandatory
- MUST attach health check to PRIMARY failover record
- Without health check, Route 53 always returns PRIMARY (even if it's down)
- SECONDARY record health check is optional

### Trap 2: Alias vs. CNAME
- **Alias records** — free, work at zone apex (example.com), auto-update IPs
- **CNAME records** — charged per query, can't use at zone apex
- Use Alias for: ALB, NLB, CloudFront, S3, Elastic Beanstalk, API Gateway
- Use CNAME only for non-AWS resources (third-party services)

### Trap 3: Geolocation Default Record Required
- If user's location matches no geolocation rule AND no default exists → NXDOMAIN
- Always configure a default geolocation record as catchall

### Trap 4: DNS TTL and Failover Speed
- DNS TTL controls how long resolvers cache records
- Low TTL (60s) = faster failover, more DNS queries (cost)
- High TTL (300s+) = slower failover, fewer DNS queries
- Health checker failure detection: 3 checks × 30s = 90 seconds minimum

### Trap 5: EvaluateTargetHealth on Alias Records
- `EvaluateTargetHealth: true` on alias records makes Route 53 check target health
- Without it, Route 53 returns the alias even if ALB has no healthy targets
- Always set `EvaluateTargetHealth: true` for production failover setups

### Trap 6: Multivalue Answer ≠ Load Balancer
- Multivalue returns up to 8 healthy IPs; client picks one
- No session affinity, no connection draining, no sophisticated routing
- Use ALB/NLB for actual load balancing

### Trap 7: ARC vs. Standard Failover
- Standard Route 53 failover: automatic based on health checks (~90s)
- ARC: manual, coordinated failover with safety rules and operator control
- ARC is for when you need human-in-the-loop for compliance/safety

---

## 7. Practice Questions

**Q1.** A company has a multi-region application with Route 53 Failover routing. During a regional outage in us-east-1, traffic did NOT fail over to eu-west-1, even though eu-west-1 was healthy. What is the most likely cause?

A) The SECONDARY record has an incorrect ALB ARN  
B) The PRIMARY record does not have an associated health check  
C) The DNS TTL is too high  
D) Both records are configured as PRIMARY

**Answer: B**  
*Explanation:* Route 53 Failover routing requires a health check on the PRIMARY record. Without a health check, Route 53 considers the PRIMARY always healthy and never routes to SECONDARY, regardless of actual endpoint health.

---

**Q2.** A team wants to gradually shift 10% of traffic to a new application version using Route 53. They configure two A records with weights 90 and 10. After deployment, they observe that approximately 50% of traffic is going to each version. What is the likely cause?

A) Route 53 weighted routing doesn't work with ALB alias records  
B) The new version record has Weight: 10 but the old version has Weight: 0  
C) DNS caching is distributing traffic evenly across both records  
D) Both records have the same SetIdentifier value

**Answer: B**  
*Explanation:* If the old version record has Weight: 0 and the new version has Weight: 10, Route 53 treats Weight: 0 as "no traffic intended" but with only one active weighted record, it distributes traffic equally between all records when all weights are 0. The correct setup is 90 (old) and 10 (new) = 90+10=100, so 10/(90+10)=10% to new version.

---

**Q3.** A company needs to comply with GDPR by ensuring that users in the European Union are only served by servers in the eu-west-1 region. Users outside Europe should use us-east-1. What Route 53 configuration achieves this?

A) Latency routing with separate record sets for each region  
B) Geolocation routing with continent EU → eu-west-1 and a default record → us-east-1  
C) Failover routing with eu-west-1 as PRIMARY  
D) Weighted routing with EU users getting 100% to eu-west-1

**Answer: B**  
*Explanation:* Geolocation routing routes based on the geographic origin of the DNS query. Configuring continent EU → eu-west-1 ensures all EU users route to the GDPR-compliant region. A default record is required to catch users from non-EU locations.

---

**Q4.** A team uses Route 53 health checks to monitor their API endpoint. The API uses HTTPS on port 443, but the health check was configured for HTTP on port 80. The endpoint is healthy but Route 53 shows it as unhealthy. What is the cause?

A) Route 53 health checkers cannot check HTTPS endpoints  
B) The health check protocol (HTTP/80) is getting a redirect or no response from the HTTPS-only endpoint  
C) The health check interval is too short  
D) The health check needs to be associated with a CloudWatch alarm

**Answer: B**  
*Explanation:* If the API only accepts HTTPS on port 443, an HTTP check on port 80 will either receive a redirect (301), a connection refused, or no response — all of which Route 53 interprets as unhealthy. The health check must be configured as HTTPS on port 443 with the correct resource path.

---

**Q5.** A company uses Route 53 Application Recovery Controller (ARC) for their multi-region application. During a planned maintenance, the operator wants to manually fail over from us-east-1 to eu-west-1. A safety rule requires at least one region to be active. What happens when the operator tries to disable the us-east-1 routing control?

A) ARC immediately disables us-east-1 routing control  
B) ARC blocks the change because only eu-west-1 routing control is currently enabled  
C) ARC requires disabling us-east-1 and enabling eu-west-1 as an atomic operation  
D) ARC automatically enables eu-west-1 before allowing us-east-1 to be disabled

**Answer: C**  
*Explanation:* ARC safety rules enforce constraints on routing control state changes. The "at least one region active" safety rule requires that the total active routing controls meet the threshold. To failover safely, the operator must enable eu-west-1 routing control and disable us-east-1 routing control simultaneously (atomic operation) so the safety rule is satisfied throughout the transition.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **Failover PRIMARY** must have a health check — without it, no automatic failover
- **Alias records** are free and work at zone apex; **CNAME** costs per query and doesn't work at apex
- **Geolocation** requires a default record or unlisted locations get NXDOMAIN
- **`EvaluateTargetHealth: true`** on alias records is essential for proper failover
- **Weighted routing**: weight 0 = no traffic; all zeros = equal distribution
- **Multivalue Answer**: returns up to 8 healthy IPs, not a real load balancer
- **DNS TTL = failover speed**: low TTL (60s) for fast failover, higher for stability
- **ARC** = manual coordinated failover with safety rules; Route 53 failover = automatic

### Routing Policy Selection Guide

| Use Case | Policy |
|----------|--------|
| Active-passive DR | Failover |
| Gradual traffic shift / canary | Weighted |
| Route to closest region | Latency |
| Data residency / GDPR | Geolocation |
| Simple health-checked multi-IP | Multivalue Answer |
| Coordinated multi-region failover | ARC + Routing Controls |
| Single endpoint | Simple |
