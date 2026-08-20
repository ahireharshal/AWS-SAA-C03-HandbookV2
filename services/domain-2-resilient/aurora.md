# Amazon Aurora — Database (Domain(s): 2, 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | AWS proprietary, cloud-optimized relational database, MySQL- and Postgres-compatible (same drivers work), claiming **5x** performance over MySQL on RDS and **3x** over Postgres on RDS |
| **Serverless?** | Managed cluster architecture; Aurora Serverless v2 variant is fully serverless (auto-scales on actual usage, pay per second) |
| **Security** | Same model as RDS: KMS at-rest encryption (set at launch; master must be encrypted before replicas can be), TLS in-flight encryption, IAM Authentication, Security Groups, Audit Logs to CloudWatch; no SSH |
| **Resiliency / HA** | **6** copies of data across **3** AZs (**4/6** needed for writes, **3/6** for reads); self-healing peer-to-peer replication; storage striped across hundreds of volumes; automated master failover in **< 30 seconds**; Aurora Global Database for cross-region DR with RTO **< 1 minute** |
| **Performance** | Storage auto-expands in **10 GB** increments up to **256 TB**; up to **15** Aurora Read Replicas with sub-**10 ms** replica lag (faster than MySQL replication); Reader Endpoint load-balances across replicas; Custom Endpoints target instance subsets (e.g., analytics on larger instance types) |
| **Cost model** | Costs **~20%** more than RDS but is more storage/compute efficient; Aurora Serverless v2 pay-per-second is cost-effective for infrequent/unpredictable workloads; Aurora cloning uses copy-on-write (fast, cheap vs. snapshot & restore) |
| **Integrates with** | Amazon SageMaker and Amazon Comprehend (Aurora Machine Learning), Babelfish (MS SQL Server T-SQL compatibility on Aurora PostgreSQL), S3 (restore from S3 via Percona XtraBackup), AWS SCT/DMS |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "5x MySQL performance" or "3x Postgres performance", "cloud-native relational DB" | Aurora is AWS's purpose-built, cloud-optimized relational engine |
| "instantaneous failover", "HA native", "failover under 30 seconds" | Aurora's shared storage architecture gives automated failover in **< 30 seconds** |
| "global low-latency reads for a relational DB", "cross-region DR with RTO under a minute" | Aurora Global Database: replication lag **< 1 second**, promotion RTO **< 1 minute** |
| "infrequent/unpredictable relational workload", "no capacity planning" | Aurora Serverless v2 auto-scales, pay per second |
| "create staging DB copy from production fast without impacting prod" | Aurora Database Cloning uses copy-on-write, faster/cheaper than snapshot & restore |
| "SQL query returns ML predictions", "fraud detection/sentiment analysis from SQL" | Aurora Machine Learning integrates SageMaker/Comprehend directly via SQL |
| "migrate MS SQL Server app to open engine with no code changes" | Babelfish lets Aurora PostgreSQL understand T-SQL |
| "restore data to any point without using backups" | Aurora Backtrack |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Need Oracle, SQL Server, MariaDB, or IBM DB2 specifically | Aurora only supports MySQL- and Postgres-compatible engines (Babelfish adds T-SQL compat, not full SQL Server) | Amazon RDS (native engine) |
| Cost-sensitive workload, budget is the top priority | Aurora costs **~20%** more than equivalent RDS instances | Amazon RDS |
| Need single-digit-millisecond key-value NoSQL access at massive scale | Aurora is relational, not a NoSQL key-value store | DynamoDB *(gk)* |
| Want cross-region read replicas for a relational DB "the simple way" for DR only | Plain Aurora Cross-Region Read Replicas work but Aurora Global Database is the recommended, purpose-built option with faster RTO | Aurora Global Database |
| Need full OS-level/SSH access to tune the database host | Aurora offers no SSH access (unlike RDS Custom for Oracle/SQL Server) | RDS Custom (Oracle/SQL Server only) *(gk)* |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Data copies / AZs | **6** copies across **3** AZs | **4/6** quorum for writes, **3/6** for reads |
| Master failover time | **< 30 seconds** | Automated |
| Max Aurora Read Replicas | **15** | Sub-**10 ms** replica lag |
| Storage auto-scaling | **10 GB** increments up to **256 TB** | Shared cluster storage volume |
| Performance claim | **5x** MySQL, **3x** Postgres (on RDS) | Marketing claim from slides |
| Cost premium vs RDS | **~20%** more | Traded for efficiency/performance |
| Global Database secondary regions | Up to **10** secondary regions | Up to **16** Read Replicas per secondary region |
| Global Database replication lag | **< 1 second** | Typical cross-region replication |
| Global Database failover RTO | **< 1 minute** | Promoting a secondary region |
| Automated backup retention | **1–35 days** | Cannot be disabled (unlike RDS) |
