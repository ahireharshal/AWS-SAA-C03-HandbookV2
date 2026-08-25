# Amazon Keyspaces — Database (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Managed Apache Cassandra-compatible database (uses CQL — Cassandra Query Language) |
| **Serverless?** | Serverless, fully managed |
| **Security** | Encryption, IAM *(gk)* |
| **Resiliency / HA** | Tables replicated **3 times** across multiple AZ |
| **Performance** | Single-digit millisecond latency at any scale, thousands of requests per second |
| **Cost model** | On-demand mode or provisioned mode with auto-scaling |
| **Integrates with** | IoT pipelines, time-series ingestion |

## Key concepts

| Concept | Detail |
|---|---|
| **Backup / PITR** | Point-in-time recovery up to **35 days** |
| **Use cases** | IoT device info, time-series data |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "existing Cassandra workload", "CQL" | Managed Cassandra-compatible service, avoids self-managing Cassandra cluster |
| "IoT devices, single-digit millisecond at scale" | Purpose-built for high-scale time-series/IoT NoSQL |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "NoSQL, JSON documents" (not Cassandra) | Keyspaces is Cassandra-specific (CQL), not JSON document model | DynamoDB |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Replication factor | **3x** across multiple AZ | Automatic |
| PITR retention | Up to **35 days** | Same pattern as DynamoDB |

## Exam key points

- The single distinguishing keyword is CQL/Cassandra — if the question mentions migrating an existing Cassandra workload or using Cassandra Query Language, it's Keyspaces even though the rest of the profile (serverless, single-digit ms, on-demand/provisioned+autoscaling, 35-day PITR) looks just like DynamoDB.
- Keyspaces is a wide-column/Cassandra data model, not a JSON document model — a "NoSQL with JSON documents" clue points to DynamoDB instead, not Keyspaces.
- Data is automatically replicated 3x across multiple AZs with no configuration required, same durability story as DynamoDB.

## Real-world use case

A company running a self-managed Apache Cassandra cluster for IoT sensor time-series data wants to stop patching and scaling Cassandra nodes manually; migrating to Amazon Keyspaces keeps their existing CQL application code and drivers unchanged while AWS manages replication, scaling, and backups.
