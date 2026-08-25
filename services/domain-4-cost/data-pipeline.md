# AWS Data Pipeline & AWS Data Exchange (Domain(s): 4)

| Field | AWS Data Pipeline *(gk)* | AWS Data Exchange *(gk)* |
|---|---|---|
| **Purpose** | Orchestration service to automate movement/transformation of data between AWS compute/storage services (S3, RDS, DynamoDB, EMR) on a schedule | Find, subscribe to, and use third-party data sets directly from AWS Marketplace |
| **Serverless?** | Managed orchestration (legacy — largely superseded by Glue/Step Functions for new builds) | Managed |
| **Security** | IAM, VPC-based execution on EC2/EMR resources it spins up | IAM, standard AWS data access controls |
| **Resiliency / HA** | Retries and dependency tracking for pipeline activities | Data delivered into your S3 bucket, inherits S3 durability |
| **Performance** | Batch-oriented, schedule-driven (not real-time) | Data refreshed per publisher's schedule |
| **Cost model** | Pay per pipeline + per activity/precondition | Pay for data subscriptions (some free) |
| **Integrates with** | S3, RDS, DynamoDB, EMR, on-premises data sources | S3 (data delivery), Redshift, Lake Formation |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "orchestrate legacy scheduled data movement/transformation between AWS data stores" | Data Pipeline (legacy) *(gk)* |
| "subscribe to third-party datasets from a marketplace, load directly into S3/Redshift" | Data Exchange *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "New ETL project needing serverless, modern tooling" | Data Pipeline is largely legacy; AWS steers new workloads to Glue | AWS Glue |
| "Need to build/own your own dataset for sale" | Data Exchange is for external third-party data consumption, not internal ETL | Data Pipeline / Glue for internal use; Data Exchange only for external datasets |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Not covered in source slide deck (services outside the extracted range); general knowledge only |

## Exam key points

- Data Pipeline is largely legacy — AWS steers new ETL/orchestration builds toward AWS Glue or Step Functions *(gk)*
- Data Pipeline orchestrates scheduled movement/transformation between AWS storage/compute (S3, RDS, DynamoDB, EMR) and on-premises sources; it is not itself a transformation engine
- Data Exchange is for consuming third-party datasets via AWS Marketplace, delivered straight into your S3 bucket — not for publishing your own internal ETL output
- Don't confuse Data Pipeline (internal orchestration) with Data Exchange (external data subscription) — the names look similar but they solve unrelated problems

## Real-world use case

A retailer still runs a legacy nightly Data Pipeline job that copies DynamoDB order data into S3 for archival, built years before Glue existed. For a new project, its analytics team instead subscribes to a third-party market-pricing dataset via AWS Data Exchange, which lands directly in their S3 data lake alongside the archived orders.
