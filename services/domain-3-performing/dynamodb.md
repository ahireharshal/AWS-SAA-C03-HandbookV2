# Amazon DynamoDB — Database (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | AWS proprietary, managed, serverless NoSQL database (JSON-like documents), millisecond latency |
| **Serverless?** | Fully serverless |
| **Security** | IAM for authN/authZ (no DB-level users), encryption at rest by default, TLS in transit |
| **Resiliency / HA** | Highly available, Multi-AZ by default, reads/writes decoupled; Global Tables for active-active multi-region |
| **Performance** | Single-digit millisecond latency; DAX cluster adds microsecond read latency (in-memory cache) |
| **Cost model** | Provisioned capacity (RCU/WCU, optional auto scaling) or On-Demand capacity (pay per request) |
| **Integrates with** | Lambda, Kinesis Data Streams, DynamoDB Streams, S3 (import/export), OpenSearch, Athena (federated query) |

## Key concepts

| Concept | Detail |
|---|---|
| **Partition key** | Determines item distribution across partitions; simple (PK only) or composite (PK + sort key) |
| **GSI (Global Secondary Index)** | Different partition/sort key than base table, own throughput, eventually consistent by default *(gk)* |
| **LSI (Local Secondary Index)** | Same partition key as base table, different sort key, must be created at table creation time *(gk)* |
| **Capacity modes** | Provisioned (with optional auto-scaling) or On-Demand |
| **DAX** | In-memory read cache for DynamoDB, microsecond latency, reduces read load |
| **DynamoDB Streams** | Time-ordered change log; integrates with Lambda or Kinesis Data Streams for event processing |
| **Global Tables** | Active-active, multi-region replication |
| **PITR** | Point-in-time restore, restores to a **new** table |
| **TTL** | Auto-expire items; used to replace ElastiCache as a session store |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "serverless application", "millisecond latency NoSQL" | Purpose-built serverless key-value/document store |
| "rapidly evolving schema" | Schema-less NoSQL, no migrations needed |
| "session state store", "TTL auto-expire" | TTL feature replaces ElastiCache for session data |
| "microsecond read latency for DynamoDB" | Add DAX cluster in front |
| "active-active multi-region database" | Global Tables |
| "event-driven processing on data changes" | DynamoDB Streams → Lambda / Kinesis |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need SQL joins / complex queries / reporting" | DynamoDB has no joins, no SQL | RDS / Aurora / Redshift |
| "Large objects (MBs), media files" | DynamoDB items capped at **400 KB**; not for big objects | S3 |
| "General-purpose cache, not tied to one DB" | DynamoDB is a source-of-truth DB, DAX only caches DynamoDB itself | ElastiCache |
| "Need ACID transactions across many relational tables with complex schema" | Relational integrity/joins not DynamoDB's strength | RDS / Aurora |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max item size | **400 KB** | Hard limit *(gk)* |
| Automated backup / PITR retention | Up to **35 days** | Restores to a new table |
| Aurora Global (comparison) read instances per region | N/A | See Aurora file |
| DAX read latency | **Microsecond** | vs single-digit millisecond for DynamoDB direct reads |

## Exam key points

- DynamoDB vs RDS/Aurora: pick DynamoDB for massive horizontal scale, simple key-based access, serverless ops; pick RDS/Aurora when the scenario needs joins, complex transactions, or an existing relational schema.
- DAX caches DynamoDB only — for caching a different database (e.g. RDS), the answer is ElastiCache, not DAX.
- Max item size is a hard 400 KB — large objects/media belong in S3, not DynamoDB.
- GSI: different partition/sort key, own throughput, can be added anytime; LSI: same partition key, different sort key, must be created at table-creation time — a classic exam trap.
- TTL lets DynamoDB replace ElastiCache as a lightweight session store without standing up a separate cache cluster.
- PITR always restores into a brand-new table, never in place over the original.

## Real-world use case

A mobile gaming company stores player profiles and game state in DynamoDB for single-digit-millisecond latency at massive scale, adding a DAX cluster in front to serve the most frequently read leaderboard data at microsecond latency.

## Architecture Diagrams

![A serverless REST API (CloudFront -> API Gateway -> Lambda) reading and writing a DynamoDB Global Table for multi-region, active-active access.](../../assets/domain-3-performing/dynamodb-global-tables-serverless-flow.png)
*Source: course slide 502*
