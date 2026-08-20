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
| Federation token max duration | **36 hours** *(gk)* | verify current limits |
