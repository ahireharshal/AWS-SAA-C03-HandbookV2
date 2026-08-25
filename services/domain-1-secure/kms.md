# AWS KMS — Security/Encryption (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Managed creation and control of encryption keys used across AWS services |
| **Serverless?** | Fully serverless / Managed (multi-tenant) |
| **Security** | Fully integrated with IAM for authorization; access controlled via Key Policies; usage auditable via CloudTrail |
| **Resiliency / HA** | Accessible in multiple AWS Regions but a key cannot be accessed outside the region it was created in, unless it's a Multi-Region Key |
| **Performance** | API call limits apply (throttling possible on high-volume ops like S3 replication with SSE-KMS) |
| **Cost model** | AWS Owned Keys free; AWS Managed Keys free; Customer Managed Keys **$1/month** (created or imported); plus **$0.03 per 10,000** API calls |
| **Integrates with** | S3, EBS, RDS, SSM Parameter Store, Secrets Manager, DynamoDB, Redshift (via CloudHSM custom key store) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "encryption for [any AWS service]" | KMS is the default answer whenever an exam question says "encryption" for a native AWS service |
| "single key used to encrypt and decrypt, integrated with AWS services" | Symmetric KMS Key (AES-256) — the type most AWS service integrations use |
| "encrypt outside of AWS by users who can't call the KMS API" | Asymmetric KMS Key — public key downloadable, private key stays in KMS |
| "control who can administer vs use a key, including cross-account" | Custom KMS Key Policy |
| "encrypt in one region, decrypt in another without re-encrypting, for global DynamoDB/Aurora client-side encryption" | KMS Multi-Region Keys (same key ID/material, NOT global — primary + independently managed replicas) |
| "share an encrypted EBS snapshot/AMI across accounts" | Attach a KMS Key Policy authorizing cross-account access, then share; target account re-encrypts with its own CMK on launch |
| "rotate encryption keys automatically" | Customer Managed Keys support automatic annual rotation (opt-in) plus on-demand rotation |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need single-tenant, dedicated hardware, full control over the HSM, FIPS 140-2 Level 3 with customer-managed appliance" | KMS is multi-tenant, AWS manages the underlying HSM software layer | AWS CloudHSM |
| "Need to store an application secret with automatic rotation via Lambda" | KMS only manages keys, not secret values/rotation workflows | AWS Secrets Manager (which itself uses KMS to encrypt the secret) |
| "Need the key usable identically as one global key across all regions instantly" | Multi-Region Keys are NOT a single global key — each replica is independently managed | Design around per-region replica keys; true global uniqueness isn't offered |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Customer managed key cost | **$1/month** | created or imported |
| KMS API call cost | **$0.03 per 10,000 requests** | |
| AWS-managed key rotation | automatic every **1 year** | |
| Customer-managed key rotation | automatic (opt-in) & on-demand | |
| Imported key rotation | **manual only**, via alias | |
| Symmetric key algorithm | **AES-256** | |

## Exam key points

- Default answer for "encryption" whenever a native AWS service is involved and no exotic hardware/compliance requirement is stated; reach for CloudHSM only when the question explicitly demands single-tenant dedicated hardware
- A KMS key cannot be used outside the region it was created in unless it's explicitly a Multi-Region Key — and even then, each replica is an independently managed key sharing the same key material/ID, not one true global key
- Symmetric keys never leave KMS (all crypto ops happen via the API); asymmetric keys let you download the public key to encrypt outside AWS while the private key stays in KMS
- Only Customer Managed Keys cost $1/month and support automatic annual rotation (opt-in) or on-demand rotation; AWS Managed Keys rotate automatically every year at no separate charge but you can't control the schedule; imported key material only supports manual rotation via alias-swapping
- KMS manages keys, not secret values or rotation workflows for credentials — that's Secrets Manager (which itself uses KMS under the hood)
- High-throughput operations (e.g., S3 SSE-KMS during large-scale replication) can hit KMS API request throttling limits — a common numeric-style exam trap

## Real-world use case

A healthcare company enables SSE-KMS on an S3 bucket storing patient records, using a Customer Managed Key with a custom key policy that restricts decryption to only the analytics application's IAM role, while all key usage is automatically logged to CloudTrail for HIPAA audit purposes.
