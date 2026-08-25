# AWS Resource Access Manager — Security/Governance (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Securely share AWS resources you own with other AWS accounts or within an AWS Organization, without duplicating them *(gk — not in this slide range)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Shares controlled via Resource Share definitions; recipient accounts get permission to use, not own, the resource *(gk)* |
| **Resiliency / HA** | N/A (control plane) *(gk)* |
| **Performance** | N/A *(gk)* |
| **Cost model** | Free — you pay only for the underlying resource usage *(gk)* |
| **Integrates with** | AWS Organizations (share across org without manual account-by-account acceptance), VPC subnets, Transit Gateway, Route 53 Resolver rules, License Manager configurations |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "share a VPC subnet with other accounts instead of building duplicate VPCs" | RAM lets multiple accounts deploy resources into a shared subnet *(gk)* |
| "share a Transit Gateway across the Organization" | RAM is the standard way to share Transit Gateway attachments cross-account *(gk)* |
| "avoid duplicating a resource per account, share it centrally instead" | RAM's core purpose — share once, use from many accounts *(gk)* |
| "share Route 53 Resolver rules or License Manager configurations across accounts" | Native RAM-shareable resource types *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need to grant cross-account access to an S3 bucket or SQS queue" | Those resource types use their own resource-based policies, not RAM sharing | S3 bucket policy / SQS resource policy |
| "Need temporary credentials for a user in another account" | RAM shares resource access, not identity/credentials | STS AssumeRole (IAM Role) |
| "Need centralized billing across accounts" | RAM shares specific resources, it isn't a billing tool | AWS Organizations (consolidated billing) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Cost | **Free** | pay only for underlying resource |

## Exam key points

- RAM shares a resource you own so other accounts can *use* it directly, without duplicating it — the recipient gets usage rights, not ownership
- When integrated with AWS Organizations, sharing across all member accounts skips the manual per-account invite/accept step
- Only use RAM for resource types it natively supports (subnets, Transit Gateway attachments, Route 53 Resolver rules, License Manager configs, etc.) — S3 buckets and SQS queues use their own resource-based policies instead
- Not a substitute for STS/IAM Roles when the actual need is temporary cross-account credentials rather than shared infrastructure

## Real-world use case

A company with a hub-and-spoke network design creates one central VPC with subnets, then uses RAM to share those subnets with 20 other accounts in its Organization, letting each application team deploy EC2 instances directly into the shared subnets instead of every team building and peering its own separate VPC.
