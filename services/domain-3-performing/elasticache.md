# Amazon ElastiCache — Database/Cache (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Managed in-memory database (Redis or Memcached) for high-performance, low-latency caching that reduces read load off primary databases and helps applications become stateless |
| **Serverless?** | Managed (AWS handles OS maintenance/patching, setup, configuration, monitoring, failure recovery, backups) |
| **Security** | Redis: IAM Authentication supported; Redis AUTH (password/token) as extra layer on top of Security Groups; supports SSL in-flight encryption; Memcached: SASL-based authentication (advanced); IAM policies on ElastiCache apply only to AWS API-level security, not data access |
| **Resiliency / HA** | Redis: Multi-AZ with Auto-Failover, Read Replicas for HA and read scaling, data durability via AOF persistence, backup and restore; Memcached: multi-node sharding (partitioning) but **no** replication/HA, non-persistent, backup and restore available (Serverless) |
| **Performance** | In-memory, sub-millisecond-class latency; Redis: multi-AZ replication + sharding, supports Sets and Sorted Sets; Memcached: multi-threaded architecture, horizontal sharding across nodes |
| **Cost model** | Pay for node hours/type; reduces load (and therefore cost) on backend databases; requires heavy application code changes to adopt |
| **Integrates with** | RDS/Aurora (DB cache pattern), any stateful app needing shared session storage, CloudWatch |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "millisecond/in-memory cache", "reduce read load on database" | ElastiCache is purpose-built in-memory cache sitting in front of a DB |
| "store user session data so any app instance can retrieve it", "stateless application tier" | ElastiCache Session Store pattern — write once, retrieve from any instance |
| "real-time gaming leaderboard", "ranked/sorted data structure" | Redis Sorted Sets guarantee uniqueness + real-time ordering |
| "need Multi-AZ auto-failover cache with replication" | Redis supports Multi-AZ, Auto-Failover, Read Replicas |
| "need simple, multi-threaded, sharded cache, no persistence needed" | Memcached: multi-threaded, sharding, non-persistent, simpler model |
| "cache invalidation strategy, avoid stale data on writes" | Write-Through pattern updates cache on every DB write |
| "cache all read data, tolerate some staleness" | Lazy Loading pattern caches on read, can go stale until TTL/invalidation |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Need to cache DynamoDB reads specifically | ElastiCache is general-purpose; DynamoDB has its own dedicated microsecond cache | DynamoDB Accelerator (DAX) *(gk)* |
| Want a managed cache with zero application code changes | ElastiCache "involves heavy application code changes" per architecture (app must be cache-aware) | N/A — accept the code changes, or use DAX for DynamoDB-only caching *(gk)* |
| Need durable persistent storage as the system of record | Memcached is non-persistent; even Redis persistence (AOF) is meant as a cache layer, not primary datastore | RDS / Aurora / DynamoDB |
| Want automatic HA/failover replication with minimal setup | Memcached has **no** replication/HA — only sharding | Redis (Multi-AZ with Auto-Failover) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Redis persistence mechanism | AOF (Append Only File) | Durability for data recovery |
| Memcached architecture | Multi-threaded, multi-node sharding | No replication |
| Redis HA mechanism | Multi-AZ + Auto-Failover + Read Replicas | — |
| Cache patterns | Lazy Loading, Write-Through, Session Store | See "When to use" |

## Exam key points

- ElastiCache vs DAX: ElastiCache is a general-purpose cache in front of any database (commonly RDS/Aurora); DAX caches DynamoDB reads specifically, at microsecond latency.
- Redis vs Memcached: Redis supports Multi-AZ auto-failover, read replicas, AOF persistence, and rich data structures (Sorted Sets); Memcached only shards across nodes with no replication/HA and no persistence — pick Redis whenever HA or durability matters.
- Adopting ElastiCache is not a transparent drop-in — it requires application code changes to become cache-aware; a scenario expecting zero code changes is a red flag.
- Redis Sorted Sets are the standard answer for real-time leaderboard/ranking requirements.
- IAM on ElastiCache secures only the AWS API layer, not data-plane access — that's Redis AUTH/IAM Auth or Memcached SASL.

## Real-world use case

A mobile game uses ElastiCache for Redis Sorted Sets to maintain a real-time global leaderboard, guaranteeing both uniqueness of entries and correct real-time ranking as scores are updated.
