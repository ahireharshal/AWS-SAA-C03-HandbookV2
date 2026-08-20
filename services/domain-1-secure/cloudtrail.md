# AWS CloudTrail — Security/Management (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Governance, compliance, and audit — records the history of API calls/events made within an AWS account |
| **Serverless?** | Fully serverless / Managed, and enabled by default |
| **Security** | Global service; records who made the call (IAM user/role, SDK/CLI/Console/AWS service); logs can be delivered to S3/CloudWatch Logs |
| **Resiliency / HA** | Trail can cover All Regions (default) or a single Region; can aggregate org-wide via organization trails |
| **Performance** | Near-real-time delivery of events into CloudWatch Logs; console/API history retained **90 days** natively |
| **Cost model** | One copy of management events free per region; data events and additional trails billed per event; long-term storage cost shifts to S3 |
| **Integrates with** | CloudWatch Logs (alerting), S3 (long-term storage), Athena (query), EventBridge (react to specific API calls) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "a resource was deleted, who did it?" | Investigate CloudTrail first — full API call history including caller identity |
| "audit all API calls made in my account" | CloudTrail Management Events, enabled by default |
| "log S3 GetObject/PutObject or Lambda Invoke activity" | CloudTrail Data Events (S3 object-level, Lambda execution) — off by default due to volume |
| "detect unusual API activity / bursts of IAM actions" | CloudTrail Insights — baselines normal management events, flags anomalies |
| "retain audit logs beyond 90 days and query them" | Send trail to S3, analyze with Athena |
| "alert in real time on a specific dangerous API call (e.g., DeleteTable)" | CloudTrail -> EventBridge rule -> SNS/Lambda |
| "central audit trail across all AWS Organizations accounts" | Organization trail applied to all member accounts, logs to a central S3 account |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Monitor CPU/network performance metrics" | CloudTrail records API activity, not resource performance metrics | Amazon CloudWatch |
| "Check if my security groups allow unrestricted SSH / track config drift over time" | CloudTrail shows *who* changed something via API, not the compliance state of the resource itself | AWS Config |
| "Need real-time alerting on high-volume S3 object access" | Data Events are high volume/high cost and not on by default, and 90-day console retention isn't durable | Enable Data Events selectively + CloudTrail -> S3 + Athena, or CloudWatch/GuardDuty for anomaly detection |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Default event retention (CloudTrail console/event history) | **90 days** | beyond this, log to S3 + Athena |
| Trail scope | **All Regions (default) or single Region** | |
| Management events default logging | **On** | |
| Data events default logging | **Off** | high volume, opt-in |
