# AWS IAM — Security/Identity (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Global service to manage identities (users, groups, roles) and control who can do what across AWS resources via policies |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Root account created by default and shouldn't be used/shared; least privilege via JSON policies; MFA (virtual device, U2F security key, hardware key fob); strong password policy configurable; policies attach to users, groups, or roles |
| **Resiliency / HA** | Global service — not region-scoped, no HA configuration needed; underlying data replicated globally by AWS *(gk)* |
| **Performance** | N/A — control-plane/identity service, not a data/throughput service |
| **Cost model** | IAM itself is free; cost impact is indirect via the permissions it grants to other billable services |
| **Integrates with** | Every AWS service (permissions layer); EC2 (Instance Roles), Lambda (Function Roles), CloudFormation (service roles); AWS CLI and AWS SDK use IAM access keys for programmatic access |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "manage users and groups within your organization" | IAM Users are people in the org, can be grouped; Groups only contain users, not other groups |
| "give an AWS service permission to act on your behalf" (EC2, Lambda, CloudFormation) | IAM Roles grant temporary permissions to AWS services without embedding credentials |
| "least privilege" / "don't give more permissions than needed" | Core IAM principle applied via scoped JSON policies |
| "protect root account or IAM user login" | Enable MFA (virtual device, U2F key, or hardware key fob) |
| "programmatic access via CLI or SDK" | Access Keys (Access Key ID ~= username, Secret Access Key ~= password) authenticate CLI/SDK calls |
| "audit which permissions are unused / last accessed" | IAM Access Advisor (user-level: shows service permissions granted and last-accessed time) |
| "audit all users' credential status account-wide" | IAM Credentials Report (account-level: lists all users and status of their credentials) |
| "enforce password complexity / rotation" | IAM Password Policy: min length, character-type requirements, expiration, prevent reuse |
| "cross-account access without sharing long-term keys" | IAM Role (AssumeRole) grants temporary credentials, no key distribution *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "give root account access keys to an application for daily use" | Root account should only be used for initial AWS account setup, never for routine/programmatic access | IAM Role or IAM User with least-privilege policy |
| "share one IAM user's credentials across a team" | Best practice is one physical user = one AWS user; sharing breaks audit trail | Individual IAM Users grouped under an IAM Group |
| "embed long-term access keys in EC2 instance code to call AWS APIs" | Long-term keys on an instance are a security risk and hard to rotate | IAM Role attached to the EC2 instance (temporary, auto-rotated credentials) |
| "put users directly into other groups to nest permissions" | IAM Groups can only contain users, not other groups — no nesting | Assign the policy directly to each relevant Group |
| "federate a large workforce of corporate directory users individually as IAM users" | IAM Users don't scale for federated workforce identity, no directory integration by itself | AWS IAM Identity Center / federation with SAML *(gk)* (out of this file's slide scope — see Advanced Identity) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Policy language version | **"2012-10-17"** | Always included in the Version field of a policy document |
| Max IAM users per AWS account | **5,000** | Hard limit, cannot be increased *(web)* |
| Groups per account (default / max) | **300** / **500** | Adjustable up to max via Service Quotas *(web)* |
| Roles per account (default / max) | **1,000** / **10,000** | Adjustable *(web)* |
| Customer managed policies per account (default / max) | **1,500** / **10,000** | Adjustable *(web)* |
| Managed policies per user (default / max) | **10** / **20** | Adjustable *(web)* |
| Managed policies per group (default / max) | **10** / **10** | Not increasable *(web)* |
| Managed policies per role (default / max) | **20** / **25** | Adjustable *(web)* |
| Managed policy max size | **6,144** characters | Whitespace not counted *(web)* |
| Inline policy size — per user | **2,048** characters | Sum of all inline policies on that user *(web)* |
| Inline policy size — per group | **5,120** characters | Sum of all inline policies on that group *(web)* |
| Inline policy size — per role | **10,240** characters | Sum of all inline policies on that role *(web)* |
| User / Role name max length | **64** characters | *(web)* |
| Password length range | **1–128** characters | For a login profile password *(web)* |
| Role session duration (default / max) | **1 hour** default, up to **12 hours** max | `DurationSeconds` parameter, 15 min min *(web)* |
| Number of AZs per Region referenced alongside global IAM | **3** min, **6** max (usually **3**) | From "Getting Started" slides, not IAM-specific but same source range |

## Exam key points

- IAM Users/Groups/Roles/Policies are all free and global — no per-region config needed
- Roles, not long-term access keys, are the correct answer whenever an AWS service (EC2, Lambda, CloudFormation) needs to call other AWS APIs
- Groups can only contain users — never nest a group inside another group
- IAM itself has no SSO/federation UI for a workforce at scale — that's IAM Identity Center; and it's not for your app's external customers — that's Cognito
- Access Advisor answers "what has this user/role actually used" (per-user, last-accessed); Credentials Report answers "what's the credential hygiene of everyone in the account" (account-wide snapshot) — know which table the question wants
- Policy documents always specify `"Version": "2012-10-17"` — a distractor-spotting detail if a fake version appears in an answer

## Real-world use case

A company launches an EC2 fleet that needs to read from an S3 bucket and write to DynamoDB; instead of embedding access keys in the application code (a rotation and leak risk), it attaches an IAM Role to the EC2 instance profile so the SDK automatically retrieves short-lived, auto-rotated credentials via the instance metadata service.
