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
