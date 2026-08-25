# AWS Storage Gateway — Storage/Hybrid (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Bridge between on-premises data and cloud data (hybrid storage) — exposes S3/EBS-backed storage on-premises via standard protocols |
| **Serverless?** | Managed (deployed as a VM appliance — VMware, Hyper-V, or KVM) |
| **Security** | IAM roles per File Gateway for S3 bucket access; encryption in transit (HTTPS) over Internet or Direct Connect; SMB integrates with Active Directory for user authentication |
| **Resiliency / HA** | Local cache for most-recently-used data; backed by durable S3/EBS/Glacier in the cloud; Volume Gateway snapshots stored as EBS snapshots for restore |
| **Performance** | Local caching provides low-latency access to hot data on-premises while cold data lives durably in AWS |
| **Cost model** | Pay for S3/Glacier/EBS storage consumed + data transfer; avoids buying/maintaining on-premises SAN/tape hardware |
| **Integrates with** | Amazon S3 (any class excluding Glacier & Glacier Deep Archive directly for File Gateway), Amazon EBS (Volume Gateway snapshots), Amazon Glacier & Glacier Deep Archive (Tape Gateway archive), Active Directory |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "on-premises app needs NFS/SMB file share backed by S3" | S3 File Gateway — configured S3 buckets accessible via NFS/SMB, most-used data cached locally |
| "on-premises app needs iSCSI block storage backed by S3, low-latency access to recent data" | Volume Gateway — Cached volumes mode |
| "entire dataset must remain on-premises with async backup to AWS" | Volume Gateway — Stored volumes mode (scheduled backups to S3) |
| "replace physical backup tapes with cloud, existing backup software" | Tape Gateway — Virtual Tape Library (VTL) backed by S3 and Glacier |
| "disaster recovery / backup & restore hybrid cloud storage" | AWS Storage Gateway generally (all types) |
| "restore on-premises volumes from cloud snapshots" | Volume Gateway is backed by EBS snapshots |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need to migrate a one-time large dataset to AWS, no ongoing hybrid access" | Storage Gateway is for ongoing hybrid access, not a one-time bulk transfer | AWS Snowball / DataSync |
| "Need FTP/SFTP/FTPS access to S3 or EFS" | Storage Gateway exposes NFS/SMB/iSCSI, not FTP family protocols | AWS Transfer Family |
| "Simple scheduled sync of files between NFS/SMB and S3/EFS/FSx, no need for a cached gateway appliance" | DataSync is purpose-built for scheduled data transfer, no VM/cache management | AWS DataSync |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Storage Gateway types | **3**: S3 File Gateway, Volume Gateway, Tape Gateway | |
| Volume Gateway modes | **2**: Cached volumes, Stored volumes | |
| File Gateway supported S3 classes | S3 Standard, Standard-IA, One Zone-IA, Intelligent-Tiering | Glacier reached only via Lifecycle Policy, not directly |
| Tape Gateway archive targets | Amazon S3 (Virtual Tape Library) + Glacier / Glacier Deep Archive (archived tapes) | |
| Deployment options | VM: VMware, Hyper-V, KVM | |

## Exam key points

- Three gateway types map to three protocols: S3 File Gateway (NFS/SMB), Volume Gateway (iSCSI block), Tape Gateway (iSCSI VTL) — pick by protocol needed on-prem
- Volume Gateway Cached mode keeps only hot data locally (low latency, most data lives in the cloud); Stored mode keeps the entire dataset on-prem with scheduled S3 backups — ask "where does the primary copy live?"
- File Gateway can't write directly to Glacier — only via an S3 Lifecycle Policy on the underlying bucket, the same limitation pattern as Snowball
- Volume Gateway restores rely on standard EBS snapshots — that's how on-prem volumes get restored from the cloud
- Storage Gateway is for ongoing hybrid access via a persistent VM appliance, not a one-time bulk transfer (Snowball) or a protocol-facing endpoint for external partners (Transfer Family)

## Real-world use case

A company wants to retire its physical backup tape infrastructure without changing its existing backup software or processes. It deploys Tape Gateway, which presents a Virtual Tape Library over iSCSI to the existing backup server — virtual tapes land in S3 and get archived to Glacier, eliminating physical tape handling while keeping the same nightly backup workflow.

## Architecture Diagrams

![The three Storage Gateway types: S3 File Gateway (NFS/SMB), Volume Gateway (iSCSI), and Tape Gateway (iSCSI VTL) - all bridging on-prem storage to S3/EBS/Glacier.](../../assets/domain-4-cost/storage-gateway-deployment-types.png)
*Source: course slide 368*
