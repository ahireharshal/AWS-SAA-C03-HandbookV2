# AWS Backup — Storage/Management (Domain(s): 2, 4)

*(gk) — this service did not appear in the source slide deck section covered; entire file is general AWS knowledge and should be verified against current AWS docs.*

| Field | Detail |
|---|---|
| **Purpose** | Centralized, fully managed backup service to automate and consolidate backups across AWS services from a single console *(gk)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | IAM policies control who can create/manage backup plans and restore; Backup Vault Lock enforces WORM (write-once-read-many) compliance mode preventing deletion; encryption at rest via KMS *(gk)* |
| **Resiliency / HA** | Supports cross-region backup copy and cross-account backup copy for disaster recovery and compliance isolation *(gk)* |
| **Performance** | Backup windows/schedules configurable; lifecycle rules transition backups to cold storage and expire them automatically *(gk)* |
| **Cost model** | Pay for backup storage consumed (warm vs cold/archive tier) + cross-region/cross-account transfer; lifecycle policies reduce cost by moving older recovery points to cold storage *(gk)* |
| **Integrates with** | EC2 (via EBS snapshots), EBS, RDS/Aurora, DynamoDB, EFS, FSx, Storage Gateway volumes, S3 *(gk)* |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "centralized backup policy across many AWS services from one place" | AWS Backup provides a single console/API for backup plans spanning EC2/EBS/RDS/DynamoDB/EFS/FSx *(gk)* |
| "automate backup schedule and retention across accounts/regions" | Backup Plans define schedule, retention, and lifecycle rules; cross-account/cross-region copy supported *(gk)* |
| "backups must be immutable / cannot be deleted even by admins, for compliance" | AWS Backup Vault Lock enforces WORM *(gk)* |
| "disaster recovery copy of backups in a second region or separate account" | Cross-region and cross-account backup copy *(gk)* |
| "tag-based backup policy applied automatically to new resources" | AWS Backup supports resource assignment by tags *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need continuous real-time replication of live data, not point-in-time backup" | AWS Backup takes scheduled point-in-time recovery points, not continuous replication | S3 CRR / RDS Read Replicas / DynamoDB Global Tables *(gk)* |
| "Just need EBS snapshots for a single volume with no cross-service policy" | AWS Backup adds centralized management overhead when only one resource type is involved | Native EBS Snapshots *(gk)* |
| "One-time migration of data, not recurring backup" | AWS Backup is for recurring backup/retention, not one-off migration | AWS DataSync / Snowball *(gk)* |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Backup Vault Lock mode | WORM (compliance mode blocks deletion even by root once locked) | *(gk)* |
| Supported resource types | EC2/EBS, RDS/Aurora, DynamoDB, EFS, FSx, Storage Gateway volumes, S3 | *(gk)* — verify current full list against AWS docs |

## Exam key points

- AWS Backup is a policy/orchestration layer on top of native per-service snapshot mechanisms (EBS snapshots, RDS snapshots, etc.) — it centralizes scheduling, retention, and cross-account/region copy rather than replacing those mechanisms *(gk)*.
- It produces point-in-time recovery points on a schedule, not continuous/real-time replication — don't confuse it with Aurora Global Database, S3 CRR, or DynamoDB Global Tables when a question needs near-zero RPO replication *(gk)*.
- Backup Vault Lock = WORM compliance mode; once locked, even the root user cannot delete recovery points before they expire — this is the go-to answer for "backups must be tamper-proof/immutable for compliance" *(gk)*.
- Resource assignment by tags lets a single backup plan automatically cover newly created resources without manual re-configuration *(gk)*.

## Real-world use case

A healthcare company must retain immutable, auditable backups of its RDS databases and EFS file shares for 7 years to satisfy compliance requirements. It creates a single AWS Backup plan tagged to cover all production resources, copies recovery points to a separate account/region for isolation, and locks the vault so even a compromised admin account cannot delete the backups before their retention period expires. *(gk)*
