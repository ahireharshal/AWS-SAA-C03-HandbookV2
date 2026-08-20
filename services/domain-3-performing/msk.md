# Amazon MSK — Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed Apache Kafka on AWS — alternative to Amazon Kinesis |
| **Serverless?** | Managed (provisioned) or MSK Serverless (no capacity management) |
| **Security** | VPC deployment, PLAINTEXT or TLS in-flight encryption, KMS at-rest encryption |
| **Resiliency / HA** | Multi-AZ (up to **3** for HA), automatic recovery from common Kafka failures |
| **Performance** | MSK creates/manages Kafka broker and Zookeeper nodes; data stored on EBS volumes for as long as needed |
| **Cost model** | Provisioned: pay for broker instances + storage; Serverless: pay for use |
| **Integrates with** | Kinesis Data Analytics for Apache Flink, Glue Streaming ETL, Lambda, EC2/ECS/EKS consumers |

## Key concepts

| Concept | Detail |
|---|---|
| **MSK Serverless** | Run Kafka without managing capacity; auto-provisions compute & storage |
| **Consumers** | Kinesis Data Analytics for Apache Flink, Glue Streaming ETL (Spark), Lambda, apps on EC2/ECS/EKS |

## Kinesis Data Streams vs. Amazon MSK

| Attribute | Kinesis Data Streams | Amazon MSK |
|---|---|---|
| Message size limit | **1 MB** | **1 MB** default, configurable higher (e.g. **10 MB**) |
| Unit of parallelism | Shards | Kafka Topics with Partitions |
| Scaling | Shard splitting & merging | Can only add partitions to a topic |
| In-flight encryption | TLS | PLAINTEXT or TLS |
| At-rest encryption | KMS | KMS |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "existing Kafka workload / migrate Kafka to AWS" | MSK is managed Kafka, avoids re-architecting to Kinesis |
| "need Kafka ecosystem tools (Kafka Connect, Streams API)" | MSK is Kafka-compatible, Kinesis is proprietary |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Want simplest fully AWS-native streaming with no broker management" | MSK still involves broker-level cluster concepts (even Serverless); Kinesis is simpler for AWS-native use | Kinesis Data Streams |
| "Need to deliver stream directly to S3/Redshift/OpenSearch with buffering, no custom consumer code" | MSK requires custom consumers; delivery-to-destination is not built-in | Kinesis Data Firehose |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Multi-AZ HA | Up to **3 AZ** | Cluster deployed in your VPC |
| Default message size | **1 MB** | Configurable higher, e.g. **10 MB** |
