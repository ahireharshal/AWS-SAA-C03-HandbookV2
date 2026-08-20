# Amazon EMR — Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | "Elastic MapReduce" — creates Hadoop clusters to analyze/process vast amounts of data (Big Data) |
| **Serverless?** | Managed (EC2-based clusters); EMR handles provisioning/configuration |
| **Security** | IAM, VPC, encryption *(gk)* |
| **Resiliency / HA** | Auto-scaling; can be long-running or transient (temporary) cluster |
| **Performance** | Clusters can span hundreds of EC2 instances; bundled with Apache Spark, HBase, Presto, Flink |
| **Cost model** | On-Demand (reliable, predictable), Reserved (min **1 year**, cost savings, auto-used if available), Spot (cheapest, can be terminated) |
| **Integrates with** | S3, Glue Data Catalog, Athena, Redshift Spectrum, SageMaker |

## Key concepts

| Concept | Detail |
|---|---|
| **Master Node** | Manages the cluster, coordinates, monitors health — long running |
| **Core Node** | Runs tasks and stores data — long running |
| **Task Node (optional)** | Just runs tasks, usually Spot — no data storage |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "Hadoop/Spark cluster", "big data processing", "hundreds of EC2 instances" | Managed Hadoop/Spark cluster with auto-provisioning |
| "transient cluster for periodic batch job, use Spot" | Task nodes + Spot integration, transient cluster model |
| "web indexing, ML training on large clusters" | Big data / ML processing use case |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Serverless SQL query on S3, no cluster management" | EMR requires cluster provisioning/management | Athena |
| "Simple SQL data warehouse for BI" | EMR is a general processing framework, heavier than needed | Redshift |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Reserved Instance minimum term | **1 year** | For cost savings, EMR auto-uses if available |
| Cluster scale | "Hundreds" of EC2 instances | Per slides, no hard cap given |
