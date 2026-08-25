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

## Exam key points

- Tracks license usage against rules you define (by vCPU, core, socket, or per-instance) and can enforce hard limits, blocking new launches that would break compliance *(gk, confirmed web)*
- Purpose-built to pair with EC2 Dedicated Hosts/Dedicated Instances for BYOL licenses tied to sockets/cores (e.g., Windows Server, SQL Server, SUSE, RHEL); license affinity to a host can be configured to persist for a set number of days after instance termination *(web)*
- Works across both AWS and on-premises servers via Systems Manager integration — not AWS-only
- Not a cost/budgeting tool and not a patch-compliance tool — those are Budgets/Cost Explorer and Systems Manager Patch Manager respectively

## Real-world use case

An enterprise migrating its on-prem SQL Server fleet to EC2 wants to avoid violating its per-core licensing agreement as teams self-service new instances. It configures a License Manager license configuration with a hard core-count limit, so launches that would exceed the licensed core count are automatically blocked instead of discovered later during a costly audit.
