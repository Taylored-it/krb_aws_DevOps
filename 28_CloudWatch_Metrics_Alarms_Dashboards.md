# 28 - CloudWatch Metrics, Alarms, and Dashboards

## 1. Overview

CloudWatch is AWS's primary observability service. For DOP-C02, you need to understand how CloudWatch Metrics, Alarms, and Dashboards form the monitoring backbone of operational systems — and how they integrate with automation, scaling, and incident response.

**Core components:**
- **Metrics** — Time-series data from AWS services and custom sources
- **Alarms** — Threshold-based alerts with actions
- **Dashboards** — Visualization of metrics across accounts and regions
- **Metric Math** — Computed metrics from existing metrics
- **Anomaly Detection** — ML-based dynamic thresholds

---

## 2. Deep Dive

### Metrics Fundamentals

**Metric structure:**
```
Namespace:  AWS/EC2
MetricName: CPUUtilization
Dimensions: {InstanceId: i-1234567890abcdef0}
Statistics: Average, Sum, Min, Max, p99
Periods:    60s (1-minute), 300s (5-minute), etc.
Retention:  
  <60s data: 3 hours
  60s data:  15 days
  300s data: 63 days
  3600s data: 455 days (~15 months)
```

**Standard vs Detailed Monitoring:**
- **Standard**: every 5 minutes (free for EC2)
- **Detailed**: every 1 minute (extra cost for EC2)
- Most other services report at 1-minute by default

> **Exam trap:** EC2 standard monitoring is 5 minutes; to get 1-minute resolution, enable detailed monitoring. High-resolution custom metrics can be 1 second.

### Custom Metrics

**Publishing custom metrics:**
```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Standard resolution (1-minute minimum)
cloudwatch.put_metric_data(
    Namespace='MyApp/API',
    MetricData=[
        {
            'MetricName': 'RequestCount',
            'Value': 150,
            'Unit': 'Count',
            'Dimensions': [
                {'Name': 'Service', 'Value': 'order-service'},
                {'Name': 'Environment', 'Value': 'production'}
            ]
        },
        {
            'MetricName': 'ProcessingTime',
            'Value': 245,
            'Unit': 'Milliseconds',
            'StorageResolution': 1   # 1-second high-resolution
        }
    ]
)
```

**High-Resolution Metrics:**
- `StorageResolution: 1` = 1-second resolution
- `StorageResolution: 60` = 1-minute resolution (default)
- High-resolution alarms can evaluate at 10s or 30s intervals
- Higher cost per metric

### CloudWatch Agent

The CloudWatch agent collects:
- **Memory utilization** (not available natively from EC2)
- **Disk usage** (filesystem-level)
- **Network connections**
- **Process metrics**
- **Log files** from any path

```json
// /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
{
  "metrics": {
    "namespace": "CWAgent",
    "metrics_collected": {
      "cpu": {
        "measurement": ["cpu_usage_idle", "cpu_usage_iowait"],
        "metrics_collection_interval": 60,
        "totalcpu": false
      },
      "mem": {
        "measurement": ["mem_used_percent"],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": ["used_percent"],
        "metrics_collection_interval": 60,
        "resources": ["/", "/data"]
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/application/app.log",
            "log_group_name": "/myapp/production/application",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

### CloudWatch Alarms

**Alarm states:**
- **OK** — Metric within threshold
- **ALARM** — Metric breaches threshold
- **INSUFFICIENT_DATA** — Not enough data to evaluate

**Key alarm settings:**
```
Period:               Time window for each data point (60s, 300s, etc.)
EvaluationPeriods:    Number of periods to evaluate
DatapointsToAlarm:    Minimum breaching data points (out of EvaluationPeriods)
Threshold:            Value to compare against
ComparisonOperator:   GreaterThanThreshold, LessThanThreshold, etc.
TreatMissingData:     missing | ignore | breaching | notBreaching
```

**"M out of N" alarms:**
```yaml
EvaluationPeriods: 5      # Evaluate last 5 data points
DatapointsToAlarm: 3      # Alarm if 3 out of 5 breach threshold
# This reduces false alarms from transient spikes
```

### Alarm Actions

```yaml
AlarmActions:
  - !Ref SNSTopic                         # Notify operations team
  - !Sub 'arn:aws:automate:${AWS::Region}:ec2:stop'     # Stop EC2
  - !Sub 'arn:aws:automate:${AWS::Region}:ec2:reboot'   # Reboot EC2
  - !Sub 'arn:aws:automate:${AWS::Region}:ec2:terminate' # Terminate EC2
  - !Sub 'arn:aws:automate:${AWS::Region}:ec2:recover'  # Recover EC2 (same host)
  # Also: ASG scaling policies, Systems Manager OpsCenter, Lambda via SNS

OKActions:
  - !Ref SNSTopic   # Notify when alarm recovers

InsufficientDataActions:
  - !Ref SNSTopic   # Notify on data gap
```

### Composite Alarms

Composite alarms combine multiple alarms with AND/OR logic:

```yaml
# Alarm fires only when BOTH CPU and Memory are high
AppHealthAlarm:
  Type: AWS::CloudWatch::CompositeAlarm
  Properties:
    AlarmName: high-resource-utilization
    AlarmRule: !Sub |
      ALARM("${CPUAlarm}") AND ALARM("${MemoryAlarm}")
    AlarmActions:
      - !Ref SNSTopic

# More complex: CPU high AND (Memory high OR Disk high)
ComplexAlarm:
  Type: AWS::CloudWatch::CompositeAlarm
  Properties:
    AlarmRule: !Sub |
      ALARM("${CPUAlarm}") AND (ALARM("${MemoryAlarm}") OR ALARM("${DiskAlarm}"))
```

> **Exam tip:** Composite alarms reduce alarm noise — only fire when multiple conditions are simultaneously true. Useful to avoid paging at 3am for transient spikes.

### Metric Math

```yaml
# Calculate error rate from error count and total requests
ErrorRateAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    Metrics:
      - Id: errors
        MetricStat:
          Metric:
            Namespace: AWS/Lambda
            MetricName: Errors
            Dimensions:
              - Name: FunctionName
                Value: !Ref MyFunction
          Period: 60
          Stat: Sum
      - Id: invocations
        MetricStat:
          Metric:
            Namespace: AWS/Lambda
            MetricName: Invocations
            Dimensions:
              - Name: FunctionName
                Value: !Ref MyFunction
          Period: 60
          Stat: Sum
      - Id: error_rate
        Expression: errors/invocations * 100
        Label: ErrorRatePercent
    ComparisonOperator: GreaterThanThreshold
    Threshold: 5
    EvaluationPeriods: 3
    DatapointsToAlarm: 2
    TreatMissingData: notBreaching
```

### Anomaly Detection

```yaml
AnomalyAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: request-count-anomaly
    Metrics:
      - Id: m1
        MetricStat:
          Metric:
            Namespace: AWS/Lambda
            MetricName: Invocations
          Period: 300
          Stat: Sum
      - Id: ad1
        Expression: ANOMALY_DETECTION_BAND(m1, 2)  # 2 standard deviations
    ComparisonOperator: GreaterThanUpperThreshold
    ThresholdMetricId: ad1
    EvaluationPeriods: 2
```

---

## 3. Configuration & Code Examples

### CloudFormation: Complete Alarm Setup

```yaml
# Full monitoring stack for a web application
Parameters:
  EnvironmentName:
    Type: String

Resources:
  # SNS topic for alerts
  AlertTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Sub '${EnvironmentName}-alerts'
      Subscription:
        - Protocol: email
          Endpoint: ops@company.com

  # ALB 5xx error rate alarm
  ALBErrorRateAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub '${EnvironmentName}-alb-5xx-high'
      AlarmDescription: ALB 5xx error rate exceeds 5%
      Metrics:
        - Id: errors
          MetricStat:
            Metric:
              Namespace: AWS/ApplicationELB
              MetricName: HTTPCode_ELB_5XX_Count
              Dimensions:
                - Name: LoadBalancer
                  Value: !GetAtt ApplicationLoadBalancer.LoadBalancerFullName
            Period: 300
            Stat: Sum
        - Id: total
          MetricStat:
            Metric:
              Namespace: AWS/ApplicationELB
              MetricName: RequestCount
              Dimensions:
                - Name: LoadBalancer
                  Value: !GetAtt ApplicationLoadBalancer.LoadBalancerFullName
            Period: 300
            Stat: Sum
        - Id: error_rate
          Expression: (errors / total) * 100
          Label: ErrorRatePercent
      ComparisonOperator: GreaterThanThreshold
      Threshold: 5
      EvaluationPeriods: 3
      DatapointsToAlarm: 2
      TreatMissingData: notBreaching
      AlarmActions:
        - !Ref AlertTopic

  # Lambda duration p99 alarm
  LambdaDurationAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub '${EnvironmentName}-lambda-slow'
      MetricName: Duration
      Namespace: AWS/Lambda
      ExtendedStatistic: p99
      Period: 60
      EvaluationPeriods: 5
      DatapointsToAlarm: 3
      Threshold: 5000  # 5 seconds
      ComparisonOperator: GreaterThanThreshold
      AlarmActions:
        - !Ref AlertTopic

  # Composite alarm: alert only when BOTH errors AND latency are bad
  OverallHealthAlarm:
    Type: AWS::CloudWatch::CompositeAlarm
    Properties:
      AlarmName: !Sub '${EnvironmentName}-overall-health'
      AlarmRule: !Sub |
        ALARM("${ALBErrorRateAlarm}") AND ALARM("${LambdaDurationAlarm}")
      AlarmActions:
        - !Ref AlertTopic
```

### CloudWatch Dashboard

```yaml
OperationsDashboard:
  Type: AWS::CloudWatch::Dashboard
  Properties:
    DashboardName: !Sub '${EnvironmentName}-ops'
    DashboardBody: !Sub |
      {
        "widgets": [
          {
            "type": "metric",
            "x": 0, "y": 0, "width": 12, "height": 6,
            "properties": {
              "title": "ALB Request Volume and Errors",
              "metrics": [
                ["AWS/ApplicationELB", "RequestCount", "LoadBalancer", "${ApplicationLoadBalancer.LoadBalancerFullName}", {"label": "Total Requests"}],
                ["AWS/ApplicationELB", "HTTPCode_ELB_5XX_Count", "LoadBalancer", "${ApplicationLoadBalancer.LoadBalancerFullName}", {"label": "5xx Errors", "color": "#d62728"}]
              ],
              "period": 300,
              "stat": "Sum",
              "view": "timeSeries"
            }
          },
          {
            "type": "alarm",
            "x": 0, "y": 6, "width": 12, "height": 3,
            "properties": {
              "title": "Alarm Status",
              "alarms": [
                "${ALBErrorRateAlarm.AlarmArn}",
                "${LambdaDurationAlarm.AlarmArn}",
                "${OverallHealthAlarm.AlarmArn}"
              ]
            }
          }
        ]
      }
```

### CloudWatch Agent via SSM Parameter Store

```python
# Deploy CW agent config via Systems Manager
import boto3
import json

ssm = boto3.client('ssm')

agent_config = {
    "metrics": {
        "namespace": "CWAgent",
        "metrics_collected": {
            "mem": {"measurement": ["mem_used_percent"]},
            "disk": {
                "measurement": ["used_percent"],
                "resources": ["/"]
            }
        }
    }
}

# Store config in Parameter Store
ssm.put_parameter(
    Name='/cloudwatch-agent/config/production',
    Value=json.dumps(agent_config),
    Type='String',
    Overwrite=True
)

# Run command to install and configure agent on all instances
ssm.send_command(
    Targets=[{'Key': 'tag:Environment', 'Values': ['production']}],
    DocumentName='AWS-ConfigureAWSPackage',
    Parameters={
        'action': ['Install'],
        'name': ['AmazonCloudWatchAgent']
    }
)

# Then configure using SSM Run Command:
ssm.send_command(
    Targets=[{'Key': 'tag:Environment', 'Values': ['production']}],
    DocumentName='AmazonCloudWatch-ManageAgent',
    Parameters={
        'action': ['configure'],
        'mode': ['ec2'],
        'optionalConfigurationSource': ['ssm'],
        'optionalConfigurationLocation': ['/cloudwatch-agent/config/production'],
        'optionalRestart': ['yes']
    }
)
```

---

## 4. DevOps Use Cases

### Use Case 1: Automated Scaling Response

```
CloudWatch Alarm: CPUUtilization > 70% for 5 minutes
  → Alarm action → Auto Scaling Policy
  → Scale out: add 2 instances
  → New instances launch, register with ALB
  → CPU drops below threshold
  → OK action → no scale-in (cooldown period)
  → After cooldown: CPU < 30% for 10 minutes
  → Scale-in alarm → remove 1 instance
```

### Use Case 2: Operational Health Dashboard

```
Cross-account dashboard in Operations account:
  - Pulls metrics from Dev, Staging, Production accounts
  - Shows: Request rates, Error rates, Latency percentiles
  - Alarm widget: Red/Yellow/Green status for each service
  - Auto-refresh every 60 seconds
  - Annotations: deployment markers from CodePipeline
```

### Use Case 3: Cost Anomaly Detection

```
CloudWatch Billing Alarm:
  - Estimated charges > $1000 → alert finance team
  - Combined with AWS Cost Anomaly Detection
  - EventBridge: cost spike event → Lambda → Slack message
  
Custom metric for cost tracking:
  Lambda reports per-tenant API call counts
  CloudWatch Metric Insights query:
    SELECT SUM(APICallCount) FROM MyApp/Billing
    GROUP BY TenantId
    ORDER BY SUM() DESC LIMIT 10
```

---

## 5. Integration Points

| Service | CloudWatch Integration |
|---------|----------------------|
| **EC2** | Built-in metrics (CPU, Network, Disk I/O); CloudWatch Agent for OS metrics |
| **Auto Scaling** | Alarms trigger scaling policies |
| **Lambda** | Invocations, Errors, Duration, Throttles, ConcurrentExecutions |
| **ECS** | Task CPU/Memory reservation and utilization |
| **ALB/NLB** | Request counts, latency, HTTP error rates |
| **RDS/Aurora** | DatabaseConnections, ReadLatency, FreeStorageSpace |
| **API Gateway** | Latency, Count, 4xxError, 5xxError |
| **SNS** | Alarm → SNS → email/Slack/PagerDuty |
| **EventBridge** | Alarm state changes trigger rules (via SNS or directly) |
| **Systems Manager** | OpsCenter automatically creates OpsItems from alarms |

---

## 6. Exam Traps & Tips

### Trap 1: EC2 Memory Not Available by Default
- CloudWatch does NOT collect EC2 memory or disk utilization by default
- Must install and configure CloudWatch Agent for OS-level metrics
- Common scenario question: "How to monitor memory?" → CloudWatch Agent

### Trap 2: Data Retention by Resolution
- 1-second data retained for 3 hours only
- 1-minute data retained for 15 days
- 5-minute data retained for 63 days
- If you need longer retention for 1-minute data, use CloudWatch Metric Streams to S3/Kinesis

### Trap 3: Alarm Evaluation Period
- `EvaluationPeriods: 3, DatapointsToAlarm: 2` = "2 out of 3" evaluation
- More resilient than strict 3-of-3 for transient spikes
- Without `DatapointsToAlarm`, defaults to all EvaluationPeriods must breach

### Trap 4: TreatMissingData Options
- `missing` (default) = ignore missing data points, don't change alarm state
- `breaching` = missing data treated as threshold breach (alarm fires)
- `notBreaching` = missing data treated as OK
- `ignore` = maintain current alarm state

### Trap 5: Composite Alarm vs. Multiple Alarms
- Without composite alarms: each alarm sends its own notification = noise
- Composite alarms: single alert when all conditions are simultaneously true
- Reduces pager fatigue: don't alert on CPU spike alone, only on CPU + memory + latency together

### Trap 6: High-Resolution Alarm Periods
- Standard alarms: 60-second minimum period
- High-resolution alarms: 10s or 30s periods
- Only available for high-resolution metrics (StorageResolution: 1 or 10)

---

## 7. Practice Questions

**Q1.** A DevOps team notices that they receive too many false-positive alarms when CPU spikes briefly during auto-scaling. They want the alarm to only fire when CPU stays above 80% consistently. What configuration reduces false positives?

A) Set `TreatMissingData: breaching`  
B) Set `EvaluationPeriods: 5` and `DatapointsToAlarm: 4` (4 out of 5)  
C) Increase the alarm threshold to 90%  
D) Disable the alarm during scaling events

**Answer: B**  
*Explanation:* Using M-of-N evaluation (DatapointsToAlarm: 4 out of EvaluationPeriods: 5) means 4 consecutive 1-minute periods must breach the threshold before the alarm fires. This eliminates brief spikes while still alerting on sustained high CPU. Setting TreatMissingData: breaching would increase false positives, not reduce them.

---

**Q2.** A Lambda function's memory utilization is close to its configured limit, but CloudWatch does not show any memory metrics for the function. How can the team monitor Lambda memory usage?

A) Enable detailed monitoring on the Lambda function  
B) Lambda automatically publishes memory metrics — check the CWAgent namespace  
C) Use Lambda Insights, which publishes memory utilization to CloudWatch as a custom metric  
D) Memory monitoring for Lambda is not supported

**Answer: C**  
*Explanation:* Lambda Insights is a monitoring feature that collects system-level metrics including memory utilization and publishes them to CloudWatch under the `LambdaInsights` namespace. It requires enabling Lambda Insights extension on the function. Standard Lambda CloudWatch metrics do not include memory utilization.

---

**Q3.** An operations team wants a single dashboard alarm to indicate "application degraded" only when BOTH error rate AND response latency are simultaneously high. Which CloudWatch feature achieves this with minimal notification noise?

A) Two separate CloudWatch alarms with separate SNS notifications  
B) A CloudWatch Composite Alarm combining both alarms with AND logic  
C) A CloudWatch Metric Math alarm that sums both metrics  
D) A scheduled Lambda that polls both alarm states

**Answer: B**  
*Explanation:* CloudWatch Composite Alarms use alarm rule expressions combining other alarms with AND/OR logic. `ALARM("error-rate") AND ALARM("latency")` only fires when both component alarms are simultaneously in ALARM state. This reduces notification noise compared to two separate alarms that would each fire independently.

---

**Q4.** A team wants to monitor memory and disk utilization on their EC2 instances alongside standard CPU and network metrics. Which approach is correct?

A) Enable enhanced EC2 monitoring in the AWS Console  
B) Install and configure the CloudWatch Agent on instances using SSM  
C) Memory and disk are included in EC2 detailed monitoring  
D) Enable CloudWatch Container Insights on the Auto Scaling group

**Answer: B**  
*Explanation:* Memory and disk utilization are OS-level metrics not accessible from the hypervisor. The CloudWatch Agent must be installed on the instance and configured to collect these metrics. SSM can automate installation and configuration at scale using `AmazonCloudWatch-ManageAgent` and `AWS-ConfigureAWSPackage` documents.

---

## 8. Summary / Key Operational Rules

### Must-Remember Facts
- EC2 **memory** and **disk** require CloudWatch Agent — not available by default
- Standard EC2 monitoring = 5 min; Detailed = 1 min; High-resolution custom = 1 sec
- Data retention: 1s = 3 hrs; 1 min = 15 days; 5 min = 63 days; 1 hr = 455 days
- **Composite Alarms** = AND/OR logic across multiple alarms = reduced noise
- **M-of-N evaluation** (`DatapointsToAlarm` < `EvaluationPeriods`) = fewer false positives
- `TreatMissingData: notBreaching` = safest for sparse metrics
- Anomaly Detection uses ML bands — no static threshold needed

### When to Use What

| Need | CloudWatch Feature |
|------|-------------------|
| OS-level metrics (memory, disk) | CloudWatch Agent |
| Combine metrics math | Metric Math expressions |
| Reduce alarm noise | Composite Alarms |
| Dynamic thresholds | Anomaly Detection |
| Fast response (10-30s) | High-resolution metrics + alarms |
| Cross-account visibility | CloudWatch cross-account dashboards |
| Long-term metric storage | Metric Streams → S3 |
