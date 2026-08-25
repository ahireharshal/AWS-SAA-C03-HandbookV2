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

## Exam key points

- Kinesis vs SQS: Kinesis keeps data available for replay by multiple independent consumers (ordered, sharded); SQS is a point-to-point queue where a message is deleted once consumed — pick Kinesis whenever the question needs multiple consumers reading the same stream or reprocessing history.
- Kinesis vs MSK: Kinesis is a proprietary AWS API; if the question requires actual Kafka compatibility (Kafka Connect, existing Kafka client code), the answer is MSK, not Kinesis, even though both are "streaming."
- Data Streams requires you to write and manage consumers (Lambda, EC2, KDA); Firehose is the answer when the question wants zero custom consumer code and near-real-time delivery straight into S3/Redshift/OpenSearch.
- Managed Service for Apache Flink reads from Kinesis Data Streams or MSK, but NOT from Firehose — a detail that trips up "real-time SQL/Flink transform" questions if Firehose is in the chain.
- Record size limit is 1 MB per record on Data Streams — a common numeric-question trap.

## Real-world use case

A ride-hailing app ingests millions of GPS location pings per second from driver phones into a Kinesis Data Stream, where a Lambda consumer computes live ETA updates while a second, independent consumer archives raw pings to S3 via Firehose for later batch analytics — both consumers read the same stream without interfering with each other.

## Architecture Diagrams

![Kinesis Data Streams ingesting from producers (clickstreams, IoT, app logs) for real-time consumption by Lambda, EMR, Firehose, or Managed Service for Apache Flink.](../../assets/domain-3-performing/kinesis-data-streams-flow.png)
*Source: course slide 405*

![Firehose batching and optionally transforming records via Lambda before near-real-time delivery to S3, Redshift, OpenSearch, or a 3rd-party/HTTP destination.](../../assets/domain-3-performing/kinesis-data-firehose-flow.png)
*Source: course slide 408*
