# Amazon RDS — Database (Domain(s): 2, 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Managed relational (SQL) database service — automates provisioning, patching, backup, monitoring for engines including Postgres, MySQL, MariaDB, Oracle, Microsoft SQL Server, IBM DB2, and Aurora |
| **Serverless?** | Managed (EC2/EBS-backed under the hood); no SSH access except RDS Custom |
| **Security** | Security Groups control network access; at-rest encryption via AWS KMS (must be set at launch time — if master unencrypted, read replicas cannot be encrypted; to encrypt existing DB, snapshot & restore as encrypted); in-flight encryption via TLS (AWS TLS root certs client-side); IAM Authentication (IAM roles instead of username/password); Audit Logs can be sent to CloudWatch Logs |
| **Resiliency / HA** | Multi-AZ = SYNC replication to standby, single DNS name, automatic failover on AZ/network/instance/storage loss, no manual app intervention, **not** used for scaling; Read Replicas (up to **15**) = ASYNC replication, within AZ/Cross-AZ/Cross-Region, can be promoted to standalone DB; Multi-AZ conversion is zero-downtime (snapshot + restore in new AZ + sync) |
| **Performance** | Storage backed by EBS; Storage Auto Scaling adds capacity automatically; Read Replicas offload SELECT-only read traffic from the primary; RDS Proxy pools/shares DB connections, reduces failover time by up to **66%** |
| **Cost model** | Pay for instance hours, storage, I/O, backup storage beyond free tier; same-region Read Replica replication traffic is free, Cross-Region replication incurs data transfer cost; stopped RDS DB still bills storage — snapshot & restore instead if stopping long-term |
| **Integrates with** | KMS, Secrets Manager (via RDS Proxy), CloudWatch, IAM, VPC Security Groups, S3 (for MySQL restore from S3) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "managed relational/SQL database", "don't want to manage OS patching" | RDS automates provisioning, patching, backups for standard SQL engines |
| "disaster recovery for a database", "automatic failover", "loss of an AZ" | Multi-AZ gives SYNC standby with automatic DNS failover |
| "offload read traffic", "reporting/analytics without impacting production" | Read Replicas serve SELECT-only workloads separately from the primary |
| "reduce database connection overhead from Lambda", "connection pooling for RDS" | RDS Proxy pools and shares DB connections, cuts failover time up to **66%** |
| "restore database to a specific point in time" | Automated backups + transaction logs every **5 minutes** enable Point-in-Time Restore |
| "need SSH/OS-level access to a managed Oracle/SQL Server DB" | RDS Custom deactivates automation mode for OS/DB customization |
| "storage growing unpredictably, avoid manual resizing" | RDS Storage Auto Scaling expands automatically under threshold rules |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Multi-AZ" sounds like it improves read performance/scaling | Multi-AZ is for DR/failover only (SYNC standby, not queried) — it does **not** scale reads | Read Replicas — ASYNC, serve read traffic |
| "Read Replica" sounds like it's for HA/failover | Read Replicas are ASYNC (eventually consistent) and not automatic DR failover targets unless explicitly Multi-AZ-enabled | Multi-AZ deployment for DR |
| Need 5x MySQL / 3x Postgres performance, cloud-native storage scaling to 256 TB | Plain RDS engines don't natively hit that performance/storage profile | Amazon Aurora *(gk)* |
| Need single-digit-millisecond key-value access at massive scale | RDS is relational with fixed schema, not built for that access pattern | DynamoDB *(gk)* |
| Want to SSH into the DB host to tune OS parameters | Standard RDS blocks SSH entirely | RDS Custom |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max Read Replicas (standard RDS engines) | **15** | Within AZ, Cross-AZ, or Cross-Region |
| Automated backup retention | **1–35 days** | Set to **0** to disable automated backups |
| Transaction log backup frequency | **5 minutes** | Enables Point-in-Time Restore from oldest backup to **5 minutes** ago |
| Storage Auto Scaling trigger — free storage threshold | **< 10%** of allocated storage | Must also persist **5 minutes**, and **6 hours** must have passed since last modification |
| RDS Proxy failover time reduction | up to **66%** | Serverless, autoscaling, Multi-AZ |
| Hosted zone cost | N/A | See Route 53 file |

## Exam key points

- Multi-AZ = SYNC standby for DR/failover only, same DNS endpoint, never queried directly — it does NOT help read scaling. Read Replicas = ASYNC, offload SELECT traffic, and are NOT automatic DR failover targets unless the replica itself is Multi-AZ-enabled. This distinction is the single most-tested RDS concept.
- Encryption must be set at launch time; you cannot encrypt an existing unencrypted instance in place — snapshot it and restore as encrypted instead. An unencrypted master also can't have encrypted read replicas.
- RDS Proxy pools connections (great for Lambda-to-RDS bursty connection patterns) and cuts failover time up to 66% — it's a connection-management/failover-speed tool, not a scaling tool.
- Point-in-Time Restore works because transaction logs are backed up every 5 minutes, restorable back to any point within the retention window (1–35 days).
- For 5x MySQL / 3x Postgres performance or storage scaling to 256 TB, the answer is Aurora, not RDS — RDS engines don't natively deliver that.
- RDS Custom is the only RDS-family option that allows SSH/OS-level access, and only for Oracle and SQL Server.

## Real-world use case

An online banking application runs its transactional database on RDS PostgreSQL with a Multi-AZ deployment so that if the primary AZ fails, traffic automatically fails over to the synchronously-replicated standby with no data loss and no manual DNS change — while a separate Read Replica in another region serves nightly reporting queries without touching production capacity.

## Architecture Diagrams

![RDS Multi-AZ: synchronous replication to a standby in another AZ, with automatic DNS failover on the same endpoint name.](../../assets/domain-2-resilient/rds-multi-az-failover.png)
*Source: course slide 167*
