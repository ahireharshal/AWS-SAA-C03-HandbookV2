# Amazon Macie — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed data security/privacy service that discovers and protects sensitive data in AWS using ML and pattern matching |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Identifies PII (personally identifiable information) and alerts on it |
| **Resiliency / HA** | Regional service, scans S3 buckets |
| **Performance** | Analyzes S3 buckets on-demand or on a schedule *(gk)* |
| **Cost model** | Pay per S3 object/GB analyzed *(gk)* |
| **Integrates with** | Amazon S3 (analysis target), EventBridge (notifications) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "discover PII stored in S3 buckets" | Macie's core purpose — sensitive data discovery in S3 |
| "alert when sensitive data is found in a bucket" | Macie -> EventBridge notification |
| "data privacy/compliance scanning for S3 at scale using ML" | Macie uses ML + pattern matching for classification |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Detect malicious/anomalous account activity" | Macie classifies data sensitivity, it does not detect threats/intrusions | Amazon GuardDuty |
| "Scan EC2/Lambda/containers for vulnerabilities" | Macie only looks at S3 data content, not compute vulnerabilities | Amazon Inspector |
| "Scan data in RDS/DynamoDB for PII" | Macie is S3-focused only, not other data stores | N/A — export/scan via custom tooling, or restrict to S3 use case |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Data source scanned | **Amazon S3** | only |
| Detection method | **ML + pattern matching** | for PII |
