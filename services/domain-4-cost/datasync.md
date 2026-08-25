# AWS DataSync — Migration (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Move large amounts of data between on-premises storage and S3, EFS, or FSx for Windows over the network |
| **Serverless?** | Managed service; requires a lightweight DataSync agent deployed on-premises (VM) |
| **Security** | Encrypted in transit; agent can be deployed within a VPC using VPC endpoints so traffic never traverses the public internet *(web)* |
| **Resiliency / HA** | Built-in retry and network resiliency mechanisms, automatic data integrity verification *(web)* |
| **Performance** | Supports bandwidth throttling to avoid saturating on-prem network links *(web)*; can also sync between two AWS storage services (e.g., S3 to EFS) |
| **Cost model** | Pay per GB of data transferred (no need to run/manage transfer servers yourself) |
| **Integrates with** | On-premises NAS/file servers, S3, EFS, FSx for Windows File Server, Site-to-Site VPN/Direct Connect (for private transfer), DMS (for ongoing DB-adjacent transfers per slide) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "automate ongoing transfer of files from on-prem NAS to S3/EFS" | DataSync — purpose-built for large-scale file transfer with retry/verification |
| "one-time or recurring, large-volume, on-prem to AWS storage sync" | DataSync |
| "move data between AWS storage services (S3 ↔ EFS ↔ FSx)" | DataSync also supports AWS-to-AWS transfers *(web)* |
| "for on-going replication / transfers over DX or VPN" | DataSync (or DMS for databases specifically, per slide) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| DataSync for SFTP/FTP access into S3 for external partners | DataSync is agent-based bulk sync, not a file-transfer-protocol endpoint | AWS Transfer Family |
| DataSync for offline transfer of petabytes with no/limited network | Still needs a network path; not built for offline/physical transfer | AWS Snow Family |
| DataSync for database-specific migration with schema conversion | Not database-aware (no CDC/schema conversion) | AWS DMS (+ SCT) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max files per task (on-prem ↔ AWS) | **50 million** *(web)* | Per DataSync task |
| Concurrent tasks per agent | **1** task at a time per agent *(web)* | Deploy multiple agents to parallelize |

## Exam key points

- Needs an on-prem agent for on-prem/other-cloud → AWS transfers; AWS-to-AWS transfers (S3 ↔ EFS ↔ FSx) need no agent
- One DataSync agent/task can drive up to ~10 Gbps and supports a configurable bandwidth throttle
- Preserves file permissions/metadata (NFS POSIX, SMB ACLs) during transfer — not just a raw byte copy
- Key competitor distinction: DataSync = scheduled bulk file/object sync (agent-based); Transfer Family = protocol-facing SFTP/FTPS/FTP endpoint for external clients; Storage Gateway = ongoing hybrid access appliance, not a sync job
- Can target any S3 storage class, including Glacier directly, plus EFS and all FSx variants
- Not for offline/no-network transfer (that's Snow Family) and not database-aware (that's DMS)

## Real-world use case

A media company needs to migrate 200 TB of video assets from an on-premises NAS to S3 Glacier for archival, then keep syncing new footage nightly. It deploys a DataSync agent on-prem, schedules a nightly sync task straight into S3 with Glacier as the target class, and preserves all file metadata without writing any custom transfer scripts.
