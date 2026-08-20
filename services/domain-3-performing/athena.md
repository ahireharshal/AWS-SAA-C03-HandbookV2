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
