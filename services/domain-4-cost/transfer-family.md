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
