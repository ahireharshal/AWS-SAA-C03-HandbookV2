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
