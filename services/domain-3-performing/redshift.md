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
