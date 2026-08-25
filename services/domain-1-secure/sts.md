# AWS STS — Security/Identity (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Issues temporary, limited-privilege security credentials for IAM users, roles, or federated users *(gk — not explicit in this slide range, but explicitly named in exam guide Task 1.1)* |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Temporary credentials expire automatically; supports `AssumeRole`, `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity`; External ID mitigates the "confused deputy" problem for cross-account roles *(gk)* |
| **Resiliency / HA** | Global service with regional endpoints for lower latency *(gk)* |
| **Performance** | Credential issuance is near-instant; no persistent state to manage *(gk)* |
| **Cost model** | Free |
| **Integrates with** | IAM Roles, Organizations (cross-account roles), Cognito Identity Pools (federated identities), SAML/OIDC identity providers |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "cross-account access without sharing long-term keys" | STS AssumeRole issues temporary credentials scoped to a role in another account |
| "third party needs access to your account and you want to prevent confused-deputy attacks" | Use External ID with AssumeRole |
| "grant temporary access to federated users (corporate AD, web identity)" | AssumeRoleWithSAML / AssumeRoleWithWebIdentity via STS |
| "EC2 instance needs to call other AWS APIs securely" | Instance profile role -> STS issues temporary credentials automatically via metadata service *(gk)* |
| "user switches roles between AWS accounts in the console" | Role switching uses STS under the hood |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need permanent programmatic credentials for a long-running on-prem app with no role support" | STS gives temporary (expiring) credentials, not permanent | IAM user with access keys (last resort), or Secrets Manager to store/rotate them |
| "Cross-account access to an S3 bucket without assuming a role" | Possible but different mechanism | S3 bucket resource policy (principal doesn't give up their own permissions) |
| "Need single sign-on login UI for humans across many accounts" | STS issues credentials, it isn't a login/SSO portal | AWS IAM Identity Center |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Default AssumeRole session duration | **1 hour** (max up to **12 hours**, role-dependent) | *(gk)* |
| Federation token max duration | **36 hours** | confirmed: 900s min, 129,600s (36h) max, default 12h *(web)* |

## Exam key points

- STS is the underlying mechanism behind both IAM Identity Center and Cognito Identity Pools — whenever "temporary credentials" appear in a question, STS is doing the work even if another service is the front door
- `AssumeRole` is the default answer for cross-account access without sharing long-term keys; add an External ID when a third party (e.g., a SaaS vendor) needs access, to prevent the confused-deputy problem
- STS is not a login/SSO portal for humans — it only issues credentials; the login UI/experience is IAM Identity Center's job
- Credentials from STS always expire automatically — if a scenario needs permanent, non-expiring programmatic access with no role support, STS is the wrong tool
- Root user federation/assumed sessions are capped at 1 hour, tighter than the general 12-hour default / 36-hour max for IAM users and roles

## Real-world use case

A SaaS monitoring vendor needs read-only access to a customer's AWS account; instead of the customer sharing IAM user credentials, the customer creates an IAM Role with a trust policy scoped to the vendor's AWS account ID and a unique External ID, and the vendor calls `AssumeRole` via STS to get short-lived credentials scoped to exactly what's needed — eliminating the confused-deputy risk of a shared or guessable role.
