# AWS Glue — Analytics/ETL (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Managed Extract, Transform, and Load (ETL) service to prepare/transform data for analytics |
| **Serverless?** | Fully serverless |
| **Security** | IAM, encryption *(gk)* |
| **Resiliency / HA** | Fully managed by AWS |
| **Performance** | Streaming ETL built on Apache Spark Structured Streaming; compatible with Kinesis Data Streams, Kafka, MSK |
| **Cost model** | Pay for ETL job compute time / DPU-hours *(gk)* |
| **Integrates with** | S3, RDS, DynamoDB (data sources); feeds Redshift, Athena, EMR, Redshift Spectrum via Data Catalog |

## Key concepts

| Concept | Detail |
|---|---|
| **Glue Data Catalog** | Central catalog of datasets — databases/tables (metadata) discoverable by Athena, Redshift Spectrum, EMR |
| **Glue Crawlers** | Scan data sources (S3, RDS, DynamoDB, JDBC) and write metadata into the Data Catalog |
| **Glue ETL Jobs** | Extract → Transform → Load pipeline (e.g., S3/RDS → Redshift); can convert CSV to Parquet |
| **Glue Studio** | GUI to create, run, and monitor ETL jobs |
| **Glue DataBrew** | Clean and normalize data using pre-built transformations, no-code |
| **Glue Job Bookmarks** | Prevent re-processing of old/already-processed data |
| **Trigger pattern** | S3 PUT event → Lambda (or EventBridge) → triggers Glue ETL job |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "serverless ETL", "convert CSV to Parquet/ORC" | Purpose-built managed ETL, commonly used to prep data for Athena |
| "catalog of datasets across S3/RDS/DynamoDB" | Glue Data Catalog + Crawlers |
| "clean/normalize data without writing code" | Glue DataBrew |
| "avoid reprocessing already-ETL'd data" | Glue Job Bookmarks |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need full data lake governance + fine-grained row/column permissions" | Glue is the ETL/catalog engine underneath; permissions layer is separate | Lake Formation (built on top of Glue) |
| "Big custom Hadoop/Spark cluster with full control" | Glue is serverless/managed ETL, not a general-purpose cluster | EMR |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't give hard numeric limits for Glue |
