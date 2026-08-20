# AWS Trusted Advisor — Cost/Governance (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | High-level, no-install AWS account assessment providing recommendations across multiple categories |
| **Serverless?** | Fully managed console feature |
| **Security** | Assesses your account's own security posture (does not itself require special agent access) |
| **Resiliency / HA** | N/A |
| **Performance** | Instant, no-install analysis |
| **Cost model** | Core checks free for all accounts; full check set requires Business or Enterprise Support plan |
| **Integrates with** | AWS Support API (programmatic access), Service Quotas / limits monitoring |

## Check categories

| Category | Focus |
|---|---|
| Cost Optimization | Idle/underutilized resources, unattached EBS volumes, low-utilization EC2 |
| Performance | Service limits approaching, over-utilized instances |
| Security | Open security groups, MFA on root, public S3 buckets, IAM use |
| Fault Tolerance | Multi-AZ, backups, Auto Scaling configuration |
| Service Limits | Approaching account service quotas |
| Operational Excellence | Best-practice checks for operations |

## Support plan tiers required

| Support Plan | Trusted Advisor access |
|---|---|
| Basic / Developer | Limited to core/security checks only *(gk)* |
| Business / Enterprise | **Full set of checks** across all 6 categories + programmatic access via AWS Support API |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "quick account-wide health check, no agent to install" | Trusted Advisor |
| "identify idle/underutilized resources for cost savings" | Trusted Advisor Cost Optimization checks |
| "check if approaching service limits/quotas" | Trusted Advisor Service Limits category |
| "programmatically pull recommendations via API" | Trusted Advisor + AWS Support API (requires Business/Enterprise support) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Expecting full Trusted Advisor checks on Basic support plan | Full check set requires **Business or Enterprise** support | Upgrade support plan, or use Compute Optimizer/Cost Explorer for cost-specific checks on lower tiers |
| Using Trusted Advisor for deep right-sizing ML recommendations | Trusted Advisor gives high-level flags, not detailed ML-based sizing history | AWS Compute Optimizer |
| Using Trusted Advisor for continuous config compliance monitoring | It's a point-in-time check dashboard, not continuous rule evaluation | AWS Config |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Check categories | **6** | Cost Optimization, Performance, Security, Fault Tolerance, Service Limits, Operational Excellence |
| Support plan for full checks | **Business or Enterprise** | Basic/Developer gets a limited subset |
