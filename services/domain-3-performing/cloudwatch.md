# Amazon CloudWatch — Management/Monitoring (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Collects metrics, logs, alarms, dashboards, and events for AWS resources and applications |
| **Serverless?** | Fully serverless / Managed |
| **Security** | IAM integration for API access; Logs encrypted by default, optional KMS-based encryption with your own keys |
| **Resiliency / HA** | Regional service, highly available by design; Metric Streams/Alarms can trigger cross-service remediation (Auto Scaling, EC2 recovery) |
| **Performance** | Standard metrics at **1 minute**; high-resolution custom metrics down to **1 second**; Metrics Streams give near-real-time delivery to Kinesis Data Firehose |
| **Cost model** | Pay per metric, per alarm, per log ingested/stored, per dashboard; custom/high-resolution metrics cost more than standard |
| **Integrates with** | SNS (alarm actions), EventBridge, Auto Scaling, Lambda, Kinesis Data Firehose/Streams, S3 (log export), Athena, OpenSearch |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "monitor CPU/network/disk metrics", "dashboard" | CloudWatch Metrics + Dashboards is the native metrics store for every AWS service |
| "search logs for an IP / count ERROR occurrences" | CloudWatch Logs Insights — purpose-built query language, can query multiple log groups across accounts |
| "recover an EC2 instance automatically on hardware failure" | CloudWatch Alarm on `StatusCheckFailed_System` -> EC2 Instance Recovery (keeps same private/public/Elastic IP) |
| "reduce alarm noise / combine multiple alarm states" | Composite Alarms (AND/OR across multiple CloudWatch Alarms) |
| "top talkers / top-N contributors in VPC Flow Logs or DNS logs" | CloudWatch Contributor Insights |
| "detailed metrics for Lambda cold starts / worker shutdowns" | CloudWatch Lambda Insights (delivered as a Lambda Layer) |
| "monitor ECS/EKS container metrics and logs" | CloudWatch Container Insights |
| "detect on-premises to AWS network packet loss/latency/jitter over DX/VPN, no agent" | CloudWatch Network Synthetic Monitor |
| "react to an EC2 state change / cron schedule / trigger Lambda on a schedule" | Amazon EventBridge (formerly CloudWatch Events) |
| "stream metrics continuously to Datadog/Splunk/S3 near-real-time" | CloudWatch Metric Streams -> Kinesis Data Firehose |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Log every API call made in the account" | CloudWatch Logs only shows what's sent to it (needs agent/config); doesn't natively audit account API activity | AWS CloudTrail |
| "Track configuration changes / compliance over time" | CloudWatch has no compliance-rule engine | AWS Config |
| "Real-time log export needed to S3" | CloudWatch Logs -> S3 export can take up to **12 hours**, not real-time | CloudWatch Logs Subscriptions (Kinesis Data Streams/Firehose/Lambda) |
| "Need EC2 logs to appear automatically" | No logs are sent to CloudWatch by default — requires CloudWatch Logs Agent/Unified Agent | CloudWatch Unified Agent install + IAM permissions |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max dimensions per metric | **30** | |
| Standard metric resolution | **1 minute** | |
| High-resolution custom metric period | **10 sec, 30 sec, or multiples of 60 sec** | |
| Logs -> S3 export availability delay | up to **12 hours** | not real-time; use Subscriptions instead |
| CloudTrail-related log retention (via Insights) | N/A here — see CloudTrail file | |
| Alarm states | **OK / INSUFFICIENT_DATA / ALARM** | |

## Exam key points

- Three different jobs, commonly confused: CloudWatch = metrics/logs/alarms/dashboards for performance; CloudTrail = who-did-what API audit trail; AWS Config = compliance/configuration-drift tracking over time.
- Nothing lands in CloudWatch Logs automatically from an EC2 instance — the CloudWatch (Unified) Agent must be installed and configured first.
- Standard metrics are 1-minute resolution; high-resolution custom metrics can go down to 1 second but cost more.
- A CloudWatch Alarm on `StatusCheckFailed_System` can trigger EC2 Instance Recovery, which preserves the instance's private/public/Elastic IP.
- Real-time log delivery requires CloudWatch Logs Subscriptions (to Kinesis/Lambda) — the S3 export path can take up to 12 hours and is not a real-time option.
- Composite Alarms combine multiple alarm states with AND/OR — the answer whenever a scenario wants to reduce alarm noise/false positives.

## Real-world use case

An operations team sets a CloudWatch Alarm on ALB 5xx error rate that fires an SNS notification and triggers an Auto Scaling action, then uses CloudWatch Logs Insights afterward to query application logs across log groups to find the root cause.
