# 40 - Amazon Macie

## 1. Overview

Amazon Macie uses machine learning to automatically discover, classify, and protect sensitive data stored in Amazon S3. For DOP-C02, Macie is relevant as a data security service that integrates with Security Hub and EventBridge to automate responses to sensitive data exposure.

**What Macie does:**
- Discovers sensitive data: PII, financial data, credentials, health information
- Evaluates S3 bucket security posture (public access, encryption, replication)
- Generates findings when sensitive data is found in unexpected locations
- Integrates with Security Hub and EventBridge for automated response

---

## 2. Deep Dive

### Macie Finding Types

**Sensitive data findings:**
```
SensitiveData:S3Object/Personal       — PII (names, SSNs, DOBs, addresses)
SensitiveData:S3Object/Financial      — Credit card numbers, bank accounts
SensitiveData:S3Object/Credentials   — Passwords, API keys, secret keys
SensitiveData:S3Object/Medical        — Health records, prescriptions
SensitiveData:S3Object/Multiple       — Multiple sensitive data types
SensitiveData:S3Object/CustomIdentifier — Matches your custom patterns
```

**Policy findings (S3 bucket security):**
```
Policy:IAMUser/S3BucketSharedExternally — Bucket shared with external accounts
Policy:IAMUser/S3BucketPubliclyAccessible — Bucket publicly accessible
Policy:IAMUser/S3BlockPublicAccessDisabled — Public access block disabled
Policy:IAMUser/S3BucketEncryptionDisabled — Default encryption disabled
Policy:IAMUser/S3BucketReplicationDisabled — Replication not configured
```

### Custom Data Identifiers

```
Detect organization-specific sensitive data:

Example: Employee ID format
  Pattern: EMP-[0-9]{6}
  Keywords: ['employee', 'emp_id']
  Maximum match distance: 50 characters

Example: Internal project codes
  Pattern: PROJ-[A-Z]{3}-[0-9]{4}
  Keywords: ['project code', 'project_id']
```

### Macie + EventBridge Automation

```
Macie finding → EventBridge
  → Lambda response:
    - Sensitive data in non-prod bucket → alert data team
    - Sensitive data in public bucket → immediately block public access
    - Financial data in unencrypted bucket → enable encryption
    - AWS credentials found → revoke them immediately
```

---

## 3. Configuration & Code Examples

### CloudFormation: Enable Macie with Auto-Response

```yaml
# Enable Macie (via AWS::Macie::Session)
MacieSession:
  Type: AWS::Macie::Session
  Properties:
    Status: ENABLED
    FindingPublishingFrequency: FIFTEEN_MINUTES

# EventBridge rule for sensitive credentials found in S3
CredentialsFindingRule:
  Type: AWS::Events::Rule
  Properties:
    Name: macie-credentials-found
    State: ENABLED
    EventPattern:
      source:
        - aws.macie
      detail-type:
        - Macie Finding
      detail:
        type:
          - SensitiveData:S3Object/Credentials
    Targets:
      - Id: CredentialsResponse
        Arn: !GetAtt CredentialsResponseFunction.Arn
```

### Automated Response to Sensitive Data Exposure

```python
import boto3
import json

def handler(event, context):
    """Respond to Macie findings."""
    finding = event['detail']
    finding_type = finding['type']
    
    # Extract affected S3 object
    resource = finding['resourcesAffected']
    bucket = resource.get('s3Bucket', {})
    s3_object = resource.get('s3Object', {})
    
    bucket_name = bucket.get('name')
    object_key = s3_object.get('key')
    
    if finding_type == 'SensitiveData:S3Object/Credentials':
        handle_credentials_exposure(bucket_name, object_key, finding)
    elif finding_type.startswith('Policy:IAMUser/S3BucketPubliclyAccessible'):
        block_public_access(bucket_name)

def handle_credentials_exposure(bucket_name, object_key, finding):
    """Respond to AWS credentials found in S3."""
    s3 = boto3.client('s3')
    iam = boto3.client('iam')
    sns = boto3.client('sns')
    
    # Get the object to extract the credentials
    response = s3.get_object(Bucket=bucket_name, Key=object_key)
    content = response['Body'].read().decode('utf-8')
    
    # Extract access key IDs (pattern: AKIA...)
    import re
    access_keys = re.findall(r'AKIA[A-Z0-9]{16}', content)
    
    for key_id in access_keys:
        try:
            # Deactivate the exposed key
            iam.update_access_key(
                AccessKeyId=key_id,
                Status='Inactive'
            )
            print(f"Deactivated exposed access key: {key_id}")
        except Exception as e:
            print(f"Could not deactivate key {key_id}: {e}")
    
    # Alert security team
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:security-critical',
        Subject='CRITICAL: AWS Credentials Found in S3',
        Message=json.dumps({
            'bucket': bucket_name,
            'object': object_key,
            'accessKeysFound': access_keys,
            'action': 'Access keys deactivated automatically',
            'findingId': finding['id']
        }, indent=2)
    )

def block_public_access(bucket_name):
    """Block public access on exposed bucket."""
    s3 = boto3.client('s3')
    s3.put_public_access_block(
        Bucket=bucket_name,
        PublicAccessBlockConfiguration={
            'BlockPublicAcls': True,
            'IgnorePublicAcls': True,
            'BlockPublicPolicy': True,
            'RestrictPublicBuckets': True
        }
    )
    print(f"Blocked public access on bucket: {bucket_name}")
```

---

## 4. DevOps Use Cases

### Use Case: Data Loss Prevention (DLP) Pipeline

```
Developers upload files to S3 for processing
  ↓
Macie: continuous monitoring, finds PII in upload bucket
  ↓
EventBridge: SensitiveData finding
  ↓
Lambda:
  1. Tag the S3 object: SensitiveData=PII
  2. Move to encrypted sensitive-data bucket
  3. Block access to original object
  4. Notify data team owner
  5. Log incident to compliance system
  ↓
Operations team reviews and decides:
  - Was this expected? → Archive finding
  - Not expected? → Investigate data leak
```

---

## 5. Integration Points

| Service | Macie Integration |
|---------|------------------|
| **S3** | Primary data source — scans S3 bucket objects |
| **Security Hub** | All Macie findings flow to Security Hub |
| **EventBridge** | Findings trigger automated workflows |
| **KMS** | Macie identifies unencrypted buckets |
| **Organizations** | Multi-account management with delegated admin |
| **Lambda** | Automated response to findings |

---

## 6. Exam Traps & Tips

### Trap 1: Macie Only Scans S3
- Macie scans S3 objects (not RDS, DynamoDB, EBS)
- For database sensitive data: use Amazon Comprehend for custom scanning
- S3 is the main use case on the exam

### Trap 2: Discovery Jobs vs. Continuous Monitoring
- **Sensitive data discovery jobs**: one-time or scheduled deep scan
- **Automated sensitive data discovery**: Macie continuously samples objects (lighter weight)
- Policy findings (bucket security) are continuous regardless

### Trap 3: Macie Findings vs. Policy Findings
- **Sensitive data findings**: found sensitive content IN objects
- **Policy findings**: bucket CONFIGURATION issues (public access, encryption)
- Both types flow to Security Hub and EventBridge

---

## 7. Practice Questions

**Q1.** A DevOps team accidentally pushed a file containing AWS access keys to an S3 bucket accessible to multiple teams. How can they automate both detection and immediate response?

A) Enable CloudTrail data events for S3 and manually scan logs for access key patterns  
B) Enable Amazon Macie with EventBridge integration; when `SensitiveData:S3Object/Credentials` finding fires, trigger Lambda to deactivate the exposed keys and alert the security team  
C) Use GuardDuty to detect credential exposure in S3  
D) Configure S3 event notifications to trigger Lambda that scans all uploaded objects for credentials

**Answer: B**  
*Explanation:* Amazon Macie uses ML to detect credentials (including AWS access keys) in S3 objects. The `SensitiveData:S3Object/Credentials` finding triggers an EventBridge rule that invokes Lambda. The Lambda can extract the access key IDs from the finding or object, call `iam:UpdateAccessKey` to deactivate them, and alert the security team — all within minutes of the upload.

---

**Q2.** A compliance team needs to ensure no S3 buckets in their account store GDPR-protected PII data without encryption. How can this be continuously enforced?

A) Run manual audits quarterly  
B) Enable Macie to detect PII in S3 objects (SensitiveData:S3Object/Personal findings) and separately monitor for encryption via Policy findings; set up automated alerts and remediation  
C) Use AWS Config to scan S3 object contents for PII  
D) GuardDuty will detect PII data exposure

**Answer: B**  
*Explanation:* Macie continuously discovers PII (names, SSNs, DOBs) via SensitiveData findings AND evaluates bucket security posture (Policy:IAMUser/S3BucketEncryptionDisabled) via policy findings. Combined, these provide both detection of sensitive data and enforcement of encryption requirements. AWS Config cannot scan object content for PII, and GuardDuty focuses on threats, not data classification.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Macie = **S3 only** (not RDS, DynamoDB, EBS)
- Two finding types: **SensitiveData** (found in objects) and **Policy** (bucket configuration)
- Custom data identifiers: regex patterns for org-specific sensitive data
- Findings flow to **Security Hub** and **EventBridge**
- Multi-account: delegated admin via Organizations
- Policy findings (public access, encryption) are **continuous**; deep object scanning uses discovery jobs

### Response Pattern

```
Macie Finding → EventBridge → Lambda
  Credentials found → deactivate IAM keys + alert
  PII found in wrong bucket → quarantine + notify DPO  
  Public bucket → block public access automatically
```
