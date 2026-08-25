# AWS Config — Security/Management (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Records resource configurations and evaluates them against compliance rules over time |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Per-region service; IAM-controlled; can send alerts via SNS/EventBridge on non-compliance |
| **Resiliency / HA** | Per-region, but can be aggregated across regions and accounts |
| **Performance** | Rules evaluated on each config change and/or at regular time intervals |
| **Cost model** | No free tier; **$0.003** per configuration item recorded per region; **$0.001** per config rule evaluation per region |
| **Integrates with** | SNS, EventBridge, S3 (config data export), Athena (analysis), SSM Automation Documents (auto-remediation), Lambda (custom rules) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "is there unrestricted SSH access to my security groups?" | AWS Config managed/custom rules evaluate resource configuration against a desired state |
| "do my S3 buckets have public access?" | Config managed rule check |
| "how has my ALB configuration changed over time?" | Config records configuration history and timeline per resource |
| "automatically remediate a non-compliant resource" | Config Rules -> Remediation via SSM Automation Documents, with configurable retries |
| "notify on any configuration or compliance state change" | Config -> EventBridge or SNS |
| "view CloudTrail API calls tied to a specific resource's config history" | AWS Config resource timeline links configuration, compliance, and CloudTrail events |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Block/deny a non-compliant action before it happens" | Config Rules do not prevent actions — no deny capability, detective only | IAM policies / SCPs (preventive) |
| "Record every API call made by every user" | Config records resource configuration state/changes, not raw API call history | AWS CloudTrail |
| "Real-time performance dashboards" | Config isn't a metrics/dashboard tool | Amazon CloudWatch |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| AWS managed config rules available | over **75** | |
| Custom config rules | must be defined in **AWS Lambda** | |
| Pricing — configuration item recorded | **$0.003** per item per region | |
| Pricing — rule evaluation | **$0.001** per evaluation per region | |
| Free tier | **None** | |
| Remediation retries (example) | **5** | configurable |

## Exam key points

- Config is detective only — it can flag or auto-remediate non-compliance after the fact, but it cannot block an action before it happens (that's IAM/SCPs)
- Config tracks the *configuration state and history of a resource*; CloudTrail tracks *who called which API* — pick Config for "what changed on this resource over time," CloudTrail for "who did this"
- Custom rules must be backed by a Lambda function; there are 75+ AWS managed rules to reach for first
- Remediation is wired through SSM Automation Documents, not through Config itself directly
- Can aggregate compliance data across multiple accounts/regions via an aggregator, useful for org-wide compliance dashboards *(gk)*

## Real-world use case

A bank enables the AWS managed rule `s3-bucket-public-read-prohibited` account-wide; when Config detects a bucket accidentally made public, it triggers an SSM Automation Document that immediately re-applies the private ACL and notifies the security team via SNS.
