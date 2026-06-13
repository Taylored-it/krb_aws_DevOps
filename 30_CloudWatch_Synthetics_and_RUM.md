# 30 - CloudWatch Synthetics and RUM

## 1. Overview

CloudWatch Synthetics and Real User Monitoring (RUM) provide end-to-end observability from the user's perspective. For DOP-C02, these services are tested in the context of deployment validation, SLA monitoring, and proactive detection of user-facing issues before customers report them.

**Two complementary monitoring approaches:**
- **CloudWatch Synthetics** — Scripted canaries that simulate user traffic 24/7
- **CloudWatch RUM** — Real browser/mobile session data from actual users

---

## 2. Deep Dive

### CloudWatch Synthetics

**Synthetics canaries** are configurable scripts that run on a schedule to monitor endpoints and APIs:

```
How it works:
  Lambda function (your canary script)
    → Runs on schedule (e.g., every 5 minutes)
    → Makes HTTP requests / simulates browser interactions
    → Reports success/failure as CloudWatch metrics
    → Captures screenshots and HAR files on failure
    → Can test APIs, URLs, broken links, multi-step flows
```

**Canary blueprints:**
| Blueprint | Use Case |
|-----------|----------|
| `heartbeat` | Simple URL availability check |
| `api-canary` | REST API endpoint validation |
| `broken-link-checker` | Find broken links on web pages |
| `canary-recorder` | Record user flows via browser plugin |
| `visual-monitoring` | Screenshot comparison (detect UI changes) |
| `syn-nodejs-puppeteer-*` | Custom Puppeteer scripts |

**Canary metrics published:**
```
Namespace: CloudWatchSynthetics
Metrics:
  - SuccessPercent    → percentage of successful runs
  - Duration          → time to complete canary
  - Failed            → count of failed runs
```

**Canary execution environment:**
- Runs in a managed Lambda function with Puppeteer/Node.js or Python runtime
- Artifacts (screenshots, HAR files) stored in S3
- VPC support for testing private endpoints (needs VPC + NAT Gateway)

### Canary Script Examples

```javascript
// Heartbeat monitor: simple URL check
const synthetics = require('Synthetics');
const log = require('SyntheticsLogger');

const config = synthetics.getConfiguration();
config.setConfig({
  screenshotOnStepStart: false,
  screenshotOnStepSuccess: false,
  screenshotOnStepFailure: true    // Only capture on failure
});

const apiCanary = async function() {
  const requestOptionsStep1 = {
    hostname: 'api.example.com',
    method: 'GET',
    path: '/health',
    port: 443,
    protocol: 'https:',
    headers: {
      'User-Agent': 'CloudWatch Synthetics'
    }
  };
  
  await synthetics.executeHttpStep('API Health Check', requestOptionsStep1);
};

exports.handler = async () => {
  return await apiCanary();
};
```

```python
# Python canary: multi-step API flow
from aws_synthetics.selenium import synthetics_webdriver as webdriver
from aws_synthetics.common import synthetics_logger as logger
import json
import urllib.request

def api_flow():
    # Step 1: Authenticate
    auth_url = 'https://api.example.com/auth'
    auth_data = json.dumps({'username': 'test', 'password': 'test'}).encode()
    
    req = urllib.request.Request(
        auth_url,
        data=auth_data,
        headers={'Content-Type': 'application/json'}
    )
    with urllib.request.urlopen(req) as response:
        if response.status != 200:
            raise Exception(f"Auth failed: {response.status}")
        token = json.loads(response.read())['token']
    
    logger.info("Authentication successful")
    
    # Step 2: Call protected endpoint
    api_url = 'https://api.example.com/api/orders'
    req = urllib.request.Request(
        api_url,
        headers={'Authorization': f'Bearer {token}'}
    )
    with urllib.request.urlopen(req) as response:
        if response.status != 200:
            raise Exception(f"API call failed: {response.status}")
    
    logger.info("Protected API accessible")

def handler(event, context):
    return api_flow()
```

### Synthetics Canary in CodeDeploy Deployment

```
Deployment Phase:
  1. Deploy new version (10% traffic)
  2. EventBridge event: deployment started
  3. Trigger validation canary (runs against new version)
  4. Canary SuccessPercent metric
  5. If SuccessPercent < 100% → CloudWatch Alarm → CodeDeploy rollback
```

### CloudWatch RUM (Real User Monitoring)

**RUM collects real user data:**
```
Browser/mobile app
  → RUM JavaScript snippet (added to web pages)
  → Collects: page load times, JS errors, Core Web Vitals
  → Sends to CloudWatch RUM AppMonitor
  → Data available in CloudWatch metrics and RUM console
```

**RUM AppMonitor captures:**
- Page load time and TTFB (Time To First Byte)
- Core Web Vitals: LCP, FID, CLS
- JavaScript errors and stack traces
- HTTP request errors and latency
- User navigation flows
- User agent / browser / OS distribution

**Sampling:** RUM samples requests by default (configurable 0-1 = 0% to 100%)

```javascript
// Add to your web app HTML
<script>
  (function(n,i,v,r,s,c,x,z){x=window.AwsRumClient={q:[],n:n,i:i,v:v,r:r,c:c};
  window[n]=function(c,p){x.q.push({c:c,p:p});};
  z=document.createElement('script');z.async=true;
  z.src=s;document.head.insertBefore(z,document.head.getElementsByTagName('script')[0]);
  })('cwr','APP_MONITOR_ID','1.0.0','us-east-1',
  'https://client.rum.us-east-1.amazonaws.com/1.12.0/cwr.js',
  {
    sessionSampleRate: 0.1,           // 10% sampling
    endpoint: 'https://dataplane.rum.us-east-1.amazonaws.com',
    telemetries: ['performance', 'errors', 'http'],
    allowCookies: true,
    enableXRay: true                  // Correlate with X-Ray traces
  });
</script>
```

---

## 3. Configuration & Code Examples

### CloudFormation: Synthetics Canary

```yaml
CanaryArtifactBucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketName: !Sub 'synthetics-artifacts-${AWS::AccountId}'
    LifecycleConfiguration:
      Rules:
        - Id: DeleteOldArtifacts
          Status: Enabled
          ExpirationInDays: 30

CanaryExecutionRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
    ManagedPolicyArns:
      - arn:aws:iam::aws:policy/CloudWatchSyntheticsFullAccess
    Policies:
      - PolicyName: CanaryS3Access
        PolicyDocument:
          Statement:
            - Effect: Allow
              Action:
                - s3:PutObject
                - s3:GetObject
              Resource: !Sub '${CanaryArtifactBucket.Arn}/*'
            - Effect: Allow
              Action: cloudwatch:PutMetricData
              Resource: '*'

APIHealthCanary:
  Type: AWS::Synthetics::Canary
  Properties:
    Name: api-health-canary
    ArtifactS3Location: !Sub 's3://${CanaryArtifactBucket}/canary-artifacts/'
    ExecutionRoleArn: !GetAtt CanaryExecutionRole.Arn
    Schedule:
      Expression: rate(5 minutes)    # Run every 5 minutes
      DurationInSeconds: 0           # Run indefinitely
    StartCanaryAfterCreation: true
    RuntimeVersion: syn-nodejs-puppeteer-7.0
    Code:
      Handler: index.handler
      Script: |
        const synthetics = require('Synthetics');
        exports.handler = async () => {
          const options = {
            hostname: 'api.example.com',
            method: 'GET',
            path: '/health',
            port: 443,
            protocol: 'https:'
          };
          await synthetics.executeHttpStep('API Health', options);
        };
    SuccessRetentionPeriod: 14    # days to keep success run data
    FailureRetentionPeriod: 30    # days to keep failure run data
    Tags:
      - Key: Environment
        Value: production

# Alarm on canary failures
CanaryFailureAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: api-canary-failing
    Namespace: CloudWatchSynthetics
    MetricName: SuccessPercent
    Dimensions:
      - Name: CanaryName
        Value: api-health-canary
    Period: 300
    Statistic: Average
    Threshold: 80         # Alert if < 80% success rate
    ComparisonOperator: LessThanThreshold
    EvaluationPeriods: 2
    AlarmActions:
      - !Ref AlertTopic
```

### Using Canary Alarm in CodeDeploy Rollback

```yaml
# CodeDeploy deployment group that uses canary alarm
DeploymentGroup:
  Type: AWS::CodeDeploy::DeploymentGroup
  Properties:
    ApplicationName: !Ref MyApplication
    DeploymentGroupName: production
    ServiceRoleArn: !GetAtt CodeDeployRole.Arn
    DeploymentConfigName: CodeDeployDefault.ECSCanary10Percent5Minutes
    AlarmConfiguration:
      Enabled: true
      Alarms:
        - Name: !Ref CanaryFailureAlarm    # Synthetics canary alarm
        - Name: !Ref APIErrorAlarm         # Business error alarm
    AutoRollbackConfiguration:
      Enabled: true
      Events:
        - DEPLOYMENT_FAILURE
        - DEPLOYMENT_STOP_ON_ALARM
```

### CloudWatch RUM AppMonitor

```yaml
RumAppMonitor:
  Type: AWS::RUM::AppMonitor
  Properties:
    Name: my-web-app-monitor
    Domain: app.example.com
    CwLogEnabled: true    # Enable CloudWatch Logs for RUM data
    AppMonitorConfiguration:
      SessionSampleRate: 0.1              # 10% of sessions
      EnableXRay: true
      Telemetries:
        - errors
        - performance
        - http
      AllowCookies: true
      IncludedPages:
        - 'https://app.example.com/*'
      ExcludedPages:
        - 'https://app.example.com/admin/*'
      FavoritePages:
        - 'https://app.example.com/checkout'  # Key user flow
```

---

## 4. DevOps Use Cases

### Use Case 1: Deployment Validation with Synthetics

```
Pipeline Stage: Validate Deployment
  ↓
Deploy new version to 10% of traffic (Canary)
  ↓
EventBridge: DeploymentStarted event
  ↓
Lambda: Start synthetics canary (or canary already running)
  ↓
Wait 5 minutes: canary runs multiple times against all endpoints
  ↓
Check CanaryFailureAlarm state:
  - OK → proceed to 100% traffic
  - ALARM → trigger CodeDeploy rollback
  ↓
Pipeline: SUCCEEDED or FAILED
```

### Use Case 2: SLA Monitoring and Alerting

```
Continuous Canaries (every 1 minute):
  - Homepage availability
  - Login flow
  - Core API endpoints
  - Checkout flow
  
CloudWatch Dashboard:
  - SuccessPercent over time
  - Duration percentiles
  - Geographic availability (multi-region canaries)

SLA tracking:
  - Availability = (successful_runs / total_runs) × 100
  - Target: 99.9% = max 43 minutes downtime/month
  - Alarm if 30-day rolling average drops below 99.9%
```

### Use Case 3: RUM + Synthetics Correlation

```
Synthetics reports: API /checkout returns 200 OK (synthetic tests pass)
RUM reports: Real users see 15% JavaScript error rate on checkout page

→ Synthetic test missing a browser-side rendering issue
→ RUM catches what synthetics cannot (client-side errors)

Combined monitoring:
  - Synthetics: server/API health
  - RUM: frontend/browser experience
  Together: full-stack observability
```

---

## 5. Integration Points

| Service | Integration |
|---------|-------------|
| **CodeDeploy** | Canary alarm triggers automatic rollback |
| **CloudWatch Alarms** | SuccessPercent alarm for availability monitoring |
| **Lambda** | Canary scripts run as Lambda functions |
| **S3** | Canary artifacts (screenshots, HAR files) stored in S3 |
| **X-Ray** | RUM traces correlate with backend X-Ray traces |
| **VPC** | Private endpoint testing via VPC-attached canaries |
| **Route 53** | Multi-region canaries detect DNS routing issues |

---

## 6. Exam Traps & Tips

### Trap 1: Canary vs. Standard Health Checks
- ALB health checks test from within AWS infrastructure
- Synthetics canaries test from external perspective (simulates real user)
- Synthetics catches issues like SSL cert errors, DNS failures, WAF blocks

### Trap 2: Canary VPC Configuration
- To test private endpoints, canary needs VPC + security groups + subnets
- Canary in VPC needs NAT Gateway for internet access (to send metrics to CloudWatch)
- Without NAT, canary can reach private resources but can't report back

### Trap 3: RUM vs. Synthetics
- **RUM** = real user data; requires JS snippet in application code
- **Synthetics** = scripted tests; runs on schedule regardless of real traffic
- Use BOTH: synthetics for 24/7 baseline, RUM for real user experience data

### Trap 4: Canary Script Location
- Script can be inline in CloudFormation OR in S3 (for complex scripts)
- S3 location: `s3://bucket/canary-code.zip` with handler defined separately
- For CDK/CloudFormation inline, use the `Script` property with simple scripts

### Trap 5: SuccessPercent Threshold
- `SuccessPercent < 100` alarm = very sensitive (one failure in 5 minutes = alarm)
- Better: `SuccessPercent < 80` with `EvaluationPeriods: 2` = two consecutive 5-minute windows below 80%
- Tune based on acceptable flakiness vs. detection speed tradeoff

---

## 7. Practice Questions

**Q1.** A team uses CodeDeploy to deploy a Lambda function with a canary strategy. They want to automatically roll back if the deployment causes the checkout API to fail. What is the MOST efficient way to implement this validation?

A) Monitor Lambda error logs manually during the canary period  
B) Create a CloudWatch Synthetics canary testing the checkout API, create a CloudWatch Alarm on SuccessPercent, associate the alarm with the CodeDeploy deployment group's AlarmConfiguration  
C) Create a Lambda pre-traffic hook that runs a single API test  
D) Set up a CloudWatch Logs subscription filter to count errors and trigger rollback

**Answer: B**  
*Explanation:* CloudWatch Synthetics canaries run on a schedule (e.g., every minute) continuously testing the API. The `SuccessPercent` CloudWatch Alarm fires when the canary starts failing. Associating this alarm with CodeDeploy's `AlarmConfiguration` and setting `DEPLOYMENT_STOP_ON_ALARM` in AutoRollbackConfiguration triggers automatic rollback. This is more robust than a single pre-traffic hook (which runs once) or manual log monitoring.

---

**Q2.** A company's synthetic canary starts failing after a deployment, but the ALB health checks show all targets are healthy. What is the most likely cause?

A) The canary script has a bug  
B) The ALB health check endpoint (/health) is different from the business endpoint the canary tests  
C) CloudWatch Synthetics is incompatible with this deployment type  
D) The canary needs a VPC configuration

**Answer: B**  
*Explanation:* ALB health checks test a specific path (like `/health`) that may always return 200 even when business logic is broken. Synthetics canaries test actual business flows (like `/checkout` or `/api/orders`). This is exactly the value of synthetics — they catch application-level failures that simple health checks miss.

---

**Q3.** A development team wants to understand why their web application's checkout conversion rate dropped after a recent deployment, even though all server-side metrics look healthy. Which CloudWatch service provides this insight?

A) CloudWatch Synthetics — run checkout flow canary scripts  
B) CloudWatch RUM — analyze real user session data including JavaScript errors and page performance  
C) CloudWatch Logs Insights — query application logs for checkout errors  
D) AWS X-Ray — trace requests through the checkout flow

**Answer: B**  
*Explanation:* CloudWatch RUM captures real user browser session data including JavaScript errors, page load performance, and user navigation. A dropped conversion rate with healthy server metrics often indicates client-side issues (JS errors, slow rendering, UI bugs) that only appear in real browsers. RUM would show the JS error rate and affected pages during checkout.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- Synthetics canaries = **scripted proactive tests** on a schedule
- RUM = **real user session data** from actual browsers
- Canary metrics in `CloudWatchSynthetics` namespace: `SuccessPercent`, `Duration`
- Canary in VPC = needs NAT Gateway for CloudWatch metric reporting
- Use canary alarms with CodeDeploy for **deployment validation and rollback**
- RUM requires JavaScript snippet embedded in application
- Synthetics catches: DNS failures, SSL errors, endpoint unavailability, API failures
- RUM catches: JavaScript errors, poor Core Web Vitals, client-side rendering issues

### Deployment Validation Flow

```
Deploy → Canary runs → SuccessPercent alarm
                          ↓
                    ALARM → rollback
                    OK → proceed to full deployment
```
