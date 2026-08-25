# AWS IAM Identity Center (SSO) — Security/Identity (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Single sign-on for AWS accounts in an Organization, business SaaS apps, SAML 2.0 apps, and EC2 Windows instances (successor to AWS SSO) |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Identity source: built-in identity store, or 3rd party (Active Directory, OneLogin, Okta); permission sets control fine-grained access |
| **Resiliency / HA** | Lives in the management account of an Organization; multi-account by design |
| **Performance** | N/A (identity/control plane) |
| **Cost model** | No additional charge for the service itself |
| **Integrates with** | AWS Organizations, AWS Managed Microsoft AD / AD Connector, SAML2.0 business apps (Salesforce, Box, Microsoft 365) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "one login for multiple AWS accounts in an Organization" | IAM Identity Center provides SSO across all Organizations accounts |
| "grant users temporary access to multiple accounts without creating IAM users in each" | Permission Sets assigned per account/group — no long-lived per-account IAM users needed |
| "SSO to Salesforce/Box/Microsoft 365" | Application Assignments — SSO access to SAML 2.0 business apps |
| "fine-grained access based on cost center/department attribute" | Attribute-Based Access Control (ABAC) using Identity Center attributes |
| "integrate on-prem Active Directory users for AWS console access" | Connect Identity Center to AWS Managed Microsoft AD (native) or a self-managed AD via AD Connector / two-way trust |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need long-term programmatic credentials for an application" | IAM Identity Center is for human SSO login, not app credentials | IAM Role / IAM user with access keys (or STS AssumeRole) |
| "Only one AWS account, no need for multi-account access" | Adds unnecessary complexity for a single account | IAM users/roles directly, or IAM Identity Center still works but is overkill vs plain IAM for single account |
| "Need to manage an actual Active Directory (users, computers, group policy)" | Identity Center is an SSO broker, not a directory service | AWS Directory Service (Managed Microsoft AD) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Permission Sets | Collection of **1+ IAM policies** assigned to users/groups per account | |
| Identity sources supported | Built-in store, **Active Directory**, OneLogin, Okta | |

## Exam key points

- IAM Identity Center is for your own workforce logging into multiple AWS accounts/SaaS apps via SSO; Cognito is for your app's external customers — this is the most exam-tested confusion pair for identity
- Permission Sets (bundles of one or more IAM policies) are assigned per account/group, replacing the need to hand-create IAM users/roles in every member account
- Requires AWS Organizations and lives in the management account, so it's inherently multi-account by design
- Supports ABAC using user attributes (e.g., cost center, department) for fine-grained, scalable access without one permission set per attribute value
- Not a directory service itself — it connects to a directory (built-in, AWS Managed Microsoft AD, or on-prem AD via connector/trust) rather than managing users/computers/group policy

## Real-world use case

A company with 15 AWS accounts under one Organization rolls out IAM Identity Center connected to their on-prem Active Directory, so every employee logs in once with their existing corporate credentials and sees only the AWS accounts and permission sets their team has been assigned, instead of juggling separate IAM users per account.
