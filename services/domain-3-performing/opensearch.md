# Amazon OpenSearch Service — Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Successor to Amazon ElasticSearch; search & log analytics — search any field, even partial matches (unlike DynamoDB's key/index-only queries) |
| **Serverless?** | Two modes: managed cluster or serverless cluster |
| **Security** | Cognito & IAM for auth, KMS encryption, TLS |
| **Resiliency / HA** | Managed cluster, multi-node *(gk)* |
| **Performance** | Near-real-time (Kinesis Firehose) or real-time (Lambda/DynamoDB Streams) ingestion patterns |
| **Cost model** | Pay for cluster instances/storage (managed) or usage (serverless) *(gk)* |
| **Integrates with** | DynamoDB Streams, CloudWatch Logs (Subscription Filter), Kinesis Data Streams/Firehose, AWS IoT |

## Key concepts

| Concept | Detail |
|---|---|
| **SQL support** | Not native — can be enabled via a plugin |
| **OpenSearch Dashboards** | Built-in visualization tool |
| **Common pattern** | Complement to another database (e.g., DynamoDB) for full-text/partial search that the primary DB can't do |

## Ingestion patterns

| Source | Path |
|---|---|
| DynamoDB CRUD | DynamoDB Table → DynamoDB Stream → Lambda → OpenSearch |
| CloudWatch Logs (real-time) | CloudWatch Logs → Subscription Filter → Lambda (AWS-managed) → OpenSearch |
| CloudWatch Logs (near real-time) | CloudWatch Logs → Subscription Filter → Kinesis Data Firehose → OpenSearch |
| Kinesis Data Streams (real-time) | Kinesis Data Streams → Lambda → OpenSearch |
| Kinesis Data Firehose (near real-time) | Kinesis Data Firehose → data transformation (Lambda) → OpenSearch |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "free text search", "partial match search", "search any field" | Purpose-built search engine, unlike DynamoDB's index-only queries |
| "log analytics dashboard", "search VPC/CloudWatch logs" | OpenSearch + Dashboards |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "SQL analytics / BI over structured data at PB scale" | OpenSearch isn't a SQL data warehouse (SQL only via plugin) | Redshift / Athena |
| "Simple key-based lookups only" | OpenSearch is overkill vs a simple indexed lookup | DynamoDB |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't give hard numeric limits for OpenSearch |
