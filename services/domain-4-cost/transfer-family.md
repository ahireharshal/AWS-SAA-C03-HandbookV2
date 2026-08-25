# AWS Transfer Family — Migration (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed SFTP, FTPS, FTP, and AS2 file transfer directly into and out of S3 or EFS *(gk, confirmed web)* |
| **Serverless?** | Fully managed |
| **Security** | Endpoint can be public-internet-facing or VPC-hosted; VPC-hosted endpoint can restrict access to clients on-prem via Direct Connect/VPN/VPC Peering *(web)*; supports IAM-based or custom identity providers for authentication *(gk)* |
| **Resiliency / HA** | Managed, no servers to patch/scale yourself |
| **Performance** | Supports IPv6 for SFTP/FTPS/FTP/AS2 *(web)* |
| **Cost model** | Pay per provisioned endpoint-hour + per-GB data transferred |
| **Integrates with** | S3 (primary storage target), EFS, IAM (permission mapping per user), CloudWatch Logging |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "legacy business partners require SFTP/FTPS/FTP access to upload files" | Transfer Family — keeps the same client protocol while landing data in S3/EFS |
| "migrate an existing SFTP server without rewriting partner workflows" | Transfer Family gives a managed drop-in replacement |
| "need file-transfer protocol endpoint, not just backend storage sync" | Transfer Family (protocol-facing) vs. DataSync (agent-based bulk sync) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Transfer Family for bulk background sync of an entire on-prem file share | It's a protocol endpoint for individual client transfers, not a bulk sync agent | AWS DataSync |
| Transfer Family for petabyte-scale offline migration | Still requires a live network connection, not built for bulk one-time transfer | AWS Snow Family |
| Transfer Family to replicate live databases | Not database-aware | AWS DMS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Protocols supported | **SFTP, FTPS, FTP, AS2** *(web)* | All land data in S3 or EFS |
| Storage backends | **S3, EFS** | — |

## Exam key points

- Landing zone is always S3 or EFS — Transfer Family is a managed protocol front-end, not its own storage
- Supports SFTP, FTPS, FTP, and AS2; FTP-only endpoints must be VPC-hosted (not public), unlike SFTP/FTPS *(from slides)*
- Authentication can use IAM-based service-managed users, or delegate to an existing identity provider (Active Directory, LDAP, Okta, Cognito, custom) — a common exam angle is "keep existing AD/LDAP users" without rebuilding an SFTP server
- Distinguish from DataSync: Transfer Family is a protocol endpoint for individual client sessions (partners uploading/downloading files); DataSync is an agent-based bulk background sync job — both land data in S3/EFS but solve different problems
- Fully managed and Multi-AZ — no servers to patch or scale yourself, unlike self-hosting an SFTP server on EC2

## Real-world use case

A logistics company's external vendors have used SFTP for a decade to drop EDI files for processing. Rather than rewriting those partner integrations, the company stands up AWS Transfer Family with SFTP endpoints authenticating against its existing Active Directory, landing every uploaded file directly in S3 for downstream processing — with zero changes required on the vendor side.
