# Amazon DocumentDB — Database (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Managed, MongoDB-compatible NoSQL document database (store/query/index JSON data) |
| **Serverless?** | Managed (similar deployment concept as Aurora) |
| **Security** | IAM, VPC placement, KMS encryption at rest, TLS in transit *(gk)* |
| **Resiliency / HA** | Fully managed, highly available with replication across **3 AZ** |
| **Performance** | Automatically scales to workloads with millions of requests per second |
| **Cost model** | Pay for instance size + storage; storage auto-grows in **10 GB** increments |
| **Integrates with** | Aurora-like ecosystem, Athena (federated query), Lambda |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "MongoDB-compatible", "migrate MongoDB workload" | Purpose-built MongoDB-compatible managed service |
| "JSON document store, millions of requests/sec" | Automatically scales for high-throughput document workloads |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "NoSQL, JSON-like" (but not MongoDB API) | DynamoDB is the AWS-native serverless NoSQL choice, not MongoDB-compatible | DynamoDB |
| "Relational / SQL joins needed" | DocumentDB is NoSQL, no joins | Aurora / RDS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Replication AZs | **3 AZ** | Fully managed HA |
| Storage auto-growth increment | **10 GB** | Automatic |

## Exam key points

- DocumentDB vs DynamoDB: DocumentDB is for migrating/running existing MongoDB-API workloads; DynamoDB is the AWS-native serverless NoSQL choice and is not MongoDB-compatible.
- Think of DocumentDB as "the Aurora of MongoDB" — same storage/compute separation philosophy as Aurora, applied to a MongoDB-compatible engine *(gk)*.
- It's still NoSQL — no relational joins, so it's not a substitute when a scenario needs SQL joins/transactions (that's Aurora/RDS).
- Storage auto-scales in 10 GB increments across 3 AZs, mirroring Aurora's managed storage model.

## Real-world use case

A team running a MongoDB-based product catalog on-premises migrates it to Amazon DocumentDB to keep the same MongoDB drivers and queries while offloading patching, backups, and Multi-AZ failover to AWS.
