# AWS Database Migration Service — Migration (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Quickly and securely migrate databases to AWS; source database stays available/online during migration |
| **Serverless?** | Managed — you provision an EC2-based DMS replication instance to run the tasks |
| **Security** | Resilient, self-healing replication instance; standard VPC/IAM controls on the replication instance |
| **Resiliency / HA** | Multi-AZ deployment provisions a synchronous standby replica in another AZ — provides data redundancy, eliminates I/O freezes, minimizes latency spikes |
| **Performance** | Continuous Data Replication via Change Data Capture (CDC) after the initial full load |
| **Cost model** | Pay for the DMS replication instance (EC2-based) + storage; no license needed for DMS itself |
| **Integrates with** | AWS Schema Conversion Tool (SCT) for heterogeneous migrations, RDS, Aurora, Redshift, DynamoDB, S3, OpenSearch, Kinesis Data Streams, Kafka, DocumentDB, Neptune |

## Homogeneous vs. heterogeneous migration

| Type | Example | Needs SCT? |
|---|---|---|
| Homogeneous | Oracle → Oracle | No — same engine, DMS alone handles it |
| Heterogeneous | Microsoft SQL Server → Aurora | Yes — schema must be converted first |

## AWS Schema Conversion Tool (SCT)

| Field | Detail |
|---|---|
| Purpose | Converts a database schema from one engine to a different engine |
| OLTP example | SQL Server or Oracle → MySQL, PostgreSQL, Aurora |
| OLAP example | Teradata or Oracle → Redshift |
| Instance sizing | Prefer compute-intensive instances to optimize conversions |
| Not needed when | Migrating the same DB engine (e.g., on-prem PostgreSQL → RDS PostgreSQL — engine unchanged, only the platform changes) |
| Workflow | Source DB → DMS + SCT → Target DB (different engine) |

## Sources and targets

| Sources | Targets |
|---|---|
| On-prem/EC2 DBs: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2 | On-prem/EC2 DBs: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, SAP |
| Azure SQL Database | Amazon RDS (all engines incl. Aurora) |
| Amazon RDS (all engines incl. Aurora) | Redshift, DynamoDB, S3 |
| Amazon S3 | OpenSearch Service, Kinesis Data Streams, Apache Kafka |
| DocumentDB | DocumentDB, Neptune, Redis, Babelfish |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "migrate database with minimal downtime, source stays available" | DMS — source DB remains available during migration |
| "different source and target DB engines" | DMS + SCT (heterogeneous) |
| "same DB engine, just changing platform (on-prem to RDS)" | DMS alone (homogeneous) — no SCT needed |
| "continuous replication using CDC after initial load" | DMS Continuous Data Replication |
| "eliminate I/O freezes and latency spikes during replication" | DMS Multi-AZ deployment |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Using SCT alone to "migrate" data | SCT only converts the **schema**, it does not move the data | DMS handles the actual data migration/CDC |
| Using SCT for a same-engine migration | Not needed when source and target are the same DB engine | DMS alone |
| Using DMS for lift-and-shift of entire servers/apps | DMS is database-specific, not a whole-server migration tool | AWS Application Migration Service (MGN) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Replication instance requirement | **1** EC2 instance | Must be created to run DMS replication tasks |
| Multi-AZ standby | **1** synchronous replica in a different AZ | For data redundancy |
