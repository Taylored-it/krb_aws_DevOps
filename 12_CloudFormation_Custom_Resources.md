# 12 - CloudFormation Custom Resources

## 1. Overview

CloudFormation **Custom Resources** allow you to write custom provisioning logic that runs during CloudFormation stack create, update, and delete operations. They enable CloudFormation to manage resources or perform actions that aren't natively supported by CloudFormation.

**Use cases for Custom Resources:**
- Provision resources CloudFormation doesn't natively support
- Execute arbitrary code during stack operations (lookups, data transformation)
- Perform external API calls (third-party services)
- Retrieve dynamic values (latest AMI ID, account metadata)
- Clean up S3 buckets before stack deletion (S3 can't be deleted with objects)
- Register things in external registries (DNS, service discovery)

---

## 2. Deep Dive

### How Custom Resources Work

```
CloudFormation Stack Operation
        |
        | 1. Calls custom resource
        v
Custom Resource (Lambda or SNS-backed)
        |
        | 2. Runs custom logic
        | 3. Calls cfn-response or sends to ResponseURL
        v
CloudFormation receives response
        |
        | 4. Stack continues (or fails if response = FAILED)
        v
Stack Complete
```

### Request/Response Flow

**CloudFormation sends to Lambda (event):**
```json
{
  "RequestType": "Create",          // Create | Update | Delete
  "ResponseURL": "https://s3-presigned-url...",  // Where to send response
  "StackId": "arn:aws:cloudformation:...",
  "RequestId": "unique-id",
  "ResourceType": "Custom::MyResource",
  "LogicalResourceId": "MyCustomResource",
  "ResourceProperties": {           // Properties from CloudFormation template
    "BucketName": "my-bucket",
    "Environment": "prod"
  },
  "OldResourceProperties": {        // Only for Update requests
    "BucketName": "old-bucket-name"
  }
}
```

**Lambda must respond to the ResponseURL (S3 presigned URL):**
```json
{
  "Status": "SUCCESS",              // SUCCESS | FAILED
  "Reason": "Optional error message",
  "PhysicalResourceId": "my-custom-resource-id",  // MUST be set
  "StackId": "arn:aws:cloudformation:...",
  "RequestId": "unique-id",
  "LogicalResourceId": "MyCustomResource",
  "NoEcho": false,                  // true = mask outputs in console
  "Data": {                         // Custom output data (can be referenced with GetAtt)
    "OutputKey1": "OutputValue1",
    "Arn": "arn:aws:..."
  }
}
```

> **Critical exam trap:** If the Lambda function **does NOT respond** to the `ResponseURL`, CloudFormation **waits the entire stack timeout** (default 1 hour) then marks the stack as failed. Always ensure your Lambda sends a response, especially in error handling!

### Lambda-Backed Custom Resources

```python
import json
import boto3
import cfnresponse  # Available in the Lambda runtime

def handler(event, context):
    # Always respond to CloudFormation
    try:
        request_type = event['RequestType']
        props = event.get('ResourceProperties', {})
        
        if request_type == 'Create':
            result = create_resource(props)
            cfnresponse.send(event, context, cfnresponse.SUCCESS, 
                           {'ResourceArn': result}, 
                           physicalResourceId=result)
        
        elif request_type == 'Update':
            old_props = event.get('OldResourceProperties', {})
            result = update_resource(props, old_props)
            cfnresponse.send(event, context, cfnresponse.SUCCESS, 
                           {'ResourceArn': result})
        
        elif request_type == 'Delete':
            delete_resource(event['PhysicalResourceId'])
            cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
    
    except Exception as e:
        print(f"Error: {str(e)}")
        cfnresponse.send(event, context, cfnresponse.FAILED, 
                        {'Error': str(e)})
```

### SNS-Backed Custom Resources

Instead of Lambda, you can back a custom resource with SNS. An SNS subscription then handles the notification (EC2, on-premise systems, external services).

```yaml
# Custom resource backed by SNS
MyCustomResource:
  Type: Custom::MyProvisioningStep
  Properties:
    ServiceToken: !Ref MySNSTopic  # SNS ARN instead of Lambda ARN
    # Properties passed to the subscriber
    Configuration: "my-config-value"
```

**Less common in practice; Lambda-backed is the standard approach.**

### Using Custom Resources in Templates

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  # Lambda function that backs the custom resource
  CustomResourceLambda:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: custom-resource-handler
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Timeout: 300
      Code:
        ZipFile: |
          import json
          import cfnresponse
          import boto3
          
          def handler(event, context):
              try:
                  # Your custom logic here
                  if event['RequestType'] == 'Delete':
                      cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
                      return
                  
                  # Example: Get latest AMI ID
                  ec2 = boto3.client('ec2')
                  response = ec2.describe_images(
                      Owners=['amazon'],
                      Filters=[
                          {'Name': 'name', 'Values': ['amzn2-ami-hvm-*-x86_64-gp2']},
                          {'Name': 'state', 'Values': ['available']}
                      ]
                  )
                  # Sort by creation date, get latest
                  images = sorted(response['Images'], key=lambda x: x['CreationDate'], reverse=True)
                  latest_ami = images[0]['ImageId']
                  
                  cfnresponse.send(event, context, cfnresponse.SUCCESS,
                                  {'AmiId': latest_ami},
                                  physicalResourceId='latest-ami-lookup')
              except Exception as e:
                  cfnresponse.send(event, context, cfnresponse.FAILED, {'Error': str(e)})

  # Custom resource using the Lambda
  LatestAMILookup:
    Type: Custom::LatestAMI
    Properties:
      ServiceToken: !GetAtt CustomResourceLambda.Arn
      # Additional properties passed to Lambda event
      Region: !Ref AWS::Region

  # Use the custom resource output
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !GetAtt LatestAMILookup.AmiId  # Custom output from Lambda Data{}
      InstanceType: t3.micro
```

### Common Custom Resource Patterns

#### Pattern 1: S3 Bucket Emptying on Delete

```python
import boto3
import cfnresponse

def handler(event, context):
    s3 = boto3.resource('s3')
    bucket_name = event['ResourceProperties']['BucketName']
    
    try:
        if event['RequestType'] == 'Delete':
            # Empty the bucket before CloudFormation can delete it
            bucket = s3.Bucket(bucket_name)
            bucket.object_versions.delete()
            bucket.objects.all().delete()
            cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
        else:
            # For Create/Update, nothing to do
            cfnresponse.send(event, context, cfnresponse.SUCCESS, {},
                           physicalResourceId=bucket_name)
    except Exception as e:
        cfnresponse.send(event, context, cfnresponse.FAILED, {'Error': str(e)})
```

```yaml
# In template
EmptyBucketOnDelete:
  Type: Custom::S3BucketCleaner
  Properties:
    ServiceToken: !GetAtt EmptyBucketLambda.Arn
    BucketName: !Ref MyS3Bucket

MyS3Bucket:
  Type: AWS::S3::Bucket
  DependsOn: EmptyBucketOnDelete  # Wait for emptier to be created first
```

Wait — the DependsOn is actually important here: We need the bucket created BEFORE the emptier. But the emptier only acts on DELETE. The pattern usually looks like:

```yaml
# Correct ordering:
# 1. Bucket created (Create)
# 2. EmptyBucketCustomResource created (Create - does nothing)
# 3. Stack delete: EmptyBucketCustomResource deleted first (Delete - empties bucket)
# 4. Stack delete: Bucket deleted (now empty, so deletion succeeds)

MyS3Bucket:
  Type: AWS::S3::Bucket
  DeletionPolicy: Delete

EmptyBucketOnDelete:
  Type: Custom::S3BucketCleaner
  DependsOn: MyS3Bucket  # Bucket must exist before creating this resource
  Properties:
    ServiceToken: !GetAtt EmptyBucketLambda.Arn
    BucketName: !Ref MyS3Bucket
```

When the stack deletes, CloudFormation deletes resources in reverse dependency order: `EmptyBucketOnDelete` is deleted first (which empties the bucket), then `MyS3Bucket` is deleted (now empty).

#### Pattern 2: Dynamic Parameter Resolution

```python
# Lookup SSM Advanced Parameter (tier that CloudFormation dynamic references don't support)
def handler(event, context):
    if event['RequestType'] == 'Delete':
        cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
        return
    
    ssm = boto3.client('ssm')
    param_name = event['ResourceProperties']['ParameterName']
    response = ssm.get_parameter(Name=param_name, WithDecryption=True)
    
    cfnresponse.send(event, context, cfnresponse.SUCCESS,
                    {'Value': response['Parameter']['Value']},
                    physicalResourceId=param_name)
```

#### Pattern 3: CloudFormation Registry Resource Types

For complex resources, you can publish custom resource types to the CloudFormation Registry:
- Written in Python, Java, Go, TypeScript
- Registered via CloudFormation CLI (`cfn submit`)
- Then used like native CloudFormation resources

---

## 3. Configuration & Code Examples

### Complete Custom Resource: Generate Self-Signed Certificate

```python
import json
import boto3
import cfnresponse
from OpenSSL import crypto

def handler(event, context):
    try:
        if event['RequestType'] == 'Delete':
            # Delete the stored certificate from Secrets Manager
            secret_arn = event.get('PhysicalResourceId')
            if secret_arn and secret_arn.startswith('arn:'):
                sm = boto3.client('secretsmanager')
                sm.delete_secret(SecretId=secret_arn, ForceDeleteWithoutRecovery=True)
            cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
            return
        
        props = event['ResourceProperties']
        common_name = props.get('CommonName', 'example.com')
        days_valid = int(props.get('DaysValid', 365))
        
        # Generate key pair
        key = crypto.PKey()
        key.generate_key(crypto.TYPE_RSA, 2048)
        
        # Generate certificate
        cert = crypto.X509()
        cert.get_subject().C = "US"
        cert.get_subject().CN = common_name
        cert.set_serial_number(1000)
        cert.gmtime_adj_notBefore(0)
        cert.gmtime_adj_notAfter(days_valid * 24 * 60 * 60)
        cert.set_issuer(cert.get_subject())
        cert.set_pubkey(key)
        cert.sign(key, 'sha256')
        
        cert_pem = crypto.dump_certificate(crypto.FILETYPE_PEM, cert).decode('utf-8')
        key_pem = crypto.dump_privatekey(crypto.FILETYPE_PEM, key).decode('utf-8')
        
        # Store in Secrets Manager
        sm = boto3.client('secretsmanager')
        secret = sm.create_secret(
            Name=f"ssl-cert-{common_name}",
            SecretString=json.dumps({'certificate': cert_pem, 'private_key': key_pem})
        )
        
        cfnresponse.send(event, context, cfnresponse.SUCCESS,
                        {'SecretArn': secret['ARN'], 'Certificate': cert_pem},
                        physicalResourceId=secret['ARN'])
    
    except Exception as e:
        cfnresponse.send(event, context, cfnresponse.FAILED, {'Error': str(e)})
```

### CloudFormation Template Using Custom Resource

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CustomResourceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: CustomResourcePolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - ec2:DescribeImages
                  - ssm:GetParameter
                Resource: '*'

  CustomResourceFunction:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt CustomResourceRole.Arn
      Timeout: 60
      Code:
        ZipFile: |
          import cfnresponse, boto3
          def handler(event, context):
              try:
                  ec2 = boto3.client('ec2')
                  filters = [
                      {'Name': 'name', 'Values': ['amzn2-ami-hvm-*-x86_64-gp2']},
                      {'Name': 'state', 'Values': ['available']}
                  ]
                  images = ec2.describe_images(Owners=['amazon'], Filters=filters)['Images']
                  latest = sorted(images, key=lambda x: x['CreationDate'], reverse=True)[0]
                  cfnresponse.send(event, context, cfnresponse.SUCCESS,
                                  {'AmiId': latest['ImageId']},
                                  physicalResourceId='ami-lookup')
              except Exception as e:
                  cfnresponse.send(event, context, cfnresponse.FAILED, {'Error': str(e)})

  LatestAMI:
    Type: Custom::LatestAMILookup
    Properties:
      ServiceToken: !GetAtt CustomResourceFunction.Arn

Outputs:
  LatestAMIId:
    Value: !GetAtt LatestAMI.AmiId
```

---

## 4. DevOps Use Cases

### Use Case 1: Automated ACM Certificate Validation

```
Problem: CloudFormation can request ACM cert but can't validate it (manual DNS step)
Custom Resource:
  - Lambda requests ACM cert
  - Lambda creates Route53 CNAME record for DNS validation
  - Lambda polls until cert is ISSUED
  - Returns certificate ARN to CloudFormation
```

### Use Case 2: Cross-Account Resource Lookup

```
Problem: Need subnet IDs from a shared VPC account, but stacks are in app accounts
Custom Resource:
  - Lambda assumes role in VPC account
  - Queries EC2 for subnet IDs by tag
  - Returns subnet IDs to requesting CloudFormation stack
```

### Use Case 3: Database Schema Migration

```
Problem: Need to run DB migrations when stack is created/updated
Custom Resource:
  - Lambda connects to RDS (via VPC)
  - Runs SQL migration scripts
  - Returns success/failure to CloudFormation
  - On Delete: runs rollback SQL
```

---

## 5. Integration Points

| Service | How Custom Resources Use It |
|---------|---------------------------|
| **Lambda** | Primary compute for custom resource logic |
| **SNS** | Alternative service token (for non-Lambda handlers) |
| **IAM** | Lambda execution role for custom resource permissions |
| **S3** | Pre-signed URL for CloudFormation response |
| **SSM Parameter Store** | Dynamic value lookup |
| **Secrets Manager** | Secret creation, rotation |
| **Route 53** | DNS record creation/deletion |
| **ACM** | Certificate management |
| **Any AWS Service** | Custom resources can call any AWS API |

---

## 6. Exam Traps & Tips

### Trap 1: Must Always Send Response (Most Important!)
- If Lambda fails WITHOUT calling `cfnresponse.send`, CloudFormation hangs
- CloudFormation waits for the entire timeout (1 hour by default) before failing
- ALWAYS wrap your Lambda in try/except and send FAILED response in the except block

### Trap 2: PhysicalResourceId on Updates
- If `PhysicalResourceId` changes between Create and Update responses, CloudFormation treats it as a **Delete + Create**
- The old physical resource ID gets a Delete request
- Keep `PhysicalResourceId` stable across Create/Update unless you want replacement behavior

### Trap 3: Delete Request on Create Failure
- If a CREATE request fails (returns FAILED), CloudFormation sends a DELETE request to the same custom resource to clean up
- Your Delete handler must handle the case where the resource was never fully created

### Trap 4: Custom Resource Timeout
- Lambda has a 15-minute maximum execution time
- If your custom resource takes longer, use a Step Functions-backed approach
- Set `Timeout` appropriately in the Lambda configuration

### Trap 5: NoEcho for Sensitive Outputs
- If your custom resource returns sensitive data, set `NoEcho: true` in the response
- This prevents the data from appearing in CloudFormation events and console

### Trap 6: Custom Resource vs. Dynamic References
- Dynamic references (`{{resolve:ssm:...}}`) are simpler for SSM/Secrets Manager lookups
- Custom resources are needed for more complex logic or unsupported resource types
- Prefer dynamic references when they suffice

---

## 7. Practice Questions

**Q1.** A CloudFormation stack creates an S3 bucket with versioning enabled. When the team tries to delete the stack, it fails with "BucketNotEmpty: The bucket you tried to delete is not empty." What is the BEST solution that allows CloudFormation to manage the entire lifecycle including deletion?

A) Set `DeletionPolicy: Retain` on the bucket so CloudFormation skips deletion  
B) Manually empty the bucket before deleting the stack  
C) Create a Custom Resource backed by a Lambda function that empties the bucket (including all versions) on Delete events, with a DependsOn relationship ensuring it runs before bucket deletion  
D) Use CloudFormation lifecycle hooks to empty the bucket

**Answer: C**  
*Explanation:* A Custom Resource with a Lambda function can empty the bucket (including all versions) when CloudFormation sends a Delete event. By using `DependsOn: MyS3Bucket` on the custom resource, CloudFormation creates the custom resource after the bucket. On deletion, it reverses this order: custom resource deleted first (empties bucket), then bucket deleted (now empty). Option A keeps the bucket but creates orphaned resources.

---

**Q2.** A CloudFormation Custom Resource Lambda function throws an unhandled exception during a Create request. What happens to the CloudFormation stack?

A) CloudFormation immediately marks the stack as ROLLBACK_COMPLETE  
B) CloudFormation waits for the Lambda timeout, then the stack timeout (up to 1 hour), then marks the stack as failed  
C) CloudFormation retries the Lambda function 3 times before failing  
D) CloudFormation skips the custom resource and continues with other resources

**Answer: B**  
*Explanation:* If the Lambda function fails without calling `cfnresponse.send`, CloudFormation doesn't receive a response and waits for the full resource timeout (up to 1 hour) before marking the stack as failed. This is why proper error handling with try/except + `cfnresponse.send(FAILED)` is critical. The Lambda itself has a timeout (configurable up to 15 min), but CloudFormation's wait is independent.

---

**Q3.** A Custom Resource Lambda function handles Create, Update, and Delete operations. During an Update, the Lambda returns a different `PhysicalResourceId` than what was returned during Create. What does CloudFormation do?

A) CloudFormation updates the resource in place with the new ID  
B) CloudFormation sends a Delete request with the old PhysicalResourceId, then uses the new resource  
C) CloudFormation fails the update and rolls back  
D) CloudFormation generates a new PhysicalResourceId automatically

**Answer: B**  
*Explanation:* When the `PhysicalResourceId` changes between Create and Update responses, CloudFormation treats it as a replacement: it sends a Delete request with the old PhysicalResourceId to clean up the old resource, and the new PhysicalResourceId becomes the current resource. This is similar to how CloudFormation handles resource replacements for native types.

---

**Q4.** A team needs CloudFormation to retrieve the ID of the most recent AMI that matches a specific name pattern at stack creation time. CloudFormation doesn't natively support this lookup. What is the recommended approach?

A) Manually look up the AMI ID and hard-code it as a parameter  
B) Use a CloudFormation Custom Resource backed by a Lambda function that calls the EC2 DescribeImages API and returns the latest AMI ID  
C) Use CloudFormation dynamic references to SSM Parameter Store (which stores the latest AMI ID)  
D) Use `Fn::FindInMap` with a static mapping of AMI IDs per region

**Answer: C (or B)**  
*Explanation:* The cleanest solution for latest AMI ID lookups is using AWS-maintained SSM Parameter Store values (e.g., `/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2`). CloudFormation supports `{{resolve:ssm:/aws/service/ami-amazon-linux-latest/...}}` dynamic references. Option B (Custom Resource) also works and is more flexible for custom AMI filters. For standard Amazon Linux AMIs, C (SSM Parameter) is preferred.

---

**Q5.** A Custom Resource needs to send a response to CloudFormation's pre-signed S3 URL. The Lambda function is in a VPC with no internet access and no S3 VPC endpoint. What happens?

A) CloudFormation creates a temporary NAT Gateway for the Lambda response  
B) The Lambda cannot reach the S3 pre-signed URL; CloudFormation hangs waiting for the response  
C) CloudFormation automatically falls back to receiving the response via SQS  
D) The Lambda uses an internal CloudFormation endpoint that doesn't require internet access

**Answer: B**  
*Explanation:* The CloudFormation response URL is a pre-signed S3 URL. If the Lambda is in a VPC without internet access (no NAT Gateway) and without an S3 VPC endpoint, it cannot PUT the response to the URL. CloudFormation will hang waiting for the response until the stack timeout expires. Solution: add a NAT Gateway, or add an S3 VPC endpoint (gateway endpoint, free), or run Lambda outside the VPC.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Custom resources = Lambda (or SNS) + CloudFormation response protocol
- Lambda receives: RequestType (Create/Update/Delete), ResourceProperties, ResponseURL
- Lambda must ALWAYS call cfnresponse.send (SUCCESS or FAILED)
- If Lambda doesn't respond → CloudFormation hangs until timeout (up to 1 hour!)
- Changing PhysicalResourceId on Update = Delete old + Create new (replacement)
- Delete is called when: stack deleted OR custom resource replaced (PhysicalResourceId changed)
- Use `NoEcho: true` for sensitive output data

### Key Custom Resource Use Cases
```
S3 bucket with objects → Custom Resource to empty before deletion
Latest AMI lookup → Custom Resource (or SSM Parameter)
Certificate validation → Custom Resource
Non-AWS resource provisioning → Custom Resource
Database migration → Custom Resource
External API registration → Custom Resource
```

### Decision: Custom Resource vs. Dynamic Reference

| Scenario | Prefer |
|----------|--------|
| Get SSM Parameter value | Dynamic reference `{{resolve:ssm:...}}` |
| Get Secret from Secrets Manager | Dynamic reference `{{resolve:secretsmanager:...}}` |
| Complex lookup with filtering | Custom Resource (Lambda) |
| Non-idempotent operations | Custom Resource (Lambda) |
| Create/manage external resource | Custom Resource (Lambda) |
| Unsupported resource type | Custom Resource or CloudFormation Registry |
