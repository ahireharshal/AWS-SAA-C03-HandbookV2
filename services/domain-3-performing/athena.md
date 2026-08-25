# Amazon Athena — Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Serverless query service to analyze data stored in Amazon S3 using standard SQL (built on Presto) |
| **Serverless?** | Fully serverless |
| **Security** | IAM, S3 bucket policies, encryption at rest/in transit *(gk)* |
| **Resiliency / HA** | No infrastructure to manage; inherits S3 durability |
| **Performance** | Improved by columnar formats (Parquet/ORC), compression, partitioning, larger files (> **128 MB**) |
| **Cost model** | **$5.00 per TB** of data scanned — cost driver is scan volume, not compute time |
| **Integrates with** | QuickSight (dashboards), Glue (Data Catalog, convert to Parquet/ORC), S3, federated data sources via Lambda connectors |

## Key concepts

| Concept | Detail |
|---|---|
| **Supported formats** | CSV, JSON, ORC, Avro, Parquet |
| **Federated Query** | Run SQL across relational, non-relational, object, and custom data sources (on-prem or AWS) using Lambda-based Data Source Connectors; results stored back in S3 |
| **Performance tips** | Columnar (Parquet/ORC via Glue), compression (bzip2/gzip/lz4/snappy/zstd), partition S3 data by virtual columns, use larger files |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "serverless SQL over S3", "analyze VPC Flow Logs / ELB Logs / CloudTrail" | Purpose-built ad-hoc serverless SQL on S3 data |
| "pay per query, no cluster to manage" | Pay-per-TB-scanned model, zero infrastructure |
| "query across many data sources (RDS, DynamoDB, on-prem) with SQL" | Athena Federated Query |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need fast repeated complex joins at scale with indexes" | Athena rescans data each time, no indexes; slower for heavy repeated analytics | Redshift |
| "Need custom Spark/Hadoop processing logic" | Athena is SQL-only query engine | EMR |
| "Frequently queried, needs consistently low latency BI backend" | Athena cost/latency scales with data scanned each query | Redshift (with QuickSight) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Pricing | **$5.00 per TB** scanned | Reduce with columnar format + partitioning + compression |
| Recommended file size | **> 128 MB** | Minimize overhead |

## Exam key points

- Pay-per-TB-scanned, no cluster, no indexes — cost and speed both improve the same way: columnar format (Parquet/ORC), compression, and partitioning.
- Athena vs Redshift: Athena is ad-hoc/infrequent SQL directly on S3; Redshift is for frequently-queried, indexed, low-latency BI workloads — don't pick Athena for a "consistently fast dashboard" scenario.
- Athena vs EMR: Athena is SQL-only against S3 with zero infrastructure; EMR is a full Hadoop/Spark cluster needed when custom processing logic (not just SQL) is required.
- Federated Query uses Lambda-based Data Source Connectors to reach RDS/DynamoDB/on-prem sources from Athena, and always writes results back to S3.

## Real-world use case

A security team that already ships VPC Flow Logs, ELB access logs, and CloudTrail logs to S3 uses Athena to run ad-hoc SQL investigations during an incident, paying only for the data scanned instead of standing up and maintaining a database.

## Architecture Diagrams

![Athena Federated Query using Lambda data source connectors to run one SQL query across S3, DynamoDB, RDS, Redshift, and on-prem sources.](../../assets/domain-3-performing/athena-federated-query.png)
*Source: course slide 530*
