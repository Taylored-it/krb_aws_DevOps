# 47 - Secrets Manager and Parameter Store Advanced

## 1. Overview

Managing secrets securely is a critical DevOps discipline. For DOP-C02, understand when to use Secrets Manager vs. Parameter Store, how to rotate secrets automatically, and how to integrate both services into CI/CD pipelines and application code.

**Decision framework:**
- **Parameter Store** — Configuration values, non-sensitive parameters, limited secret needs
- **Secrets Manager** — Credentials, API keys, database passwords — anything requiring automatic rotation

---

## 2. Deep Dive

### Secrets Manager vs. Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| **Cost** | $0.40/secret/month + API calls | Free (Standard); $0.05/10K API calls (Advanced) |
| **Rotation** | Built-in automatic rotation | Manual only |
| **Size** | Up to 65,536 bytes | 4KB (Standard), 8KB (Advanced) |
| **Cross-account** | Cross-account via resource policy | Cross-account via resource policy |
| **Versioning** | Yes (AWSCURRENT, AWSPENDING, AWSPREVIOUS) | Yes (versions tracked) |
| **Integration** | RDS, Redshift, DocumentDB, Secrets rotation Lambdas | CloudFormation, CodeBuild, ECS, Lambda |
| **Encryption** | KMS always (mandatory) | Optional KMS (SecureString type) |
| **Types** | Single secret type (any JSON/string) | String, StringList, SecureString |

### Secrets Manager Rotation

**How automatic rotation works:**

```
Rotation Lambda lifecycle:
  1. createSecret
     → Generates new credential value
     → Stores as AWSPENDING version alongside AWSCURRENT

  2. setSecret
     → Applies new credential to the target (RDS, etc.)
     → Database password changed to new value

  3. testSecret
     → Verifies new credential works (test connection)
     → If fails → rotation aborted, AWSCURRENT unchanged

  4. finishSecret
     → Moves AWSPENDING → AWSCURRENT
     → Moves AWSCURRENT → AWSPREVIOUS
     → Rotation complete
```

**Rotation Lambda for custom secrets:**
```python
import boto3
import json
import string
import secrets

sm = boto3.client('secretsmanager')

def handler(event, context):
    """Custom rotation Lambda for API keys."""
    arn = event['SecretId']
    token = event['ClientRequestToken']
    step = event['Step']  # createSecret, setSecret, testSecret, finishSecret
    
    # Get current secret metadata
    metadata = sm.describe_secret(SecretId=arn)
    
    if step == 'createSecret':
        create_secret(sm, arn, token)
    elif step == 'setSecret':
        set_secret(sm, arn, token)
    elif step == 'testSecret':
        test_secret(sm, arn, token)
    elif step == 'finishSecret':
        finish_secret(sm, arn, token)

def create_secret(sm, arn, token):
    """Create new secret value and store as AWSPENDING."""
    try:
        # Check if AWSPENDING already exists (retry scenario)
        sm.get_secret_value(SecretId=arn, VersionStage='AWSPENDING',
                            VersionId=token)
        return  # Already exists, skip
    except sm.exceptions.ResourceNotFoundException:
        pass
    
    # Generate new API key
    current = json.loads(sm.get_secret_value(SecretId=arn, 
                                              VersionStage='AWSCURRENT')['SecretString'])
    
    new_secret = {
        'api_key': generate_api_key(),
        'api_endpoint': current['api_endpoint']  # Preserve static values
    }
    
    sm.put_secret_value(
        SecretId=arn,
        ClientRequestToken=token,
        SecretString=json.dumps(new_secret),
        VersionStages=['AWSPENDING']
    )

def set_secret(sm, arn, token):
    """Apply the new secret to the target system."""
    new_secret = json.loads(sm.get_secret_value(SecretId=arn, 
                                                  VersionStage='AWSPENDING',
                                                  VersionId=token)['SecretString'])
    # Register new API key with external service
    register_api_key(new_secret['api_key'])

def test_secret(sm, arn, token):
    """Test the new credential works."""
    new_secret = json.loads(sm.get_secret_value(SecretId=arn, 
                                                  VersionStage='AWSPENDING',
                                                  VersionId=token)['SecretString'])
    # Test API call with new key
    if not test_api_key(new_secret['api_key']):
        raise ValueError("New API key validation failed")

def finish_secret(sm, arn, token):
    """Move AWSPENDING to AWSCURRENT."""
    metadata = sm.describe_secret(SecretId=arn)
    current_version = None
    for version, stages in metadata['VersionIdsToStages'].items():
        if 'AWSCURRENT' in stages:
            if version == token:
                return  # Already done
            current_version = version
    
    sm.update_secret_version_stage(
        SecretId=arn,
        VersionStage='AWSCURRENT',
        MoveToVersionId=token,
        RemoveFromVersionId=current_version
    )

def generate_api_key():
    alphabet = string.ascii_letters + string.digits
    return ''.join(secrets.choice(alphabet) for _ in range(40))
```

### Parameter Store Advanced Patterns

**Parameter hierarchy with encryption:**
```
/myapp/production/
  ├── database/
  │   ├── host        (String)
  │   ├── port        (String)  
  │   └── password    (SecureString, KMS encrypted)
  ├── api/
  │   ├── endpoint    (String)
  │   └── key         (SecureString)
  └── feature_flags/
      ├── new_checkout (String: "true")
      └── max_items    (String: "100")
```

**Parameter policies (Advanced tier only):**
```yaml
# Auto-delete parameter after 30 days
ExpirationPolicy:
  Type: Expiration
  Version: 1.0
  Attributes:
    Timestamp: '2024-12-31T00:00:00.000Z'

# Alert 15 days before expiration
ExpirationNotification:
  Type: ExpirationNotification
  Version: 1.0
  Attributes:
    Before: 15 Days
    Unit: Days

# Alert if parameter hasn't changed in 30 days
NoChangeNotification:
  Type: NoChangeNotification
  Version: 1.0
  Attributes:
    After: 30 Days
    Unit: Days
```

### CloudFormation Dynamic References

```yaml
# Access Parameter Store values in CloudFormation
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: '{{resolve:ssm:/myapp/production/ami-id}}'      # String parameter
      KeyName: '{{resolve:ssm:/myapp/production/key-name}}'
      
  # Specific version of parameter
  MyInstanceV3:
    Properties:
      ImageId: '{{resolve:ssm:/myapp/production/ami-id:3}}'    # Version 3

  # Secrets Manager reference
  MyRDSInstance:
    Type: AWS::RDS::DBInstance
    Properties:
      MasterUsername: '{{resolve:secretsmanager:prod-db-credentials:SecretString:username}}'
      MasterUserPassword: '{{resolve:secretsmanager:prod-db-credentials:SecretString:password}}'
```

### Application Code Patterns

```python
# Python: Get secret from Secrets Manager (with caching)
import boto3
import json
from functools import lru_cache

@lru_cache(maxsize=None)
def get_secret(secret_name):
    """Get and cache a secret from Secrets Manager."""
    sm = boto3.client('secretsmanager')
    response = sm.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Lambda environment variable injection (best practice)
# At function level:
import os
# Get from env var (injected at deploy time from Secrets Manager / Parameter Store)
DB_PASSWORD = os.environ['DB_PASSWORD']
# Lambda env vars don't auto-rotate; use dynamic retrieval for secrets

# Dynamic retrieval at runtime (slower but always fresh)
def get_db_connection():
    secret = get_secret('prod/database/credentials')
    return psycopg2.connect(
        host=secret['host'],
        database=secret['database'],
        user=secret['username'],
        password=secret['password']
    )
```

```python
# Get parameter from Parameter Store with decryption
import boto3

def get_parameter(name, with_decryption=True):
    ssm = boto3.client('ssm')
    response = ssm.get_parameter(
        Name=name,
        WithDecryption=with_decryption
    )
    return response['Parameter']['Value']

# Get multiple parameters efficiently
def get_parameters_by_path(path_prefix):
    ssm = boto3.client('ssm')
    parameters = {}
    
    paginator = ssm.get_paginator('get_parameters_by_path')
    for page in paginator.paginate(
        Path=path_prefix,
        Recursive=True,
        WithDecryption=True
    ):
        for param in page['Parameters']:
            # Strip path prefix from name
            key = param['Name'].replace(path_prefix, '').lstrip('/')
            parameters[key] = param['Value']
    
    return parameters
```

---

## 3. Configuration & Code Examples

### CloudFormation: RDS with Auto-Rotating Secrets

```yaml
# Secret for RDS credentials
RDSSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: prod/rds/master-credentials
    Description: Production RDS master user credentials
    GenerateSecretString:
      SecretStringTemplate: '{"username": "admin"}'
      GenerateStringKey: password
      PasswordLength: 32
      ExcludeCharacters: '"@/\\'

# RDS instance using the secret
ProdRDS:
  Type: AWS::RDS::DBInstance
  Properties:
    DBInstanceIdentifier: production-db
    Engine: mysql
    DBInstanceClass: db.t3.medium
    AllocatedStorage: 100
    MasterUsername: !Sub '{{resolve:secretsmanager:${RDSSecret}:SecretString:username}}'
    MasterUserPassword: !Sub '{{resolve:secretsmanager:${RDSSecret}:SecretString:password}}'

# Attach secret to RDS for auto-rotation
SecretRDSAttachment:
  Type: AWS::SecretsManager::SecretTargetAttachment
  Properties:
    SecretId: !Ref RDSSecret
    TargetId: !Ref ProdRDS
    TargetType: AWS::RDS::DBInstance

# Configure automatic rotation (every 30 days)
SecretRotationSchedule:
  Type: AWS::SecretsManager::RotationSchedule
  DependsOn: SecretRDSAttachment
  Properties:
    SecretId: !Ref RDSSecret
    HostedRotationLambda:
      RotationType: MySQLSingleUser
      RotationLambdaName: SecretsManagerRDSMySQLRotationSingleUser
      VpcSecurityGroupIds: !Ref LambdaSecurityGroup
      VpcSubnetIds: !Join [',', !Ref PrivateSubnets]
    RotationRules:
      AutomaticallyAfterDays: 30
```

---

## 4. DevOps Use Cases

### Use Case: Zero-Secrets-In-Code Pipeline

```
Goal: No credentials ever exist in code, environment variables, or build logs

CodeBuild buildspec.yml:
  env:
    parameter-store:
      DB_HOST: /myapp/production/database/host
      DOCKER_REGISTRY: /myapp/production/ecr/registry
    secrets-manager:
      DB_CREDS: prod/database/credentials   # Full JSON, parsed in code
  
  phases:
    build:
      commands:
        - DB_USER=$(echo $DB_CREDS | jq -r '.username')
        - DB_PASS=$(echo $DB_CREDS | jq -r '.password')

ECS Task:
  Secrets block in task definition:
    - DB_PASSWORD → arn:aws:secretsmanager:...:prod/db/creds:password::

Lambda:
  Environment from SSM Parameter: feature flags
  Runtime retrieval from Secrets Manager: database credentials
```

---

## 5. Integration Points

| Service | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| **RDS** | Auto-rotation built-in | Manual reference only |
| **Lambda** | Runtime retrieval; env var injection | Env var injection via SSM |
| **ECS** | `secrets` in task definition | `environment` from SSM |
| **CodeBuild** | `env.secrets-manager` in buildspec | `env.parameter-store` in buildspec |
| **CloudFormation** | `{{resolve:secretsmanager:...}}` | `{{resolve:ssm:...}}` |
| **KMS** | Always encrypted | SecureString uses KMS |

---

## 6. Exam Traps & Tips

### Trap 1: Secrets Manager Cost
- $0.40 per secret per month + $0.05 per 10,000 API calls
- Parameter Store Standard tier: FREE
- For high-volume apps with many config values: Parameter Store is cheaper
- For credentials needing rotation: Secrets Manager is required

### Trap 2: Rotation Lambda VPC Configuration
- If RDS is in private subnet, rotation Lambda must also be in VPC
- Lambda in VPC needs: subnets + security groups that allow DB port
- Lambda in VPC also needs: NAT Gateway or VPC endpoints for Secrets Manager API

### Trap 3: CloudFormation resolve vs. Runtime
- `{{resolve:ssm:...}}` resolves at DEPLOY time (CloudFormation stack creation/update)
- Application code using boto3 at RUNTIME always gets the latest value
- For secrets that rotate: application code should fetch at runtime, not rely on deploy-time resolution

### Trap 4: Secret Versions
- `AWSCURRENT` = the version returned by default when getting a secret
- `AWSPENDING` = new version during rotation (not yet active)
- `AWSPREVIOUS` = previous version (available briefly after rotation for rollback)
- Applications that cache the secret will temporarily fail during rotation window

---

## 7. Practice Questions

**Q1.** An application experiences brief authentication failures every 30 days. The failures last about 5 minutes and coincide with the RDS password rotation schedule. What is the most likely cause and fix?

A) RDS is restarting during rotation — increase RDS maintenance window  
B) The application caches the database password in memory and continues using the old password (AWSPREVIOUS) while rotation has completed to AWSCURRENT; fix by catching authentication errors and refreshing the secret from Secrets Manager  
C) Rotation should be disabled for production RDS  
D) The rotation Lambda is failing — check CloudWatch Logs

**Answer: B**  
*Explanation:* During rotation, the password changes in RDS and Secrets Manager. Applications that cache the password continue using the old value until they fail. The fix is to handle authentication errors by catching them, clearing the cache, and re-fetching the secret from Secrets Manager. Secrets Manager keeps `AWSPREVIOUS` for a brief period to allow for this transition, but the application must handle the refresh.

---

**Q2.** A CodeBuild project needs to read a database password during the build process. The password is stored in AWS Secrets Manager. What is the most secure approach?

A) Store the password in a CodeBuild environment variable as PLAINTEXT  
B) Use the `secrets-manager` section in buildspec.yml's `env` block with the secret ARN  
C) Store the password in S3 and download it in the build script  
D) Hard-code the password in the buildspec.yml file

**Answer: B**  
*Explanation:* CodeBuild's buildspec.yml `env.secrets-manager` section allows specifying Secrets Manager ARNs. CodeBuild retrieves the secret at build start and injects it as environment variables. These values are masked in build logs (shown as `****`). This is the recommended pattern — never PLAINTEXT for sensitive values, never S3 (no masking), never hard-coded.

---

**Q3.** An application running in ECS Fargate needs to access a database password that rotates automatically every 30 days. The task definition is deployed and stable. What is the best way to ensure the application always uses the current password?

A) Redeploy the ECS task definition every 30 days with the new password  
B) Reference the Secrets Manager secret ARN in the task definition's `secrets` block; ECS injects the current version (`AWSCURRENT`) at task startup, and tasks restart periodically via rolling updates  
C) Store the password in an environment variable in the task definition  
D) Have the application fetch the password from Secrets Manager on every database connection request

**Answer: D (or B)**  
*Explanation:* Both B and D are valid. D (fetching on each connection) is the most resilient — applications always get AWSCURRENT, but adds latency. B (ECS secrets block) injects AWSCURRENT at task start — but tasks started before rotation still have the old password until restarted. The best practice is D with caching: fetch from Secrets Manager with a short TTL cache (e.g., 5 minutes), and catch authentication errors to refresh.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- **Secrets Manager** = automatic rotation + costs money; **Parameter Store** = no rotation + free/cheap
- Rotation steps: createSecret → setSecret → testSecret → finishSecret
- Applications must handle rotation by catching auth errors and refreshing cached secrets
- Rotation Lambda must be in VPC if target (RDS) is in VPC
- CloudFormation `{{resolve:secretsmanager:...}}` resolves at deploy time (not rotation time)
- ECS `secrets` block injects AWSCURRENT at task launch

### When to Use What

| Situation | Use |
|-----------|-----|
| Database credentials | Secrets Manager (rotation) |
| API keys to external services | Secrets Manager (rotation) |
| Application configuration | Parameter Store (free, hierarchy) |
| Feature flags | Parameter Store (Standard, free) |
| CI/CD pipeline parameters | Parameter Store (buildspec env section) |
| CloudFormation parameter injection | Either (both support `resolve:` syntax) |
