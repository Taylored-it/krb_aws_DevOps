# 53 - VPC Security for DevOps

## 1. Overview

VPC security is foundational to protecting AWS workloads. For DOP-C02, understand VPC security controls relevant to DevOps: security groups, NACLs, VPC endpoints, flow logs, and network segmentation patterns for multi-tier applications and CI/CD pipelines.

**Key VPC security concepts:**
- Security Groups vs. NACLs
- VPC Endpoints (Gateway and Interface)
- VPC Flow Logs for network monitoring
- Network segmentation for multi-tier architectures
- Private subnets + NAT Gateway pattern
- PrivateLink for service access

---

## 2. Deep Dive

### Security Groups vs. NACLs

```
Security Groups:
  - Stateful (tracks connections; return traffic automatically allowed)
  - Applied at instance/ENI level
  - Only ALLOW rules (no explicit deny)
  - Evaluated as a whole (all rules)
  - Source can be: CIDR, security group ID, prefix list

NACLs (Network ACLs):
  - Stateless (must allow return traffic explicitly)
  - Applied at subnet level
  - Allow AND Deny rules
  - Rules evaluated in order (lowest number first)
  - Source/destination: CIDR only
  - Rule 32767: implicit DENY ALL (always last)

When to use each:
  Security Groups: fine-grained instance-level control (primary)
  NACLs: subnet-level additional layer, explicit deny for specific CIDRs
         (rarely needed with proper security group design)
```

### VPC Endpoints

```
Gateway Endpoints (FREE):
  - S3 and DynamoDB only
  - Attached to route table
  - Traffic stays within AWS network (no NAT needed for S3/DynamoDB)
  
Interface Endpoints (COST: ~$0.01/hr + data):
  - Uses PrivateLink
  - Creates ENI in your subnet
  - Supports 100+ AWS services (EC2, CloudWatch, SSM, KMS, etc.)
  - DNS: resolves service endpoint to private IP
  - Required for SSM Session Manager in private VPC
  
VPC Endpoint Policy:
  Controls what actions are allowed through the endpoint
  Example: S3 endpoint policy allowing only your organization's buckets
```

**Required VPC endpoints for SSM Session Manager (no NAT):**
```
ssm.REGION.amazonaws.com         — SSM core
ec2messages.REGION.amazonaws.com — SSM messaging
ssmmessages.REGION.amazonaws.com — Session Manager messages
```

**Required for Lambda in VPC calling AWS services:**
```
Without NAT Gateway or VPC endpoints → no internet access → cannot call AWS APIs
Options:
  1. NAT Gateway (expensive, all traffic)
  2. VPC endpoints for each service used (more secure, per-service)
```

### VPC Flow Logs

```
Captures: source/dest IP, ports, protocol, bytes, packets, action (ACCEPT/REJECT)
Destinations: CloudWatch Logs, S3, Kinesis Data Firehose

Log format:
  2 123456789012 eni-12345678 10.0.1.5 10.0.2.5 49376 443 6 20 840 1620000000 1620000060 ACCEPT OK
  version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status

Custom format (select only needed fields):
  ${version} ${account-id} ${instance-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${action}

Analysis:
  CloudWatch Logs Insights: query flow logs
  Athena: SQL queries on S3-stored flow logs
  VPC Reachability Analyzer: path-based analysis (not flow logs)
```

### Network Segmentation Patterns

```
Multi-tier architecture:
  Public Subnet: Load balancers, NAT Gateways, bastion hosts
  Private Subnet: Application servers (ECS, EC2, Lambda)
  Database Subnet: RDS, ElastiCache (most restrictive)

Security group chain:
  ALB-SG → accepts 443 from 0.0.0.0/0
  App-SG → accepts 8080 from ALB-SG only
  DB-SG  → accepts 5432 from App-SG only

Nothing should directly access DB-SG except App-SG
```

---

## 3. Configuration & Code Examples

### CloudFormation: Secure VPC with Endpoints

```yaml
# Private subnet security groups for ECS + RDS
AppSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Application tier security group
    VpcId: !Ref VPC
    SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 8080
        ToPort: 8080
        SourceSecurityGroupId: !Ref ALBSecurityGroup
    SecurityGroupEgress:
      - IpProtocol: tcp
        FromPort: 5432
        ToPort: 5432
        DestinationSecurityGroupId: !Ref DatabaseSecurityGroup
      - IpProtocol: tcp
        FromPort: 443
        ToPort: 443
        CidrIp: 0.0.0.0/0    # Outbound HTTPS for external calls

DatabaseSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Database tier - only app can connect
    VpcId: !Ref VPC
    SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 5432
        ToPort: 5432
        SourceSecurityGroupId: !Ref AppSecurityGroup

# S3 Gateway Endpoint (free, no NAT needed for S3)
S3GatewayEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    VpcId: !Ref VPC
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.s3'
    VpcEndpointType: Gateway
    RouteTableIds:
      - !Ref PrivateRouteTable
    PolicyDocument:
      Version: '2012-10-17'
      Statement:
        - Effect: Allow
          Principal: '*'
          Action: 's3:*'
          Resource:
            - !Sub 'arn:aws:s3:::my-app-bucket'
            - !Sub 'arn:aws:s3:::my-app-bucket/*'

# SSM Interface Endpoints (for Session Manager without internet)
SSMEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    VpcId: !Ref VPC
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssm'
    VpcEndpointType: Interface
    SubnetIds: !Ref PrivateSubnets
    SecurityGroupIds:
      - !Ref EndpointSecurityGroup
    PrivateDnsEnabled: true

SSMMessagesEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    VpcId: !Ref VPC
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssmmessages'
    VpcEndpointType: Interface
    SubnetIds: !Ref PrivateSubnets
    SecurityGroupIds:
      - !Ref EndpointSecurityGroup
    PrivateDnsEnabled: true

EC2MessagesEndpoint:
  Type: AWS::EC2::VPCEndpoint
  Properties:
    VpcId: !Ref VPC
    ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ec2messages'
    VpcEndpointType: Interface
    SubnetIds: !Ref PrivateSubnets
    SecurityGroupIds:
      - !Ref EndpointSecurityGroup
    PrivateDnsEnabled: true

# VPC Flow Logs
VPCFlowLog:
  Type: AWS::EC2::FlowLog
  Properties:
    DeliverLogsPermissionArn: !GetAtt FlowLogRole.Arn
    LogGroupName: !Ref FlowLogGroup
    ResourceId: !Ref VPC
    ResourceType: VPC
    TrafficType: ALL
    LogFormat: '${version} ${account-id} ${instance-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${action} ${bytes} ${start} ${end}'
```

### Security Group Automation

```python
import boto3

def audit_security_group_exposure():
    """Find security groups with wide-open ingress rules."""
    ec2 = boto3.client('ec2')
    findings = []
    
    security_groups = ec2.describe_security_groups()['SecurityGroups']
    
    for sg in security_groups:
        for rule in sg['IpPermissions']:
            from_port = rule.get('FromPort', 0)
            to_port = rule.get('ToPort', 65535)
            
            for cidr in rule.get('IpRanges', []):
                ip_range = cidr.get('CidrIp', '')
                if ip_range in ['0.0.0.0/0', '::/0']:
                    # Check for dangerous open ports
                    dangerous_ports = [22, 3389, 3306, 5432, 6379, 27017]
                    for port in range(from_port, min(to_port + 1, 65536)):
                        if port in dangerous_ports:
                            findings.append({
                                'sgId': sg['GroupId'],
                                'sgName': sg['GroupName'],
                                'vpcId': sg['VpcId'],
                                'port': port,
                                'cidr': ip_range,
                                'severity': 'HIGH'
                            })
    
    return findings
```

---

## 4. DevOps Use Cases

### Use Case: Private CI/CD Pipeline

```
CodeBuild in VPC private subnet:
  - Accesses private ECR via VPC endpoint
  - Accesses private code repos (GitHub via Direct Connect/VPN)
  - Pushes to private S3 artifacts via S3 gateway endpoint
  - No internet access required (all via VPC endpoints)

Benefits:
  - Build environment never touches public internet
  - Source code never leaves private network
  - Compliance: data stays within VPC boundary

Required VPC endpoints for CodeBuild in VPC:
  - s3 (gateway) — artifacts
  - ecr.api + ecr.dkr — container registry
  - logs — CloudWatch Logs
  - codeartifact.api + codeartifact.repositories — package manager
  - secretsmanager — credentials
  - ssm — parameter store
```

---

## 5. Integration Points

| Service | VPC Integration |
|---------|----------------|
| **Session Manager** | Needs 3 VPC endpoints: ssm, ec2messages, ssmmessages |
| **Lambda** | VPC mode for private resource access; needs NAT/endpoints for AWS APIs |
| **CodeBuild** | VPC mode for private network access |
| **ECS Fargate** | Always in VPC; uses VPC endpoints for private comms |
| **GuardDuty** | Analyzes VPC Flow Logs automatically |
| **Config** | `vpc-flow-logs-enabled` rule checks VPC Flow Logs |
| **Inspector** | `network reachability` findings based on security group analysis |

---

## 6. Exam Traps & Tips

### Trap 1: Security Groups are Stateful
- Return traffic is automatically allowed in security groups
- If inbound 443 is allowed, the response automatically passes outbound
- NACLs are stateless — must explicitly allow return traffic (ephemeral ports 1024-65535)

### Trap 2: VPC Endpoint for S3 is Free
- S3 and DynamoDB Gateway endpoints are FREE
- Interface endpoints cost ~$0.01/hour per AZ
- Use Gateway endpoints for S3/DynamoDB; Interface for other services

### Trap 3: Lambda in VPC Needs Endpoints or NAT
- Lambda in VPC cannot call AWS services without NAT Gateway or VPC endpoints
- Common mistake: Lambda in VPC, calls DynamoDB, fails because no route
- Solution: Add DynamoDB endpoint to VPC, or use NAT Gateway (if internet also needed)

### Trap 4: Session Manager 3 Endpoints
- SSM Session Manager requires ALL THREE endpoints: ssm, ec2messages, ssmmessages
- Missing any one → session won't connect
- Endpoint security group must allow HTTPS (443) from instance subnets

### Trap 5: VPC Flow Logs Capture Accepted AND Rejected Traffic
- `TrafficType: ALL` captures both ACCEPT and REJECT
- `TrafficType: REJECT` only captures blocked traffic (useful for security analysis)
- Flow logs don't capture: DNS queries (Route 53 resolves); traffic to 169.254.x.x

---

## 7. Practice Questions

**Q1.** A Lambda function in a private VPC subnet needs to read from DynamoDB and write to S3. Without any internet access or NAT Gateway, how can this be enabled?

A) Lambda functions in VPCs cannot access DynamoDB or S3  
B) Add a DynamoDB Gateway Endpoint and an S3 Gateway Endpoint to the VPC; both are free and allow private access to these services  
C) Add a NAT Gateway to the public subnet and route Lambda's traffic through it  
D) Assign a public IP to the Lambda function

**Answer: B**  
*Explanation:* S3 and DynamoDB support Gateway Endpoints which are FREE and allow traffic from VPC resources directly to these AWS services without internet access. Gateway endpoints are attached to route tables. Lambda in private subnets can then access S3 and DynamoDB via these endpoints with no NAT Gateway required. Interface endpoints would be needed for other AWS services.

---

**Q2.** A security audit finds that EC2 instances in the database subnet can be accessed via SSH from anywhere (0.0.0.0/0 on port 22). What is the recommended fix that maintains operational access without public exposure?

A) Remove port 22 from the database security group; use AWS Systems Manager Session Manager for shell access via VPC endpoints  
B) Restrict port 22 to the corporate office IP range  
C) Deploy a bastion host in the public subnet and add bastion's security group as source  
D) Enable SSH key-based authentication to limit access

**Answer: A**  
*Explanation:* AWS best practice is to remove SSH entirely and use Systems Manager Session Manager, which requires no open inbound ports. Session Manager works through the SSM agent and VPC endpoints (ssm, ec2messages, ssmmessages), providing audit-logged shell access without any SSH port exposure. This eliminates the attack surface entirely rather than just limiting it.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Security groups = **stateful**, instance level, ALLOW only
- NACLs = **stateless**, subnet level, ALLOW and DENY
- S3 and DynamoDB endpoints = **Gateway** (free); everything else = **Interface** (cost)
- Session Manager requires **3 endpoints**: ssm, ec2messages, ssmmessages
- Lambda in VPC needs **NAT Gateway OR VPC endpoints** for AWS service access
- VPC Flow Logs: ACCEPT and REJECT, not DNS queries or instance metadata traffic

### Security Group Best Practice

```
ALB-SG: 443 from 0.0.0.0/0
App-SG: 8080 from ALB-SG
DB-SG:  5432 from App-SG

Never: DB-SG allow from 0.0.0.0/0
Never: App-SG allow SSH from 0.0.0.0/0
Always: Use SSM Session Manager instead of SSH
```
