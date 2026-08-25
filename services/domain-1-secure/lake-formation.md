# AWS Lake Formation — Analytics/Security (Domain(s): 1, 3)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed service to set up a secure data lake (central place for all data for analytics) in days |
| **Serverless?** | Managed; built on top of AWS Glue |
| **Security** | Fine-grained access control (row and column-level) for applications |
| **Resiliency / HA** | Inherits durability of underlying storage (S3) |
| **Performance** | Automates collecting, cleansing, moving, cataloging data; de-duplication using ML Transforms |
| **Cost model** | Pay for underlying Glue jobs, crawlers, and storage *(gk)* |
| **Integrates with** | S3 (data lake storage), RDS, Aurora, on-prem DBs (SQL & NoSQL) as sources; Athena, Redshift, EMR as consumers |

## Key concepts

| Concept | Detail |
|---|---|
| **Data lake** | Central repository combining structured and unstructured data, stored in S3 |
| **Source blueprints** | Out-of-the-box blueprints for S3, RDS, relational & NoSQL DBs |
| **Access control** | Centralized, fine-grained (row/column-level) permissions applied once, enforced across Athena, QuickSight, Redshift, EMR |
| **Built on Glue** | Uses Glue Crawlers, Data Catalog, and ETL jobs underneath |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "central data lake, unify permissions across Athena/Redshift/QuickSight" | Lake Formation provides single place to define fine-grained access control |
| "row-level or column-level security for a data lake" | Fine-grained access control built in |
| "set up data lake in days, automate ingestion/cataloging" | Automates ingest, cleanse, catalog, de-dupe |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need ETL jobs / data catalog, no cross-service governance layer" | Lake Formation adds a governance layer on top of Glue; if you only need ETL/catalog, Glue alone suffices | AWS Glue |
| "Need object-level S3 bucket policies only" | Lake Formation is for cross-service fine-grained data lake permissions, broader than bucket policies | S3 bucket policies / IAM |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't give hard numeric limits for Lake Formation |

## Exam key points

- Lake Formation is a governance layer *on top of* Glue — it uses Glue Crawlers, Data Catalog, and ETL jobs underneath, so if a question only needs plain ETL/cataloging with no cross-service permission story, Glue alone is the simpler correct answer
- Its headline feature is centralized, fine-grained (row- and column-level) access control defined once and enforced consistently across Athena, Redshift, EMR, and QuickSight
- Reduces data lake setup that would traditionally take months down to days via automated ingestion, cataloging, cleansing, and ML-based de-duplication
- Not a substitute for S3 bucket policies/IAM when the requirement is simple object-level access — it's built for broader, cross-service data lake permissions

## Real-world use case

A retail analytics team builds a central data lake in S3 combining sales data from RDS and clickstream data, and uses Lake Formation to grant the marketing team read access only to non-PII columns while the finance team gets full row-level access, with the same permission model automatically enforced whether they query via Athena or Redshift Spectrum.

## Architecture Diagrams

![Lake Formation ingesting from S3/RDS/Aurora/on-prem sources, cataloging and securing them, into a governed S3 data lake queried by Athena/Redshift/EMR.](../../assets/domain-1-secure/lake-formation-data-lake-flow.png)
*Source: course slide 550*
