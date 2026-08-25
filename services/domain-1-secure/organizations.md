# AWS Organizations — Security/Governance (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Centrally manage multiple AWS accounts under one management account |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Service Control Policies (SCPs) restrict what member accounts/OUs can do; `aws:PrincipalOrgID` condition restricts resource policies to org members |
| **Resiliency / HA** | Global service |
| **Performance** | N/A (control-plane/governance service) |
| **Cost model** | Free; enables consolidated billing and volume discounts across accounts |
| **Integrates with** | IAM Identity Center, AWS Control Tower, CloudTrail (org trails), Config (org aggregators), Firewall Manager |

## Organizations — When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "single payment method / consolidated billing across accounts" | Organizations consolidates billing, gives volume discounts (EC2, S3) and shared RI/Savings Plans |
| "isolate workloads per environment/business unit into separate accounts" | Organizational Units (OUs) grouped by business unit, environment lifecycle, or project |
| "automate AWS account creation" | Organizations API |
| "restrict an entire OU/account from using a service, even for admins" | Service Control Policies (SCPs) |
| "standardize tags across all resources in the org" | AWS Organizations Tag Policies |
| "restrict access to an S3 bucket to only accounts inside my organization" | Resource policy + `aws:PrincipalOrgID` condition |

## Service Control Policies (SCPs)

| Field | Detail |
|---|---|
| **Purpose** | IAM-like policies applied to OUs/accounts to set the maximum allowed permissions for users and roles in that account |
| **Scope** | Do NOT apply to the management account (it always has full admin power) |
| **Evaluation** | Must have explicit allow from root through every OU in the direct path to the target account — denies everything by default, like IAM |
| **Strategies** | Blocklist (allow all, deny specific) or Allowlist (deny all, allow specific) |
| **Key limitation** | SCPs alone don't grant permissions — they only bound what IAM policies in the account can allow |

## AWS Control Tower

| Field | Detail |
|---|---|
| **Purpose** | Easy setup and governance of a secure, compliant multi-account AWS environment on top of Organizations |
| **How it works** | Uses AWS Organizations to create/manage accounts; automates environment setup via "guardrails" |
| **Preventive guardrail** | Implemented using SCPs (e.g., restrict regions across all accounts) |
| **Detective guardrail** | Implemented using AWS Config (e.g., identify untagged resources), triggers SNS/Lambda remediation |
| **Benefits** | Automate account setup, ongoing policy management, detect + remediate policy violations, monitor compliance via dashboard |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Grant a specific IAM user maximum permissions instead of a whole account" | SCPs apply at OU/account level; too broad for single-user scoping | IAM Permission Boundaries |
| "Federated single sign-on login experience for users" | Organizations manages accounts/billing/SCPs, not identity/login | AWS IAM Identity Center |
| "Deny a specific action even for the management account" | SCPs never apply to the management account | Use IAM policies within that account, or restructure so the management account only manages, isn't a workload account |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Member account org membership | **1 organization at a time** | |
| SCP default behavior | **Implicit deny**, explicit allow required through the path | like IAM |

## Exam key points

- SCPs never apply to the management account — it always retains full admin power, no exceptions
- SCPs set the *ceiling* of what's possible in an account/OU; they never grant permissions by themselves — an IAM policy inside the account must still separately allow the action
- A deny anywhere in the OU hierarchy (management account down to the target account) always wins, regardless of allows elsewhere in the tree
- Use SCPs for account/OU-wide restrictions (e.g., block a whole region); use IAM Permission Boundaries when scoping down a single user/role instead
- Organizations handles billing/account/policy management, not identity or SSO login — that's IAM Identity Center
- Control Tower sits on top of Organizations, using SCPs for preventive guardrails and Config for detective guardrails

## Real-world use case

A company organizes its AWS Organization into OUs for Production, Development, and Sandbox, then attaches an SCP to the Sandbox OU that denies all actions outside `us-east-1` and blocks any instance type larger than `t3.medium`, preventing developers from accidentally running up costs or violating data-residency rules — even if their own IAM permissions would otherwise allow it.

## Architecture Diagrams

![Example OU structures: organized by business unit, by environment lifecycle (Prod/Dev/Test), and by project.](../../assets/domain-1-secure/organizations-ou-examples.png)
*Source: course slide 622*

![SCP evaluation across an OU hierarchy - a deny at a higher OU always wins regardless of allows lower in the tree.](../../assets/domain-1-secure/organizations-scp-hierarchy.png)
*Source: course slide 624*
