# Amazon Redshift — Database/Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | OLAP data warehouse (SQL analytics/BI), based on PostgreSQL but not used for OLTP |
| **Serverless?** | Two modes: Provisioned cluster or Serverless cluster |
| **Security** | IAM, VPC, KMS encryption, SSL *(gk)*; Enhanced VPC Routing for private data loads |
| **Resiliency / HA** | Multi-AZ mode for some clusters; snapshots (point-in-time, incremental, stored in S3) can be copied cross-region |
| **Performance** | **10x** better performance than other data warehouses, scales to PBs; columnar storage + parallel query engine (leader node + compute nodes) |
| **Cost model** | Provisioned: choose instance types in advance, Reserved Instances for savings; Serverless: pay for use |
| **Integrates with** | QuickSight, Tableau (BI), Kinesis Data Firehose, S3 (COPY command), Redshift Spectrum (query S3 directly) |

## Key concepts

| Concept | Detail |
|---|---|
| **Cluster architecture** | Leader node (query planning, results aggregation) + Compute nodes (execute queries) |
| **Redshift Spectrum** | Query data directly in S3 without loading, using existing Redshift cluster + thousands of Spectrum nodes |
| **Loading data** | Best practice: large/batched inserts via S3 COPY command, not row-by-row JDBC inserts |
| **vs Athena** | Faster queries/joins/aggregations thanks to indexes, but requires a provisioned cluster (or serverless) vs Athena's pure serverless-per-query model |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "data warehouse", "OLAP", "PB-scale SQL analytics" | Purpose-built columnar data warehouse |
| "query data in S3 without loading it, but need joins/indexes" | Redshift Spectrum |
| "BI dashboards on structured warehouse data" | Redshift + QuickSight/Tableau |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Ad-hoc SQL query on S3 files, no cluster to manage" | Redshift requires a cluster; pure serverless ad-hoc S3 querying is simpler elsewhere | Athena |
| "OLTP transactional workload" | Redshift is OLAP, not built for transactional writes | RDS / Aurora |
| "Big data processing with Spark/Hadoop, custom code" | Redshift is SQL warehouse, not a general processing framework | EMR |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Performance vs other warehouses | **10x** better | Marketing figure from slides |
| Automated snapshot frequency | Every **8 hours**, every **5 GB**, or on schedule | Incremental snapshots |
| Snapshot retention (configurable) | **1**–**35 days** | Automated snapshots |
| Manual snapshot retention | Until deleted | No auto-expiry |

## Exam key points

- Redshift vs Athena: Redshift needs a provisioned (or serverless) cluster and is faster for repeated joins/aggregations thanks to indexing; Athena is pure pay-per-query serverless with no cluster to manage — pick Athena for ad-hoc, infrequent S3 queries and Redshift for a persistent warehouse with heavy BI traffic.
- Redshift vs EMR: Redshift is a SQL-only OLAP warehouse; EMR is a general-purpose Hadoop/Spark framework for custom big-data processing code — don't reach for Redshift when the question wants arbitrary Spark/MapReduce jobs.
- Redshift is OLAP (analytics/reporting), never the answer for OLTP transactional workloads — that's RDS/Aurora.
- Redshift Spectrum queries data directly in S3 without loading it, using the existing cluster plus a separate fleet of Spectrum nodes — the answer whenever a question wants to join warehouse tables with raw S3 data without an ETL load step first.
- Bulk-load best practice is the S3 COPY command (parallel, batched) rather than row-by-row JDBC inserts — a common "why is my Redshift load slow" scenario.

## Real-world use case

A media company loads clickstream and ad-impression data nightly from S3 into Redshift via the COPY command, then runs complex multi-table BI queries and joins in QuickSight for advertiser reporting dashboards — a workload that benefits from Redshift's columnar storage and indexing versus Athena's per-query S3 scan model.

## Architecture Diagrams

![Redshift Spectrum: the leader node submits a query that Spectrum nodes execute directly against data sitting in S3, without loading it into the cluster.](../../assets/domain-3-performing/redshift-spectrum-query-flow.png)
*Source: course slide 535*
