# AWS Directory Service — Security/Identity (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Managed Microsoft Active Directory options in AWS |
| **Serverless?** | Managed |
| **Security** | AD-based authentication, supports MFA (Managed AD, AD Connector) |
| **Resiliency / HA** | Deployed across multiple AZs (Managed Microsoft AD) |
| **Performance** | N/A |
| **Cost model** | Priced per directory type/size |
| **Integrates with** | IAM Identity Center, EC2 Windows domain join, RDS (Windows auth) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run a real AD in AWS, need trust with on-prem AD, support MFA" | AWS Managed Microsoft AD — full AD in AWS, can establish two-way trust with on-prem AD |
| "just proxy/redirect AD auth to existing on-prem AD, no local user copies" | AD Connector — directory gateway/proxy; users still managed on-prem, supports MFA |
| "small, simple, AD-compatible directory, no on-prem AD to connect to" | Simple AD — AD-compatible managed directory, cannot join with on-prem AD |
| "connect IAM Identity Center to on-prem AD" | Two-way trust with AWS Managed Microsoft AD, or use AD Connector as a proxy |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need to join AD without any local footprint and support full AD feature set" | AD Connector only proxies auth — doesn't support all native AD features and requires connectivity to on-prem | AWS Managed Microsoft AD (with trust) if full features needed |
| "Want directory to work standalone with on-prem AD users" | Simple AD explicitly cannot join with on-premises AD | AD Connector or AWS Managed Microsoft AD |
| "Need SSO login UI to AWS accounts, not directory management" | Directory Service manages the directory itself, not the SSO experience | AWS IAM Identity Center (can connect to Directory Service as identity source) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| AD Connector / Simple AD | proxy vs standalone | Simple AD cannot join on-prem AD |
| AWS Managed Microsoft AD | supports two-way **trust** with on-prem AD | |

## Exam key points

- Three flavors, one axis of "how much real AD do you need": Simple AD (cheap, AD-compatible, standalone, cannot trust on-prem) → AD Connector (pure proxy, zero local users, needs on-prem connectivity) → AWS Managed Microsoft AD (real AD in AWS, can two-way trust on-prem)
- AD Connector has no local footprint but also doesn't support the full native AD feature set — it just forwards authentication requests
- Simple AD explicitly cannot establish a trust relationship with an on-premises Active Directory — pick AWS Managed Microsoft AD if a trust is required
- Directory Service manages the directory itself; IAM Identity Center is the SSO/login layer on top, and can use a Directory Service directory as its identity source

## Real-world use case

A company migrating from an on-prem Windows Server environment sets up AWS Managed Microsoft AD and establishes a two-way trust with its existing on-prem AD, letting existing corporate credentials log into newly launched EC2 Windows instances without duplicating user accounts.
