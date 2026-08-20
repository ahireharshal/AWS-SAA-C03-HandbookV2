# Amazon Neptune — Database (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed graph database; displays relationships between data |
| **Serverless?** | Managed |
| **Security** | IAM, VPC, KMS encryption *(gk)* |
| **Resiliency / HA** | Highly available across **3 AZ**, up to **15 read replicas** |
| **Performance** | Stores billions of relations, queries the graph with millisecond latency |
| **Cost model** | Pay for instance size + storage *(gk)* |
| **Integrates with** | Neptune Streams → S3, OpenSearch, ElastiCache (sync/replicate data) |

## Key concepts

| Concept | Detail |
|---|---|
| **Neptune Streams** | Real-time, ordered, no-duplicate change log of graph data, accessible via HTTP REST API |
| **Use cases** | Knowledge graphs (Wikipedia), fraud detection, recommendation engines, social networking |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "highly connected data", "social network graph", "friends of friends" | Purpose-built graph database for complex relationship queries |
| "fraud detection using relationships", "recommendation engine" | Graph traversal use case |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Key-value lookups, simple NoSQL" | Neptune is optimized for graph traversal, not simple KV | DynamoDB |
| "Free-text / unstructured search" | Neptune is not a search engine | OpenSearch |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| HA AZs | **3 AZ** | Fully managed replication |
| Max read replicas | **15** | Same figure quoted for Aurora *(gk)* |
| Query latency | **Milliseconds** | Even across billions of relations |
