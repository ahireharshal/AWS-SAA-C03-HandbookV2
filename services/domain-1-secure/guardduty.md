# Amazon GuardDuty — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Intelligent threat detection service protecting AWS accounts, workloads, and data |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Uses ML, anomaly detection, and 3rd-party threat intel feeds; one-click enable, no software to install |
| **Resiliency / HA** | Regional service, can aggregate findings across accounts via delegated administrator |
| **Performance** | Continuous, passive analysis of log sources (no agent needed for core data sources) |
| **Cost model** | **30-day free trial**, then pay based on volume of data analyzed |
| **Integrates with** | CloudTrail (Management + S3 Data Events), VPC Flow Logs, DNS Logs, EventBridge (findings), optional: EKS Audit Logs, RDS & Aurora, EBS, Lambda, S3 Data Events |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "detect unusual/unauthorized API calls or deployments" | GuardDuty analyzes CloudTrail Management + Data Events for anomalies |
| "detect compromised EC2 instance exfiltrating data via DNS" | GuardDuty analyzes DNS Logs for encoded data in DNS queries |
| "detect unusual internal network traffic / IP addresses" | GuardDuty analyzes VPC Flow Logs |
| "detect cryptocurrency mining attacks" | GuardDuty has a dedicated finding type for crypto-mining |
| "get notified in real time about a security finding" | GuardDuty findings -> EventBridge -> Lambda/SNS |
| "threat detection with zero agents to install, quick trial" | GuardDuty one-click enable, 30-day trial |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Discover PII/sensitive data sitting in S3 buckets" | GuardDuty detects threats/anomalous behavior, not data classification | Amazon Macie |
| "Scan EC2/ECR/Lambda for software vulnerabilities (CVEs)" | GuardDuty is behavioral threat detection, not vulnerability/CVE scanning | Amazon Inspector |
| "Aggregate findings from multiple security tools into one compliance dashboard" | GuardDuty produces its own findings but doesn't aggregate other tools' findings | AWS Security Hub |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Free trial | **30 days** | |
| Core input sources | CloudTrail, VPC Flow Logs, DNS Logs | optional: EKS, RDS/Aurora, EBS, Lambda, S3 Data Events |
