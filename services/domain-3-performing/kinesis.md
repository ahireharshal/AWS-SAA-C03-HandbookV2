# Amazon Kinesis — Analytics/Streaming (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Real-time data streaming/ingestion family of services |
| **Serverless?** | Managed / serverless depending on component |
| **Security** | TLS in-flight encryption, KMS at-rest encryption |
| **Resiliency / HA** | Data replicated across multiple AZ within a region *(gk)* |
| **Performance** | Shard-based scaling (Data Streams); Firehose delivers near-real-time (as fast as **1 minute**) |
| **Cost model** | Pay per shard-hour / data volume (Data Streams); pay per data volume ingested (Firehose) *(gk)* |
| **Integrates with** | Lambda, S3, Redshift, OpenSearch, Kinesis Data Analytics/Managed Service for Apache Flink, IoT Core |

## Kinesis family

| Component | Purpose |
|---|---|
| **Kinesis Data Streams** | Real-time data collection with Shards; consumers poll data (Lambda, EC2, KDA) |
| **Kinesis Data Firehose** | Near-real-time delivery to S3/Redshift/OpenSearch (batched, e.g. every **1 minute**); can invoke Lambda for transformation; fully managed, no shard management |
| **Amazon Managed Service for Apache Flink** (formerly Kinesis Data Analytics for Apache Flink) | Process/transform data streams in real time using Flink (Java/Scala/SQL); reads from Kinesis Data Streams or MSK; does **not** read from Data Firehose |
| **Kinesis Video Streams** | Ingest/process video streams *(gk — not detailed in this slide range)* |

## Key concepts

| Concept | Detail |
|---|---|
| **Shards** | Unit of throughput/parallelism for Data Streams; shard splitting & merging supported |
| **Message size limit** | **1 MB** per record |
| **Big Data ingestion pipeline pattern** | IoT devices → Kinesis Data Streams → Kinesis Data Firehose → S3 (ingestion bucket, every **1 minute**) → S3 event → SQS (optional) → Lambda → Athena → S3 (reporting bucket) → QuickSight/Redshift Serverless |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "real-time data collection", "custom consumer processing order matters" | Kinesis Data Streams — ordered, replayable, multiple consumers |
| "near real-time delivery to S3/Redshift with minimal code" | Kinesis Data Firehose — fully managed delivery, buffering, optional Lambda transform |
| "real-time stream transformation with Flink/SQL" | Managed Service for Apache Flink |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Simple decoupling of two application components, need message deletion after processing, ordering not critical" | Kinesis retains data for replay by multiple consumers; SQS is simpler point-to-point queue | SQS |
| "Need Kafka ecosystem compatibility / migrate existing Kafka app" | Kinesis is a proprietary AWS API, not Kafka-compatible | Amazon MSK |
| "Just need to land streaming data in S3 with zero custom consumer code" | Data Streams requires you to write/manage consumers | Kinesis Data Firehose |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Message size limit | **1 MB** | Data Streams |
| Firehose delivery latency | As low as **1 minute** | Near-real-time batch delivery to S3 |
