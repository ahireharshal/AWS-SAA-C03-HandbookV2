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

## Exam key points

- Glue is the ETL + metadata layer; it is not the fine-grained permissions layer — questions asking for row/column-level data lake governance point to Lake Formation, which sits on top of Glue's catalog.
- Glue Crawlers populate the Data Catalog automatically by scanning S3/RDS/DynamoDB/JDBC sources — this catalog is what Athena, Redshift Spectrum, and EMR all query against, so it's the "shared metadata" answer whenever multiple analytics services need to see the same schema.
- Glue Job Bookmarks prevent reprocessing data already handled by a previous job run — the answer whenever a scenario complains about duplicate/reprocessed ETL output.
- Glue DataBrew is the no-code cleaning/normalization tool; Glue Studio is the GUI for building/monitoring code-based ETL jobs — don't confuse the two if a question specifies "no code."
- Glue is serverless ETL, not a general-purpose cluster — if the scenario wants full control over a custom Hadoop/Spark cluster, that's EMR, not Glue.

## Real-world use case

A retailer drops daily raw sales CSVs into S3; a Glue Crawler catalogs the schema, a Glue ETL job converts the CSVs to partitioned Parquet and loads a cleaned copy into Redshift, and Athena is used ad hoc against the same catalog for one-off analyst questions — all without provisioning a single server.

## Architecture Diagrams

![Glue Crawlers cataloging S3/RDS/DynamoDB metadata into the Glue Data Catalog, queried by Athena, Redshift Spectrum, and EMR.](../../assets/domain-3-performing/glue-data-catalog-flow.png)
*Source: course slide 547*
