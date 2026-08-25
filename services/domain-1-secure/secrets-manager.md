# AWS Secrets Manager — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Store, retrieve, and automatically rotate secrets (mostly database credentials) |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Secrets encrypted using KMS; IAM controls access |
| **Resiliency / HA** | Multi-Region Secrets — read replicas kept in sync with primary, promotable to standalone secrets |
| **Performance** | Rotation automated via Lambda on a configurable schedule |
| **Cost model** | Per-secret + per-API-call pricing (higher than Parameter Store) *(gk)* |
| **Integrates with** | RDS (MySQL, PostgreSQL, Aurora), Lambda (rotation function), KMS |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "force rotation of database credentials every X days automatically" | Secrets Manager natively automates secret rotation via Lambda |
| "store RDS/Aurora credentials with built-in rotation" | Purpose-built RDS integration (MySQL, PostgreSQL, Aurora) |
| "replicate secrets across regions for DR / multi-region apps" | Secrets Manager Multi-Region Secrets with promotable read replicas |
| "generate a new secret value automatically on rotation" | Secrets Manager automates secret generation during rotation |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need cheap hierarchical config storage, no rotation needed" | Secrets Manager costs more per secret; overkill for plain config values | SSM Parameter Store |
| "Storing a public AMI ID or non-secret app config" | Not a secret — unnecessary cost/complexity | SSM Parameter Store |
| "Need >10,000 parameters cheaply organized in a hierarchy" | Secrets Manager isn't designed for large hierarchical config trees | SSM Parameter Store (Standard/Advanced tiers) |

## Secrets Manager vs SSM Parameter Store

| Feature | Secrets Manager | SSM Parameter Store |
|---|---|---|
| Automatic rotation | Yes, built-in (Lambda-based) | No native rotation (can build your own via EventBridge + Lambda) *(gk)* |
| Cost | Paid per secret + API calls | Standard tier free; Advanced tier **$0.05**/parameter/month |
| Native RDS integration | Yes (MySQL, PostgreSQL, Aurora) | No |
| Encryption | KMS, always encrypted | Optional KMS encryption (SecureString) |
| Max parameters | N/A (secret-oriented) | **10,000** (Standard) / **100,000** (Advanced) |
| Max value size | Larger (secret-oriented) | **4 KB** (Standard) / **8 KB** (Advanced) |
| Cross-service reference | Can be referenced from Parameter Store (`/aws/reference/secretsmanager/...`) | N/A |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Supported RDS engines | **MySQL, PostgreSQL, Aurora** | |
| Multi-region secrets | Primary + replica(s), promotable | |

## Exam key points

- The single biggest distinguisher vs Parameter Store: Secrets Manager has native, Lambda-based automatic rotation (with built-in RDS/Aurora integration); Parameter Store has none out of the box
- If the question says "cheap," "hierarchical config," "non-secret value," or doesn't mention rotation, that's Parameter Store; if it says "rotate automatically" or "database credentials," that's Secrets Manager
- Secrets are always encrypted with KMS, no opt-out — Parameter Store's SecureString encryption is optional
- Multi-Region Secrets keep read replicas in sync with the primary and can be promoted to standalone secrets during a regional failover/DR event
- Parameter Store values can reference a Secrets Manager secret directly (`/aws/reference/secretsmanager/...`), a handy hybrid pattern to know

## Real-world use case

An application team stores their Aurora PostgreSQL database credentials in Secrets Manager and configures automatic rotation every 30 days; a Lambda function Secrets Manager manages automatically generates a new password, updates it in Aurora, and updates the secret — with zero application downtime and no human ever seeing the plaintext password.
