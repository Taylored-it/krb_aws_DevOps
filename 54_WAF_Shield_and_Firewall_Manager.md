# 54 - WAF, Shield, and Firewall Manager

## 1. Overview

AWS WAF, Shield, and Firewall Manager provide protection against web application attacks and DDoS threats. For DOP-C02, understand how these services integrate into DevOps architectures and how to automate security policy deployment across multiple accounts.

**Three services:**
- **AWS WAF** — Web Application Firewall (Layer 7 protection)
- **AWS Shield** — DDoS protection (Standard free, Advanced paid)
- **Firewall Manager** — Centralized policy management across accounts

---

## 2. Deep Dive

### AWS WAF

**What WAF protects:**
```
Attachment points:
  - Application Load Balancer
  - API Gateway (REST and HTTP)
  - CloudFront distribution
  - AppSync (GraphQL)
  - Cognito User Pool

Layer 7 protection:
  - SQL injection
  - Cross-site scripting (XSS)
  - Rate limiting (count requests per IP)
  - Geographic restrictions (block by country)
  - IP reputation lists (known malicious IPs)
  - Bot control (block automated scanners)
  - Custom rules (business-specific logic)
```

**WAF rule types:**
```
Managed Rule Groups (AWS and Marketplace):
  AWS-AWSManagedRulesCommonRuleSet         — OWASP top 10 protections
  AWS-AWSManagedRulesAmazonIpReputationList — Known bad IPs
  AWS-AWSManagedRulesBotControlRuleSet     — Bot mitigation
  AWS-AWSManagedRulesSQLiRuleSet           — SQL injection protection
  AWS-AWSManagedRulesLinuxRuleSet          — Linux OS exploit patterns
  
Custom Rules:
  - Rate limiting: >100 req/5min from same IP → block
  - Geo blocking: deny requests from specific countries
  - Header matching: require specific header values
  - Size constraints: reject bodies > 8KB
  - Regex patterns: custom attack signatures
```

**WAF Web ACL with Rule Actions:**
```
Rules evaluated in priority order (lowest number first):
  Priority 0: AWS-AWSManagedRulesCommonRuleSet  → Block
  Priority 1: RateLimitRule (100 req/5min)      → Block
  Priority 2: AllowListRule (your IP)           → Allow
  Default Action: Allow (or Block for API)
```

### WAF Rule in CloudFormation

```yaml
WebACL:
  Type: AWS::WAFv2::WebACL
  Properties:
    Name: production-waf
    Scope: REGIONAL            # or CLOUDFRONT (must be us-east-1)
    DefaultAction:
      Allow: {}                # Default: allow; rules override
    Rules:
      - Name: CommonRuleSet
        Priority: 0
        OverrideAction:
          None: {}             # Use rule group's actions
        Statement:
          ManagedRuleGroupStatement:
            VendorName: AWS
            Name: AWSManagedRulesCommonRuleSet
        VisibilityConfig:
          SampledRequestsEnabled: true
          CloudWatchMetricsEnabled: true
          MetricName: CommonRuleSetMetric
      
      - Name: RateLimit
        Priority: 1
        Action:
          Block: {}
        Statement:
          RateBasedStatement:
            Limit: 1000        # requests per 5 minutes per IP
            AggregateKeyType: IP
        VisibilityConfig:
          SampledRequestsEnabled: true
          CloudWatchMetricsEnabled: true
          MetricName: RateLimitMetric
      
      - Name: BlockSQLInjection
        Priority: 2
        Action:
          Block: {}
        Statement:
          SqliMatchStatement:
            FieldToMatch:
              Body: {}
            TextTransformations:
              - Priority: 0
                Type: URL_DECODE
              - Priority: 1
                Type: HTML_ENTITY_DECODE
        VisibilityConfig:
          SampledRequestsEnabled: true
          CloudWatchMetricsEnabled: true
          MetricName: SQLiMetric

    VisibilityConfig:
      SampledRequestsEnabled: true
      CloudWatchMetricsEnabled: true
      MetricName: ProductionWAF

# Associate with ALB
WebACLAssociation:
  Type: AWS::WAFv2::WebACLAssociation
  Properties:
    ResourceArn: !Ref ApplicationLoadBalancer
    WebACLArn: !GetAtt WebACL.Arn
```

### AWS Shield

```
Shield Standard (FREE, automatic):
  - Protects all AWS resources from common DDoS attacks
  - Layer 3 and Layer 4 protection
  - SYN floods, UDP reflection, volumetric attacks
  - Automatic detection and mitigation

Shield Advanced ($3,000/month + data transfer):
  Additional protections:
    - Layer 7 WAF protection (when combined with WAF)
    - DRT (DDoS Response Team) support 24/7
    - Cost protection: credits for scaling costs during DDoS
    - Advanced attack analytics
    - Route 53, CloudFront, Global Accelerator, ALB, EIP protection
    - Dashboard: historical attack reports
    - SLA: improved protection response
    
When to use Shield Advanced:
  - High-value applications
  - Applications frequently targeted by DDoS
  - Need 24/7 DRT support
  - Cost protection for DDoS-induced scaling costs
```

### AWS Firewall Manager

```
Centrally manage WAF, Shield Advanced, Security Groups, and Network Firewall
across all accounts in an AWS Organization.

What Firewall Manager manages:
  - WAF Web ACLs (apply same rules to all accounts' ALBs)
  - Shield Advanced protection (enable for all accounts' resources)
  - Security Groups (enforce baseline security group rules)
  - Network Firewall policies (centralized network filtering)
  - Route 53 Resolver DNS Firewall

Use case:
  Security team defines policies once in Firewall Manager
  Policies auto-apply to all existing and new accounts in the OU
  New ALB created in member account? WAF policy automatically applied.
  
Requirements:
  - AWS Organizations enabled
  - Firewall Manager admin account designated
  - AWS Config enabled in all member accounts
```

**Firewall Manager Policy Types:**
```yaml
# WAF Policy: apply same Web ACL to all ALBs in org
WafPolicy:
  Type: WAFV2
  ResourceType: APPLICATION_LOAD_BALANCER
  SecurityServicePolicyData:
    Type: WAFV2
    ManagedServiceData: |
      {
        "type": "WAFV2",
        "defaultAction": {"type": "ALLOW"},
        "preProcessRuleGroups": [
          {
            "ruleGroupArn": null,
            "overrideAction": {"type": "NONE"},
            "managedRuleGroupIdentifier": {
              "vendorName": "AWS",
              "managedRuleGroupName": "AWSManagedRulesCommonRuleSet"
            },
            "ruleGroupType": "ManagedRuleGroup"
          }
        ]
      }
  IncludeMap:
    ORG_UNIT:
      - "r-xxxx"     # Apply to all accounts in org root
  RemediationEnabled: true    # Auto-remediate non-compliance
```

---

## 3. Configuration & Code Examples

### Automated WAF Rule Update from Threat Intel

```python
import boto3
import urllib.request
import json

wafv2 = boto3.client('wafv2')

def update_ip_blocklist():
    """Update WAF IP set from threat intelligence feed."""
    
    # Download threat intel IP list
    with urllib.request.urlopen('https://threat-intel.example.com/malicious-ips.json') as f:
        threat_data = json.loads(f.read())
    
    malicious_ips = threat_data['ips'][:10000]  # WAF limit: 10,000 IPs per set
    
    # Format as CIDR
    addresses = [
        {'IPPrefix': ip if '/' in ip else f'{ip}/32'} 
        for ip in malicious_ips
    ]
    
    # Get current IP set lock token
    ip_set = wafv2.get_ip_set(
        Name='malicious-ips',
        Scope='REGIONAL',
        Id='IP_SET_ID'
    )
    lock_token = ip_set['LockToken']
    
    # Update IP set
    wafv2.update_ip_set(
        Name='malicious-ips',
        Scope='REGIONAL',
        Id='IP_SET_ID',
        LockToken=lock_token,
        Addresses=addresses
    )
    
    print(f"Updated WAF IP blocklist with {len(addresses)} IPs")

# Schedule via EventBridge: cron(0 */6 * * ? *) = every 6 hours
```

### WAF CloudWatch Monitoring

```yaml
# Alert on high WAF block rate
WAFBlockRateAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: waf-high-block-rate
    Namespace: AWS/WAFV2
    MetricName: BlockedRequests
    Dimensions:
      - Name: WebACL
        Value: production-waf
      - Name: Region
        Value: !Ref AWS::Region
      - Name: Rule
        Value: ALL
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 1000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - !Ref SecurityAlertTopic
```

---

## 4. DevOps Use Cases

### Use Case: Defense-in-Depth for Web Application

```
Layer 1 - Network: Shield Standard (automatic)
  → Protects against volumetric DDoS automatically

Layer 2 - Application: WAF on ALB
  → Blocks OWASP top 10 attacks
  → Rate limits aggressive scrapers
  → Blocks known malicious IPs

Layer 3 - Code: SAST/DAST in pipeline
  → Catches vulnerabilities before deployment

Layer 4 - Runtime: GuardDuty + Security Hub
  → Detects anomalous behavior after deployment

Result: Multiple independent layers; compromise of one
        doesn't expose the full application
```

### Use Case: Centralized WAF Management with Firewall Manager

```
Security team in central account:
  1. Define Firewall Manager WAF policy
  2. Include: AWS managed OWASP rule set + custom rate limiting
  3. Target: all ALBs in Production OU

Result:
  - All existing ALBs get WAF applied immediately
  - New ALBs deployed by development teams get WAF automatically
  - Development teams don't need to configure WAF (done centrally)
  - Security team sees all WAF metrics in single dashboard
  - Compliance: all public-facing apps protected
```

---

## 5. Integration Points

| Service | Integration |
|---------|------------|
| **ALB** | WAF Web ACL attachment; Shield Standard protection |
| **CloudFront** | WAF for global edge protection; Shield Advanced |
| **API Gateway** | WAF for API rate limiting and attack protection |
| **Firewall Manager** | Central policy management across org |
| **CloudWatch** | WAF metrics (AllowedRequests, BlockedRequests, CountedRequests) |
| **Kinesis Firehose** | WAF full request/response logging |
| **Organizations** | Firewall Manager manages across all accounts |

---

## 6. Exam Traps & Tips

### Trap 1: WAF Scope = REGIONAL vs. CLOUDFRONT
- REGIONAL = applies to ALB, API Gateway (must be in same region)
- CLOUDFRONT = applies to CloudFront distributions (MUST be created in us-east-1)
- Cross-region WAF for CloudFront: always create the Web ACL in us-east-1

### Trap 2: Shield Standard is Free and Automatic
- Shield Standard is AUTOMATIC — no setup needed, always on
- Shield Advanced is PAID ($3,000/month) — must explicitly enable
- Don't confuse them on exam questions about cost

### Trap 3: Firewall Manager Requires Config
- AWS Config must be enabled in ALL member accounts for Firewall Manager to work
- Without Config: Firewall Manager cannot evaluate policy compliance
- Config's `waf-regional-webacl-not-empty` rule validates WAF configuration

### Trap 4: WAF Rules Evaluated in Priority Order
- Lower priority number = evaluated FIRST
- Rules higher in priority can ALLOW before BLOCK rules are evaluated
- Use priority 0-10 for allow-listed critical rules, higher for blocks

---

## 7. Practice Questions

**Q1.** A company's ALB is receiving SQL injection attempts. They want to block these automatically without disrupting legitimate traffic. What is the most efficient solution?

A) Deploy a Lambda function that analyzes ALB access logs and blocks malicious IPs  
B) Attach a WAF Web ACL to the ALB with `AWSManagedRulesSQLiRuleSet` enabled and action set to Block  
C) Add NACL rules to block SQL injection patterns  
D) Enable Shield Advanced to protect against SQL injection

**Answer: B**  
*Explanation:* AWS WAF with the `AWSManagedRulesSQLiRuleSet` managed rule group automatically detects and blocks SQL injection patterns. Attaching it to the ALB provides Layer 7 protection. NACLs (C) are Layer 4 and cannot inspect application-layer content. Shield protects against DDoS, not injection attacks. Lambda log analysis (A) is reactive, not real-time.

---

**Q2.** A company wants to ensure that every Application Load Balancer deployed across 50 AWS accounts automatically has WAF protection. They don't want to rely on individual teams to remember to configure WAF. What is the most automated approach?

A) Write internal documentation requiring teams to add WAF to every ALB  
B) Use Firewall Manager with a WAF policy targeting the organization root; `RemediationEnabled: true` automatically applies WAF to non-compliant ALBs  
C) Create a Config rule that detects ALBs without WAF and sends email alerts  
D) Use CloudFormation StackSets to deploy WAF in each account

**Answer: B**  
*Explanation:* AWS Firewall Manager with `RemediationEnabled: true` automatically applies the defined WAF policy to any ALB that doesn't have it, across all accounts in the Organization. New ALBs created in any member account are automatically brought into compliance. This requires no developer action and scales automatically to new accounts and resources.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- WAF = Layer 7 (SQL injection, XSS, rate limiting, geo blocking)
- Shield Standard = **free, automatic** DDoS protection
- Shield Advanced = **$3,000/month** + 24/7 DRT + cost protection
- CloudFront WAF = Web ACL must be in **us-east-1** (CLOUDFRONT scope)
- Firewall Manager = centralized policy management across org (requires Config)
- Firewall Manager `RemediationEnabled: true` = auto-fix non-compliant resources
- WAF rules: lower priority number = evaluated first

### When to Use What

| Protection Need | Service |
|----------------|---------|
| SQL injection, XSS, web attacks | WAF |
| Rate limiting per IP | WAF rate-based rule |
| DDoS (automatic) | Shield Standard (free) |
| DDoS + 24/7 support + cost protection | Shield Advanced |
| Apply WAF to all org accounts | Firewall Manager |
| Block known malicious IPs | WAF IP set + threat intel |
