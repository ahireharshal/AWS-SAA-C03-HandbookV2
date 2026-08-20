# AWS CloudHSM — Security/Encryption (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Dedicated, single-tenant Hardware Security Module (HSM) — you manage your own encryption keys entirely, not AWS |
| **Serverless?** | Self-managed (EC2-adjacent, provisioned hardware) |
| **Security** | Tamper-resistant, FIPS 140-2 Level 3 compliant; you create and manage users/permissions via CloudHSM software, not IAM |
| **Resiliency / HA** | CloudHSM clusters spread across Multi-AZ for HA/durability |
| **Performance** | Supports symmetric and asymmetric encryption, SSL/TLS acceleration, Oracle TDE acceleration |
| **Cost model** | No free tier |
| **Integrates with** | AWS KMS (as a Custom Key Store), Redshift (DB encryption/key management), CloudTrail (key usage logs) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "need dedicated single-tenant hardware, full control of keys, AWS should never see them" | CloudHSM — AWS provisions the hardware, you manage keys entirely |
| "compliance mandates FIPS 140-2 Level 3 with a customer-managed appliance" | CloudHSM standard, vs KMS which offers Level 3 only for its underlying master keys |
| "Redshift needs HSM-based key management" | Redshift natively supports CloudHSM for DB encryption/key management |
| "need SSE-C style customer-provided key management infrastructure" | CloudHSM is a good option paired with SSE-C |
| "want KMS convenience but with your own dedicated HSM backing" | Configure a KMS Custom Key Store backed by CloudHSM |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need simple, cheap, seamless encryption integrated with S3/EBS/RDS" | CloudHSM has no free tier and requires managing your own cluster/client software — overkill | AWS KMS |
| "Want AWS to fully manage HA/patching of the encryption service" | CloudHSM is a managed *service* but the HSM cluster and keys are customer-managed (multi-AZ setup is on you) | AWS KMS (fully AWS-managed) |
| "Need IAM-integrated access control for the key" | CloudHSM does not use IAM for key access — has its own user/permission model | AWS KMS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Compliance standard | **FIPS 140-2 Level 3** | |
| Free tier | **None** | |
| Tenancy | **Single-tenant** | vs KMS multi-tenant |
| HA | Multi-AZ cluster | |
