# 59 - Advanced Practice Exam Questions

## 1. Overview

This file contains 30 advanced scenario-based practice questions spanning all DOP-C02 domains. Questions mirror the multi-service, scenario-heavy style of the actual exam. Each question has 4 answer options with detailed explanations covering why each option is correct or incorrect.

**Domain distribution:**
- Domain 1 (SDLC Automation): Questions 1-8
- Domain 2 (Configuration Management/IaC): Questions 9-13
- Domain 3 (Resilient Cloud Solutions): Questions 14-17
- Domain 4 (Monitoring and Logging): Questions 18-22
- Domain 5 (Incident and Event Response): Questions 23-26
- Domain 6 (Security and Compliance): Questions 27-30

---

## 2. Domain 1: SDLC Automation (Questions 1-8)

**Q1.** A company runs a microservices application on ECS Fargate. Each service has its own CodePipeline. The security team requires that no container image with a CRITICAL CVE is ever deployed to production, even if a vulnerability is discovered in an image AFTER it was deployed. What is the most automated approach?

A) Add a Trivy scan step to each CodeBuild build stage; fail the build on CRITICAL CVEs  
B) Enable Inspector Enhanced Scanning on ECR; create an EventBridge rule that triggers a Lambda when Inspector finds a CRITICAL severity finding on an ECR image, which then rolls back the ECS service to the previous task definition  
C) Schedule a weekly Lambda that queries Inspector findings and emails the security team  
D) Enable ECR basic scanning and configure lifecycle policies to delete images with CVEs

**Answer: B**  
*Explanation:* Trivy (A) only catches CVEs at build time. If a new CRITICAL CVE is published after the image was built and deployed, Trivy won't catch it. Inspector Enhanced Scanning continuously re-evaluates ECR images as new CVE databases are published. When a new CRITICAL CVE is found in a deployed image, Inspector generates a finding → EventBridge detects it → Lambda can roll back the ECS service. ECR basic scanning (D) doesn't support continuous re-evaluation and lifecycle policies delete images, not roll back services.

---

**Q2.** A company uses CodePipeline with a GitHub source (via CodeConnections). When a developer pushes a commit, the pipeline should start within 10 seconds. Currently, the pipeline uses `PollForSourceChanges: true`. What is the recommended change?

A) Reduce the polling interval to 30 seconds  
B) Set `PollForSourceChanges: false` and configure an EventBridge rule that triggers on GitHub push events via CodeConnections; route to CodePipeline as target  
C) Use a Lambda function scheduled every 30 seconds to check GitHub and start the pipeline  
D) Enable CodeBuild to poll GitHub instead of CodePipeline

**Answer: B**  
*Explanation:* `PollForSourceChanges: true` polls every minute — too slow. The correct pattern is to disable polling and use EventBridge for event-driven triggering. When CodeConnections detects a GitHub push, it generates an EventBridge event that can immediately trigger the CodePipeline. This provides near-instant pipeline start (< 5 seconds) vs. up to 60 seconds with polling. Lambda polling (C) adds complexity and still has latency. CodeBuild doesn't have a polling capability for source.

---

**Q3.** A Lambda function processes financial transactions. The team needs to deploy a new version that changes the transaction calculation logic. If errors exceed 1% during the rollout, the deployment must automatically revert. Which configuration achieves this with minimal risk?

A) Deploy directly to the Lambda function code; monitor for 24 hours manually  
B) Publish a new Lambda version; update the alias to point to the new version; configure CodeDeploy with `Linear10PercentEvery10Minutes` deployment configuration and a CloudWatch alarm monitoring the function's error rate  
C) Use CodeDeploy `AllAtOnce` configuration with a rollback alarm  
D) Use Lambda environment variables to control which code path runs (blue/green via feature flag)

**Answer: B**  
*Explanation:* Publishing a version and updating the alias via CodeDeploy with Linear10PercentEvery10Minutes gradually shifts traffic in 10% increments every 10 minutes. A CloudWatch alarm on the error rate triggers automatic rollback if errors exceed the threshold during ANY increment — before full traffic is shifted. AllAtOnce (C) shifts all traffic immediately, removing the gradual validation benefit. Environment variables (D) don't provide traffic shifting or automatic rollback.

---

**Q4.** A company's CodeBuild project runs in a VPC private subnet. The build must pull a base Docker image from ECR and upload artifacts to S3. Builds are failing with "network connectivity errors." There is no NAT Gateway. What is the most cost-effective fix?

A) Add a NAT Gateway to the VPC to allow internet access  
B) Make the CodeBuild project run outside the VPC  
C) Create Interface VPC Endpoints for ECR (ecr.api and ecr.dkr) and a Gateway Endpoint for S3; ensure endpoint security group allows HTTPS from CodeBuild subnet  
D) Pull the Docker image from Docker Hub instead of ECR

**Answer: C**  
*Explanation:* CodeBuild in a VPC needs ECR and S3 access without internet. ECR Interface Endpoints (two needed: `ecr.api` for API calls and `ecr.dkr` for Docker layer pulls) allow private access to ECR. S3 Gateway Endpoint (free) allows private S3 access. NAT Gateway (A) works but costs ~$32/month/AZ plus data transfer fees. Running outside VPC (B) may be required to access private resources inside the VPC. Docker Hub (D) requires internet access, which CodeBuild in VPC doesn't have.

---

**Q5.** A company uses AWS CodeArtifact for internal Python packages. A developer runs `pip install my-internal-package` but gets "package not found" even though the package exists in CodeArtifact. What is the most likely cause?

A) The IAM role doesn't have CodeArtifact read permissions  
B) The pip tool is not configured to use the CodeArtifact repository endpoint; authentication token has expired or pip still points to PyPI  
C) The package was not published to CodeArtifact correctly  
D) CodeArtifact doesn't support Python packages

**Answer: B**  
*Explanation:* pip by default uses PyPI. To use CodeArtifact, developers must: (1) get an auth token (`aws codeartifact get-authorization-token`), (2) configure pip to use the CodeArtifact endpoint (`pip config set global.index-url <codeartifact-url>`), or use `aws codeartifact login --tool pip`. Auth tokens expire after 12 hours by default. Even with correct IAM permissions (A), pip won't use CodeArtifact unless configured. CodeArtifact supports Python/pip natively (D is wrong).

---

**Q6.** A team has a CodePipeline that deploys to ECS. The pipeline uses a manual approval stage before production. The approver receives the SNS email but the link in the email returns "Action has already timed out." What is the solution?

A) Increase the SNS notification delivery speed  
B) Increase the manual approval action timeout in CodePipeline (default is 7 days; set to 30 days)  
C) Configure the approval email to be sent to multiple approvers  
D) Use a Lambda function instead of manual approval

**Answer: B**  
*Explanation:* CodePipeline manual approval actions have a configurable timeout (default: 7 days). If the approver waits longer than 7 days, the action times out and the approval link no longer works. The pipeline then fails. The solution is to increase the timeout in the approval action configuration. Sending to multiple approvers (C) doesn't prevent timeout. Replacing with Lambda (D) would change the approval workflow entirely, removing the manual gate.

---

**Q7.** A company runs a blue/green deployment using CodeDeploy for EC2. After the green fleet is deployed and traffic is shifted, the team discovers a critical bug. They need to instantly return all traffic to the blue fleet. What is the fastest approach?

A) Deploy the old application version using CodeDeploy to the green fleet  
B) Stop the CodeDeploy deployment and select "Rollback deployment" in the console, or use CodeDeploy StopDeployment API with `autoRollbackEnabled: true` to re-route traffic to original (blue) fleet  
C) Update the Route 53 record to point to the original load balancer  
D) Terminate the green instances and wait for Auto Scaling to launch new blue instances

**Answer: B**  
*Explanation:* CodeDeploy Blue/Green keeps the original (blue) fleet running during the deployment window (default: 1 hour). Stopping/rolling back the deployment immediately re-routes the ALB listener back to the original target group (blue). This is instant — ALB rule update takes seconds. Deploying old version (A) takes time. Route 53 (C) would work for active-active but isn't typical for CodeDeploy. Terminating green (D) doesn't restore blue traffic.

---

**Q8.** A team wants to run security scans in CodeBuild but does not want to fail the entire pipeline if MEDIUM findings are found — only CRITICAL findings should block deployment. The scan tool (Bandit) exits with code 1 for ANY finding. How should the buildspec be structured?

A) Remove the security scan from the pipeline  
B) Run Bandit with `|| true` to prevent exit code propagation; parse the output JSON separately and use a Python script to check for CRITICAL findings; exit 1 only if CRITICAL found  
C) Set the CodeBuild timeout to 1 second so the scan completes but doesn't block  
D) Use two CodeBuild projects: one for security scans, one for builds, and ignore the security scan project result

**Answer: B**  
*Explanation:* `|| true` prevents the non-zero Bandit exit code from failing the phase immediately. The results are written to a JSON file. A separate Python script then reads the JSON, checks severity levels, and exits 1 ONLY if CRITICAL severity findings are present. MEDIUM findings cause the script to exit 0 (success). This pattern — suppress tool exit code, parse output, gate on severity — is the standard DevSecOps approach for graduated security gates.

---

## 3. Domain 2: Configuration Management (Questions 9-13)

**Q9.** A CloudFormation stack update fails halfway through. The stack goes into UPDATE_ROLLBACK_FAILED state. A DynamoDB table in the stack has a typo in a GSI name. How should this be resolved?

A) Delete the stack and redeploy from scratch  
B) Use CloudFormation "Continue Update Rollback" operation, specifying the DynamoDB resource to skip during rollback; manually fix the GSI outside CloudFormation; then update the template to match  
C) Run `aws cloudformation rollback-stack` with the correct template  
D) Use CloudFormation drift detection to identify and fix the difference

**Answer: B**  
*Explanation:* UPDATE_ROLLBACK_FAILED occurs when rollback itself fails. "Continue Update Rollback" allows specifying resources to skip so the rollback can complete. After rollback completes (with skip), the stack returns to a stable state. The manually created GSI should be imported or brought into CloudFormation sync. Deleting (A) works but loses all data and resources. `rollback-stack` is not a valid CloudFormation command. Drift detection (D) identifies differences but doesn't fix UPDATE_ROLLBACK_FAILED.

---

**Q10.** A security team needs to ensure that all EC2 instances across 80 AWS accounts always have the latest SSM Agent installed. New accounts are added monthly. What is the most automated approach?

A) Create a Step Functions workflow that runs monthly to update SSM Agent on all EC2 instances  
B) Use SSM State Manager with an Association targeting `AWS-UpdateSSMAgent` document, applied at the organization level via SSM Automation; new accounts joining the org automatically get the association  
C) Create a CloudFormation StackSet that deploys a Lambda function to each account to update the SSM Agent  
D) Send monthly reminder emails to each account administrator

**Answer: B**  
*Explanation:* SSM State Manager associations can be created at the AWS Organizations level. The `AWS-UpdateSSMAgent` document updates the SSM Agent on all managed EC2 instances. When applied org-wide, new accounts automatically inherit the association. State Manager runs on the defined schedule (e.g., every 2 weeks) and applies to all in-scope instances. Step Functions (A) would need to be invoked for each account. StackSet Lambda (C) adds unnecessary complexity for what State Manager handles natively.

---

**Q11.** A DevOps team uses AWS CDK to deploy infrastructure. After running `cdk deploy`, the team notices the CloudFormation stack has drifted — someone manually added an S3 bucket policy via the console. How should this be handled?

A) Delete the S3 bucket and let CDK recreate it  
B) Run CloudFormation drift detection; if drifted, import the external change into the CDK/CloudFormation stack using CloudFormation resource import, then update the CDK app to match  
C) Run `cdk deploy` again to overwrite the manual change  
D) Use Config to automatically remediate the drift

**Answer: B**  
*Explanation:* CloudFormation drift detection identifies resources that differ from their expected configuration. If the manually added bucket policy is intentional, it should be incorporated into the CDK code and imported/updated. Running `cdk deploy` again (C) would overwrite the manual change, potentially removing the bucket policy — risky. Config (D) can detect and potentially remediate drift but isn't the standard CDK workflow. The correct approach is to reconcile manual changes by updating the CDK code to match reality, then deploy.

---

**Q12.** A company needs to pass different database connection strings to CloudFormation stacks in different environments (dev/staging/prod). The connection strings are stored in Parameter Store with paths `/myapp/dev/db-url`, `/myapp/staging/db-url`, `/myapp/prod/db-url`. How should CloudFormation reference these without hardcoding values?

A) Use CloudFormation parameters with `Default` values for each environment  
B) Use CloudFormation dynamic references: `{{resolve:ssm:/myapp/prod/db-url}}` in the template, passing the environment-specific path as a CloudFormation parameter  
C) Use Lambda-backed custom resources to fetch Parameter Store values  
D) Create separate CloudFormation templates for each environment

**Answer: B**  
*Explanation:* CloudFormation supports dynamic references: `{{resolve:ssm:/myapp/prod/db-url}}` fetches the value from Parameter Store at stack deploy/update time. For environment-specific paths, pass the environment prefix as a CloudFormation parameter: `{{resolve:ssm:!Sub '/myapp/${Environment}/db-url'}}`. This keeps one template with environment-specific values pulled dynamically. Lambda custom resources (C) work but add complexity for what dynamic references handle natively. Separate templates (D) cause maintenance overhead.

---

**Q13.** A company has 50 CloudFormation stacks, each with a `BucketName` parameter. They need to update the naming convention for all 50 stacks. What is the most efficient approach?

A) Update each stack individually through the console (50 clicks)  
B) Create a CloudFormation StackSet targeting all stacks to deploy the change simultaneously  
C) Use a Python script with boto3 that calls `update_stack` on each stack in parallel, passing the new `BucketName` parameter value, with error handling and progress tracking  
D) Delete all stacks and redeploy with the new naming convention

**Answer: C**  
*Explanation:* StackSets (B) are for deploying the SAME template to multiple accounts/regions — they don't update existing individually-created stacks. A Python script can iterate through all 50 stacks, call `update_stack` with the new parameter value, and track status. This can run stacks in parallel (within service limits) for speed. Deleting (D) causes data loss. Manual console updates (A) are error-prone and time-consuming.

---

## 4. Domain 3: Resilient Cloud Solutions (Questions 14-17)

**Q14.** A company runs a critical application across us-east-1 (primary) and eu-west-1 (secondary). The application uses RDS. The team wants automatic failover to eu-west-1 if the primary region experiences an outage. What configuration enables this?

A) Create an RDS Multi-AZ deployment in us-east-1; Route 53 health check on the primary ALB  
B) Create an RDS Global Database with us-east-1 as primary and eu-west-1 as secondary; Route 53 failover routing policy with health check on primary region endpoint; when health check fails, Route 53 returns eu-west-1 ALB; manually promote the Global Database read replica in eu-west-1  
C) Enable RDS automated backups and restore to eu-west-1 on failure  
D) Use DynamoDB Global Tables instead of RDS for automatic cross-region replication

**Answer: B**  
*Explanation:* RDS Multi-AZ (A) only provides HA within a single region — fails over within us-east-1, not to eu-west-1. RDS Global Database enables cross-region replication with typical replication lag < 1 second. Route 53 failover automatically redirects traffic to eu-west-1. The database promotion must be manual (or automated via EventBridge + Lambda + RDS promote API). Automated backups (C) have RPO of hours (last backup). DynamoDB (D) is a different service — converting from RDS is a major change.

---

**Q15.** An application deployed on ECS Fargate is experiencing intermittent failures where tasks crash and don't restart. The team has enabled ECS service auto-scaling but new tasks take 3 minutes to start. During these 3 minutes, users experience errors. What is the best solution to reduce the error window?

A) Increase ECS task CPU and memory to prevent crashes  
B) Enable ECS Circuit Breaker on the service; configure the ALB health check with a healthy threshold of 2 (instead of default 10) to route traffic away from failing tasks faster; run minimum 2 tasks so failover happens within the healthy task while new task starts  
C) Deploy on EC2 instead of Fargate for faster startup  
D) Add a CloudWatch alarm that triggers a Lambda to manually restart tasks

**Answer: B**  
*Explanation:* The 3-minute window exists because: (1) the unhealthy task stays in the ALB target group until health checks detect it, and (2) the replacement task takes time to start. Reducing the healthy threshold on ALB from default 10 checks to 2 removes the unhealthy task faster. Running minimum 2 tasks means one task can serve traffic while the replacement starts. ECS Circuit Breaker prevents deployment loops but doesn't help runtime crashes. EC2 startup time (C) is actually slower than Fargate for most instances.

---

**Q16.** A company uses Auto Scaling with target tracking to maintain 60% CPU utilization. During a flash sale, CPU spikes to 100% and new instances take 5 minutes to boot. Users experience degraded performance during instance launch. How can this be mitigated?

A) Increase the Auto Scaling maximum capacity  
B) Use Scheduled Scaling to pre-warm instances before the flash sale, combined with predictive scaling based on historical load patterns; set a longer cooldown period  
C) Switch from target tracking to simple scaling with step adjustments  
D) Reduce the health check grace period to allow faster scale-in and scale-out

**Answer: B**  
*Explanation:* Target tracking is correct for general use, but can't pre-warm for a known spike. Scheduled Scaling adds capacity BEFORE the flash sale starts (e.g., 30 minutes before). Predictive Scaling uses ML to forecast and pre-warm based on historical patterns (good for recurring events like daily peaks). Together, instances are warm when the spike hits. Increasing max capacity (A) helps but doesn't fix the 5-minute lag for cold starts. Changing to simple scaling (C) is less intelligent. Shorter health check grace period (D) is unrelated to this problem.

---

**Q17.** A company's application uses SQS to decouple an order processing service from a fulfillment service. The fulfillment service is Lambda. Some orders fail processing and are being lost. How should failed orders be handled?

A) Increase the Lambda function timeout to allow more time for processing  
B) Configure a Dead Letter Queue (DLQ) on the SQS queue with appropriate `maxReceiveCount` (e.g., 3); failed messages after 3 processing attempts go to DLQ; a separate Lambda monitors the DLQ and alerts on failure  
C) Configure the Lambda reserved concurrency to 0 to pause processing during failures  
D) Enable SQS FIFO queue to prevent duplicate processing

**Answer: B**  
*Explanation:* When Lambda fails to process an SQS message, SQS makes the message visible again (after visibility timeout). After `maxReceiveCount` failed attempts, the message moves to the DLQ instead of being deleted. This prevents message loss. A monitoring Lambda on the DLQ can alert the team or trigger manual intervention. Increasing timeout (A) helps if timeout is the issue but doesn't handle business logic failures. Reserved concurrency 0 (C) stops all processing. FIFO (D) prevents duplicates but doesn't handle processing failures.

---

## 5. Domain 4: Monitoring and Logging (Questions 18-22)

**Q18.** A company's microservices application shows high latency, but individual service metrics look normal. Users report slow checkout but can't identify which service is causing the delay. Which AWS service provides the most actionable insight?

A) CloudWatch Logs Insights — query all service logs for slow requests  
B) AWS X-Ray — distributed tracing creates a service map showing latency per service and per segment within each request; the slowest segment can be identified in the trace detail  
C) CloudWatch Synthetics — run a canary against the checkout endpoint and measure response time  
D) VPC Flow Logs — analyze network latency between services

**Answer: B**  
*Explanation:* X-Ray instruments each service to record request timing as "segments" and "subsegments." A single user request creates a trace spanning all services it touches. The service map shows average latency per service, and individual traces reveal exactly which segment (service call, database query, external API) consumed the most time. CloudWatch Logs (A) can find slow individual logs but can't correlate across services. Synthetics (C) tests externally but can't pinpoint the internal bottleneck. Flow Logs (D) are network packets with no application context.

---

**Q19.** A company wants to detect when their API Gateway error rate (5xx responses) exceeds 5% over a 5-minute period. The alarm should evaluate based on the RATIO of 5xx responses to total requests, not absolute count. How should this be configured?

A) Create a CloudWatch Alarm on `5XXError` metric with threshold 5  
B) Create a CloudWatch Metric Math expression: `5XXError / Count * 100`; create an alarm on this metric math result with threshold 5 and period 300 seconds; require 1 evaluation period  
C) Create a Lambda function that queries CloudWatch every 5 minutes and checks the ratio  
D) Enable X-Ray and alert when error rate exceeds 5%

**Answer: B**  
*Explanation:* CloudWatch Metric Math allows calculating derived metrics from existing metrics. `5XXError / Count * 100` computes the error rate percentage. An alarm on this expression with threshold=5 and period=300s triggers when the 5-minute error rate exceeds 5%. This is more meaningful than an absolute count (A) which doesn't account for traffic volume. Lambda (C) works but adds operational overhead for what Metric Math handles natively. X-Ray (D) provides trace data but CloudWatch Alarm is the right alerting mechanism.

---

**Q20.** A compliance requirement states that all CloudWatch Logs must be retained for 7 years. The company has 300 log groups across multiple accounts. New log groups are created weekly as new services deploy. What is the most automated approach to enforce retention?

A) Set retention manually in each log group when it's created  
B) Create a Config custom Lambda rule that evaluates CloudWatch Log Group retention; set auto-remediation with an SSM Automation document that sets retention to 2555 days (7 years); enable the rule across all accounts via StackSets  
C) Create a Lambda triggered by CloudTrail events for `CreateLogGroup`; the Lambda immediately sets retention to 2555 days on the new log group  
D) Create a scheduled Lambda that runs daily and sets retention on all log groups that have "Never expire"

**Answer: C**  
*Explanation:* CloudTrail records `CreateLogGroup` API calls as CloudWatch Events/EventBridge events. A Lambda triggered by this event immediately sets retention on the newly created log group. This is event-driven and handles new log groups automatically without delay. Config (B) is slightly delayed (Config evaluation isn't instant) and requires SSM Automation. Scheduled Lambda (D) has up to 24-hour delay. Manual (A) doesn't scale. Option C provides the fastest and most complete coverage.

---

**Q21.** A security team wants to receive an alert within 5 minutes when anyone disables CloudTrail in any account in the organization. What architecture achieves this?

A) Enable Config rule `cloudtrail-enabled` with notification; check daily  
B) Create a CloudWatch Logs metric filter on the CloudTrail log group matching `StopLogging` events; create a CloudWatch Alarm with 1-minute period; alarm sends to SNS → email  
C) Create an S3 event notification on the CloudTrail bucket that triggers a Lambda to check for StopLogging in the logs  
D) Enable GuardDuty which detects CloudTrail disabled events

**Answer: B**  
*Explanation:* CloudTrail delivers logs to CloudWatch Logs (with latency ~2-5 minutes). A metric filter looking for `StopLogging` events creates a custom metric. A CloudWatch Alarm with 1-period evaluation fires within minutes of the event. Config (A) is typically not real-time (runs every few hours or on change). S3 log analysis (C) has 15-minute latency for log delivery to S3. GuardDuty (D) can detect CloudTrail disabled but generates a finding — you'd still need EventBridge → SNS for notification, and GuardDuty findings are only guaranteed within minutes, not 5 minutes.

---

**Q22.** A company uses CloudWatch Logs Insights to query application logs. Queries on 90 days of logs are taking 45-60 seconds and are expensive. How can query performance be improved while reducing cost?

A) Increase the CloudWatch Logs log group retention  
B) Export historical logs older than 30 days to S3; create an Athena table with partition projection over the S3 data; use Athena for historical queries (< $5/TB scanned) and Logs Insights only for recent 30 days  
C) Create a larger EC2 instance to run the queries  
D) Enable CloudWatch Logs Insights accelerated queries (premium feature)

**Answer: B**  
*Explanation:* CloudWatch Logs Insights charges per GB of data scanned. 90-day queries scan all 90 days = expensive and slow. The pattern: recent logs (30 days) → Logs Insights (fast, acceptable cost); older logs → S3 + Athena (cheaper, partition-optimized). Athena with partition projection by date scans only the relevant S3 partitions, dramatically reducing both cost and query time. Athena charges $5/TB scanned vs. Logs Insights per GB (often more expensive for large volumes). CloudWatch Logs Insights has no "accelerated" premium tier (D is fabricated).

---

## 6. Domain 5: Incident and Event Response (Questions 23-26)

**Q23.** A GuardDuty finding of type `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` indicates an EC2 instance's credentials are being used from an external IP address. What automated response should be triggered?

A) Terminate the EC2 instance immediately  
B) EventBridge rule detects the GuardDuty CRITICAL finding → Lambda: (1) attach an IAM deny-all policy to the instance's IAM role to prevent further API calls, (2) create a snapshot of the instance, (3) isolate the instance in a quarantine security group (deny all ingress/egress), (4) notify security team via SNS  
C) Rotate all IAM access keys in the account  
D) Enable MFA for all IAM users

**Answer: B**  
*Explanation:* This is an active compromise scenario — credentials are being used externally. The response must: (1) STOP the credential misuse (deny-all policy on the role), (2) preserve evidence (snapshot before any changes), (3) contain the threat (quarantine security group), (4) notify security team. Terminating the instance (A) destroys forensic evidence. Rotating all access keys (C) is excessive — the instance ROLE credentials are compromised, not user access keys. Enabling MFA (D) addresses future risk but doesn't stop the current attack.

---

**Q24.** A company's EventBridge rule should trigger a Lambda function when any AWS Config rule becomes non-compliant in any account in the organization. The Config findings are in member accounts. How should this be configured?

A) Create EventBridge rules in each of the 50 member accounts  
B) Enable Config Aggregator in the security account; create an EventBridge rule in the security account targeting the `AWS Config Rules Compliance Change` event type; this rule fires when any aggregated account's rule becomes non-compliant  
C) Create an SNS topic in each account and subscribe the security account Lambda to all of them  
D) Use Security Hub to detect Config non-compliance and route to EventBridge

**Answer: B**  
*Explanation:* Config Aggregator collects compliance data from all organization accounts into a central account (security account). EventBridge in the aggregator account receives Config compliance change events from all aggregated accounts. A single EventBridge rule in the security account can trigger Lambda for any non-compliance event from any member account. Creating rules in 50 accounts (A) is operationally complex. Cross-account SNS subscriptions (C) are complex and not standard practice. Security Hub (D) provides a posture view but EventBridge on Config is the right event-driven approach.

---

**Q25.** An EC2 instance in an Auto Scaling group receives an AWS Health scheduled maintenance event. The maintenance will reboot the instance in 2 hours. How can the application gracefully handle this?

A) Ignore the event; Auto Scaling will handle it automatically  
B) Create an EventBridge rule matching `AWS Health` events with `eventTypeCode: AWS_EC2_PERSISTENT_INSTANCE_RETIREMENT_SCHEDULED`; trigger a Lambda that: (1) detaches the specific instance from the ASG (with `shouldDecrementDesiredCapacity: false`), (2) lets ASG launch a replacement, (3) waits for replacement to be healthy, (4) terminates the old instance before the maintenance window  
C) Create a CloudWatch Alarm on instance status that triggers instance termination  
D) Enable Enhanced Monitoring on the instance to get advance warning

**Answer: B**  
*Explanation:* AWS Health events fire up to 2 weeks before scheduled maintenance. EventBridge can capture these events and trigger automated response. Detaching the instance from ASG while keeping desired capacity forces ASG to launch a new replacement immediately. Once the replacement is healthy (confirmed via waiter or EventBridge instance launch event), the old instance is terminated proactively — before AWS performs the scheduled maintenance. ASG doesn't automatically handle health events (A). CloudWatch alarms on instance status only trigger after the problem occurs (C). Enhanced Monitoring (D) adds more metrics but doesn't help here.

---

**Q26.** A DevOps team uses SSM Automation for remediation workflows. A remediation document runs 20 steps across multiple AWS services. If any step fails, the team needs to know which step failed and roll back changes from successful steps. How should this be designed?

A) Add `onFailure: step: FailureStep` to route to a cleanup step if any step fails  
B) Structure the automation document with `onFailure: Abort` on critical steps to stop immediately; add a separate cleanup step referenced by `onFailure` using `step:cleanup-step` to roll back specific resources; include `aws:executeScript` steps that log detailed status to CloudWatch Logs for investigation  
C) Use Step Functions instead of SSM Automation for complex multi-step workflows with rollback  
D) Manually trigger rollback via CloudWatch Alarms

**Answer: B**  
*Explanation:* SSM Automation's `onFailure` directive supports `step:stepName` to route to a specific cleanup step when a failure occurs. The cleanup step can delete resources created by earlier steps. `aws:executeScript` steps can log to CloudWatch Logs providing a detailed audit trail. Step Functions (C) is also valid and arguably better for complex workflows — but if the question says "uses SSM Automation," stay within that tool. Step Functions provides better visual debugging and built-in error handling patterns (try/catch), so if both are options, Step Functions wins for complex rollbacks.

---

## 7. Domain 6: Security and Compliance (Questions 27-30)

**Q27.** A company has a policy that no S3 bucket in any production account should ever have public access enabled. They want this enforced automatically with immediate remediation. New accounts join production monthly. What combination of services achieves this?

A) S3 Block Public Access at the account level in each production account; manual review monthly  
B) SCP: `Deny s3:PutBucketAcl` and `s3:PutBucketPolicy` if bucket becomes public → PREVENTS; Config rule `s3-bucket-public-access-prohibited` with auto-remediation using SSM Automation document `AWS-DisableS3BucketPublicReadWrite` → DETECTS and REMEDIATES; Firewall Manager S3 policy with `RemediationEnabled: true` → APPLIES to new accounts automatically  
C) Enable Macie in all accounts to detect public S3 buckets; notify security team  
D) Create a Lambda triggered by S3 events that checks and fixes public access settings

**Answer: B**  
*Explanation:* Defense-in-depth approach: (1) SCP prevents IAM users from making buckets public (preventive control), (2) Config rule detects if somehow a bucket becomes public with automated remediation (detective + responsive control), (3) Firewall Manager auto-applies the Config rule to new production accounts (scale). This provides prevention, detection, and automatic application to new accounts. Macie (C) detects public buckets but isn't designed as the primary prevention/remediation tool. S3 events (D) work but are per-bucket — new buckets wouldn't be covered until events are configured.

---

**Q28.** A development team uses GitHub Actions for CI/CD. They need to deploy to AWS without storing long-term AWS credentials as GitHub secrets. What is the recommended approach?

A) Create an IAM user with long-term access keys; store as GitHub secrets  
B) Configure GitHub Actions with OIDC (OpenID Connect) federation: create an OIDC identity provider in IAM for `token.actions.githubusercontent.com`; create an IAM role with trust policy requiring `sub: repo:org/repo:ref:refs/heads/main`; GitHub Actions requests a temporary credential token that assumes this role — no long-term keys stored  
C) Use AWS CodePipeline instead of GitHub Actions to avoid the credential problem  
D) Use EC2 instance profiles by running GitHub Actions runners on EC2

**Answer: B**  
*Explanation:* OIDC federation is the AWS-recommended pattern for GitHub Actions. GitHub generates a short-lived JWT token per workflow run. The IAM trust policy validates this token against GitHub's OIDC endpoint. The `sub` claim restricts which repos/branches can assume the role. Temporary credentials are issued via STS, valid for the workflow duration. No long-term credentials are stored anywhere. Long-term access keys (A) are a security risk. EC2 runners (D) work but add infrastructure management complexity.

---

**Q29.** A company uses AWS KMS Customer Managed Keys (CMK) to encrypt RDS databases and S3 buckets in a production account. A cross-account deployment role in the DevOps account needs to deploy changes that create new encrypted resources. What permissions are required?

A) Give the DevOps account AdministratorAccess to the production account  
B) Production account: (1) KMS key policy allows DevOps account's deploy role to `kms:GenerateDataKey` and `kms:Decrypt`; (2) IAM policy on the production deploy role allows resource creation. DevOps account: (3) IAM policy on deploy role allows `sts:AssumeRole` targeting production deploy role  
C) Copy the KMS key to the DevOps account using Key Replication  
D) Use S3 SSE-S3 instead of KMS to avoid cross-account complexity

**Answer: B**  
*Explanation:* Cross-account KMS access requires BOTH the key policy AND IAM policy. The key policy in production must explicitly allow the DevOps account's role to perform key operations. The production deploy role needs IAM permissions to create resources. The DevOps pipeline role needs `sts:AssumeRole` to assume the production deploy role. KMS Multi-Region Keys can be replicated but that's for cross-region, not cross-account access (C is incorrect interpretation). Switching to SSE-S3 (D) avoids KMS but removes the security control — not an acceptable solution.

---

**Q30.** A company must demonstrate continuous compliance with PCI DSS to their QSA. They need to show that all EBS volumes containing cardholder data have been encrypted for the past 12 months and that no unencrypted volume was ever created. What combination of services provides this evidence most efficiently?

A) Show console screenshots taken monthly  
B) AWS Audit Manager with PCI DSS framework: Audit Manager continuously maps AWS Config compliance data (encrypted-volumes rule results) to PCI DSS Requirement 3.4 (encryption at rest); 12 months of collected evidence is exportable as a structured report for the QSA; AWS Config + CloudTrail provides the immutable audit trail that no unencrypted volumes were created  
C) Export CloudTrail logs and manually search for `RunInstances` events over 12 months  
D) Enable AWS Artifact to download the PCI DSS compliance report for the account

**Answer: B**  
*Explanation:* Audit Manager is purpose-built for auditor deliverables. It maps Config rule results to specific PCI DSS controls automatically and collects evidence continuously. The 12-month history is maintained in the assessment and exportable as a structured report with evidence linked to specific controls. This gives the QSA a clear, tamper-evident trail. Manual CloudTrail search (C) is possible but labor-intensive and difficult to present to a QSA. AWS Artifact (D) provides AWS's own compliance certificates, not customer compliance evidence. Console screenshots (A) are not tamper-evident.

---

## 8. Summary / Key Test-Taking Strategies

### Question Analysis Framework

```
Step 1: Identify the requirement type
  - Automation = EventBridge + Lambda pattern
  - Prevention = SCP or permission boundary
  - Detection = Config, GuardDuty, Inspector, Macie
  - Remediation = Config + SSM Automation or Lambda
  - Cost optimization = look for free alternatives (Gateway endpoints, Shield Standard)
  - Cross-account = need KMS + IAM role assumption

Step 2: Eliminate wrong answers
  - "Disable encryption" → always wrong
  - "Manual process" → almost always wrong for automation questions
  - "Grant AdministratorAccess" → wrong (least privilege)
  - "Create new service" when existing service solves it → likely wrong

Step 3: Score remaining answers
  - Does it scale? (will it work with 50/100/1000 accounts?)
  - Does it automate? (no manual steps?)
  - Is it least privilege? (not over-permissive?)
  - Does it use the right service for the job?
```

### High-Frequency Answer Patterns

| Scenario Keywords | Answer Pattern |
|------------------|----------------|
| "Automatically apply to new accounts" | StackSets + AutoDeployment OR Firewall Manager + RemediationEnabled |
| "Cross-account deployment" | IAM role assumption + KMS key policy |
| "Zero downtime" | Blue/Green or Canary (not All-at-Once) |
| "Automatic rollback" | CloudWatch Alarm + CodeDeploy alarm-based rollback |
| "Centralize findings" | Security Hub as aggregator |
| "Automated incident response" | EventBridge → Lambda (not GuardDuty directly) |
| "Compliance evidence" | Audit Manager |
| "API audit trail" | CloudTrail |
| "Behavioral threat detection" | GuardDuty |
| "CVE scanning" | Inspector |
| "Secrets rotation" | Secrets Manager (NOT Parameter Store) |
| "Prevent region bypass" | SCP with NotAction for global services |
| "GitHub → AWS deployment" | OIDC federation (NOT long-term access keys) |
| "EC2 memory alarm" | Install CloudWatch Agent first |
| "Private EC2 management" | SSM Session Manager + 3 VPC endpoints |

### Time Management for the Exam

```
180 minutes / 75 questions = 2.4 minutes per question

Strategy:
  First pass: answer all questions you're confident about (<1 min each)
  Second pass: tackle remaining questions (use 2.4 min budget)
  Final pass: review flagged questions; trust your first instinct

Mark and skip if:
  - Question has 2 plausible answers you can't differentiate
  - Technical term you don't recognize (come back after other questions)
  - Scenario has multiple layers (spend more time, don't guess early)

Process of elimination is powerful:
  On 4-option questions, eliminate 2 wrong answers → 50% chance even guessing
  Use DOP-C02 patterns to eliminate (e.g., manual processes are almost always wrong)
```
