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

## Exam key points

- Neptune vs DynamoDB: the tell is "relationships/connections between records" (friends-of-friends, fraud rings, recommendation paths) — DynamoDB is fast at key-value lookups but does not efficiently traverse many-hop relationships the way a graph database does.
- Neptune vs OpenSearch: Neptune is not a search engine — free-text or partial-match search over unstructured content is OpenSearch's job, not Neptune's, even though both can sit "next to" a primary database.
- Neptune Streams exposes an ordered, no-duplicate, real-time change log via HTTP REST — the pattern to know for syncing graph changes out to S3, OpenSearch, or ElastiCache.
- HA is 3 AZs with up to 15 read replicas, mirroring the same numbers quoted for Aurora — easy to mix up on a numeric question.

## Real-world use case

A social network needs to answer "friends of friends who also like X" queries and detect fraud rings based on shared payment methods or devices; Neptune models users, connections, and transactions as a graph so these multi-hop relationship queries run in milliseconds instead of requiring expensive multi-table joins in a relational database.
