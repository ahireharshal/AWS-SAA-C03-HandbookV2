# AWS License Manager — Cost/Governance (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Track, manage, and enforce software license usage (e.g., BYOL) across AWS and on-premises *(gk)* |
| **Serverless?** | Fully managed |
| **Security** | IAM-controlled; enforces rules to prevent license non-compliance |
| **Resiliency / HA** | N/A |
| **Performance** | N/A |
| **Cost model** | Free to use — value comes from avoiding license non-compliance costs |
| **Integrates with** | EC2, Systems Manager (on-prem license tracking), Organizations (cross-account license pooling) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "bring your own license (BYOL) and track usage/compliance" | AWS License Manager |
| "prevent launching more instances than licenses allow" | License Manager enforcement rules |
| "track licenses across AWS and on-premises servers" | License Manager |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| License Manager for general cost optimization/budgeting | It's licensing compliance, not cost/spend management | AWS Budgets / Cost Explorer |
| License Manager for patch compliance | Patch compliance is a Systems Manager function | Systems Manager Patch Manager |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Cost to use | **Free** *(gk)* | No additional charge for the service itself |
