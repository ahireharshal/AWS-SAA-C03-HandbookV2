# Domain 3: Design High-Performing Architectures (24%)

Covers storage/compute/database/network performance and data ingestion & transformation. This is the largest domain by service count. See [scenario-index.md](../scenario-index.md) for the full scenario→service lookup and [numbers-masterlist.md](../numbers-masterlist.md) for every hard number.

## Services in this domain

| Service | Purpose | When to use | Full details |
|---|---|---|---|
| **Amazon VPC** | Isolated virtual network: subnets, routing, gateways, SG/NACL, endpoints | Any workload needing network isolation, private/public subnet separation | [link](../services/domain-1-secure/vpc.md) |
| **Amazon RDS** | Managed relational (SQL) database | Standard SQL engines, need Multi-AZ DR or Read Replicas | [link](../services/domain-2-resilient/rds.md) |
| **Amazon Aurora** | AWS cloud-optimized relational database (MySQL/Postgres-compatible) | Need higher performance/HA/global DR than standard RDS engines | [link](../services/domain-2-resilient/aurora.md) |
| **AWS Lambda** | Serverless function compute | Event-driven short-lived code execution, no server management | [link](../services/domain-3-performing/lambda.md) |
| **Amazon EC2** | Rent configurable virtual machines (IaaS) | Need full OS control, custom instance family, or placement-group-level network/HA control | [link](../services/domain-3-performing/ec2.md) |
| **Amazon EBS** | Network-attached block storage for EC2 | Persistent, AZ-local block storage, tunable IOPS/throughput | [link](../services/domain-3-performing/ebs.md) |
| **Amazon ElastiCache** | Managed in-memory cache (Redis/Memcached) | Sub-ms caching, session store, reduce DB read load | [link](../services/domain-3-performing/elasticache.md) |
| **Amazon S3** | Object storage, virtually unlimited scale | Static assets, data lake, backups, archival via storage classes | [link](../services/domain-3-performing/s3.md) |
| **Amazon CloudFront** | CDN — edge-caches content globally | Global low-latency delivery of static/dynamic HTTP content | [link](../services/domain-3-performing/cloudfront.md) |
| **AWS Global Accelerator** | Anycast IP routing over AWS backbone | Static IPs, non-HTTP (TCP/UDP), fast deterministic failover | [link](../services/domain-3-performing/global-accelerator.md) |
| **Amazon EFS** | Managed multi-AZ NFS file system | Shared POSIX file storage across many Linux EC2 instances | [link](../services/domain-3-performing/efs.md) |
| **Amazon FSx** | Managed 3rd-party file systems (Windows/Lustre/ONTAP/OpenZFS) | Windows SMB shares, HPC/ML workloads, NetApp/ZFS lift-and-shift | [link](../services/domain-3-performing/fsx.md) |
| **Amazon ECS** | AWS-native container orchestration | Run Docker containers, EC2 or Fargate launch type | [link](../services/domain-3-performing/ecs.md) |
| **Amazon EKS** | Managed Kubernetes | Migrate/run Kubernetes workloads with cloud portability | [link](../services/domain-3-performing/eks.md) |
| **AWS Fargate** | Serverless container compute | Run ECS/EKS containers with zero EC2 instance management | [link](../services/domain-3-performing/fargate.md) |
| **Amazon ECR** | Private container image registry | Store/scan/version Docker images, integrated with ECS | [link](../services/domain-3-performing/ecr.md) |
| **AWS Elastic Beanstalk** | Developer-centric PaaS for app deployment | Quick deploy of code onto managed EC2/ASG/ELB/RDS stack | [link](../services/domain-3-performing/elastic-beanstalk.md) |
| **Amazon DynamoDB** | Serverless NoSQL key-value/document DB | Millisecond-latency serverless apps, session stores | [link](../services/domain-3-performing/dynamodb.md) |
| **Amazon DocumentDB** | MongoDB-compatible managed document DB | Migrating/running MongoDB workloads | [link](../services/domain-3-performing/documentdb.md) |
| **Amazon Neptune** | Managed graph database | Highly connected data, relationship queries | [link](../services/domain-3-performing/neptune.md) |
| **Amazon Keyspaces** | Managed Cassandra-compatible DB | Existing Cassandra workloads, CQL | [link](../services/domain-3-performing/keyspaces.md) |
| **Amazon QLDB** | Immutable ledger database | Cryptographically verifiable audit trail | [link](../services/domain-3-performing/qldb.md) |
| **Amazon Redshift** | Columnar OLAP data warehouse | PB-scale SQL analytics/BI | [link](../services/domain-3-performing/redshift.md) |
| **Amazon Athena** | Serverless SQL query over S3 | Ad-hoc SQL on S3, pay-per-TB-scanned, log analytics | [link](../services/domain-3-performing/athena.md) |
| **Amazon EMR** | Managed Hadoop/Spark clusters | Custom big data processing, large-scale batch jobs | [link](../services/domain-3-performing/emr.md) |
| **AWS Glue** | Serverless ETL + Data Catalog | Prepare/transform data, shared metadata catalog | [link](../services/domain-3-performing/glue.md) |
| **Amazon QuickSight** | Serverless BI/visualization | Interactive dashboards, embeddable analytics | [link](../services/domain-3-performing/quicksight.md) |
| **Amazon MSK** | Managed Apache Kafka | Kafka-compatible streaming, existing Kafka workloads | [link](../services/domain-3-performing/msk.md) |
| **Amazon OpenSearch Service** | Search & log analytics | Free-text/partial-match search, log dashboards | [link](../services/domain-3-performing/opensearch.md) |
| **Amazon Kinesis** | Real-time streaming family | Ingestion (Data Streams), delivery (Firehose), processing (Flink) | [link](../services/domain-3-performing/kinesis.md) |
| **Amazon CloudWatch** | Metrics, alarms, dashboards, logs | Performance monitoring, alerting, log analysis | [link](../services/domain-3-performing/cloudwatch.md) |
| **AWS Transit Gateway** | Hub-and-spoke transitive connectivity for many VPCs | Connecting thousands of VPCs, multicast/ECMP | [link](../services/domain-3-performing/transit-gateway.md) |
| **AWS Direct Connect** | Dedicated private physical connection to AWS | Large, consistent, low-cost-at-scale hybrid data transfer | [link](../services/domain-3-performing/direct-connect.md) |
| **AWS Site-to-Site VPN & Client VPN** | Encrypted tunnels over the public internet | Fast setup, DX backup, individual remote user access | [link](../services/domain-3-performing/site-to-site-vpn.md) |

## Commonly Confused Services

### S3 vs EBS vs EFS vs FSx

| Service | Type | Attach model | Full details |
|---|---|---|---|
| [Amazon S3](../services/domain-3-performing/s3.md) | Object storage | Accessed via API/HTTP, unlimited scale | [link](../services/domain-3-performing/s3.md) |
| [Amazon EBS](../services/domain-3-performing/ebs.md) | Block storage | One instance at a time (Multi-Attach for select types) | [link](../services/domain-3-performing/ebs.md) |
| [Amazon EFS](../services/domain-3-performing/efs.md) | File storage (NFS/POSIX) | Many Linux instances, multi-AZ | [link](../services/domain-3-performing/efs.md) |
| [Amazon FSx](../services/domain-3-performing/fsx.md) | File storage (SMB/Lustre/ONTAP/ZFS) | Windows shares, HPC, NetApp lift-and-shift | [link](../services/domain-3-performing/fsx.md) |

> **Decision Rule:** Single-instance block device → EBS. Shared POSIX file system across many Linux instances → EFS. Windows SMB or HPC-scale parallel file system → FSx. Object storage at any scale, accessed over HTTP(S) → S3.

### EBS gp3 vs io2

| Feature | gp3 | io2 Block Express |
|---|---|---|
| Baseline | 3,000 IOPS / 125 MiB/s | Ratio-based, up to 256,000 IOPS |
| IOPS/throughput scaling | Independent of size | Independent of size |
| Best for | General-purpose workloads, cost-sensitive | Mission-critical DBs needing sustained extreme IOPS |
| Full details | [ebs.md](../services/domain-3-performing/ebs.md) | [ebs.md](../services/domain-3-performing/ebs.md) |

> **Decision Rule:** Default to gp3 unless the scenario explicitly demands sustained sub-millisecond latency or IOPS far beyond gp3's ceiling — then io2 Block Express.

### ECS vs EKS vs Lambda vs Fargate

| Service | Orchestration model | Best for | Full details |
|---|---|---|---|
| [Amazon ECS](../services/domain-3-performing/ecs.md) | AWS-proprietary | Simpler container orchestration on AWS | [link](../services/domain-3-performing/ecs.md) |
| [Amazon EKS](../services/domain-3-performing/eks.md) | Kubernetes | Cloud-portable/existing Kubernetes workloads | [link](../services/domain-3-performing/eks.md) |
| [AWS Fargate](../services/domain-3-performing/fargate.md) | Serverless launch type for ECS/EKS | Zero EC2/instance management | [link](../services/domain-3-performing/fargate.md) |
| [AWS Lambda](../services/domain-3-performing/lambda.md) | Function-as-a-Service | Short (<15 min), event-driven code, no containers | [link](../services/domain-3-performing/lambda.md) |

> **Decision Rule:** Need Kubernetes portability → EKS. AWS-native orchestration without K8s complexity → ECS. Either one, want zero server management → add Fargate as the launch type. Simple short-lived event-driven logic, no container needed → Lambda.

### DynamoDB vs RDS/Aurora

| Feature | DynamoDB | RDS / Aurora |
|---|---|---|
| Model | NoSQL key-value/document | Relational (SQL), joins/transactions |
| Latency | Single-digit ms, DAX for microseconds | ms-range, depends on engine/indexing |
| Scaling | Seamless horizontal, on-demand or provisioned+auto scaling | Vertical + read replicas |
| Full details | [dynamodb.md](../services/domain-3-performing/dynamodb.md) | [rds.md](../services/domain-2-resilient/rds.md) / [aurora.md](../services/domain-2-resilient/aurora.md) |

> **Decision Rule:** Need joins, complex transactions, or existing relational schema → RDS/Aurora. Need massive horizontal scale, simple access patterns, serverless ops → DynamoDB.

### Kinesis vs SQS

| Feature | Kinesis Data Streams | SQS |
|---|---|---|
| Model | Sharded, ordered stream, replayable | Point-to-point queue, consumed once |
| Consumers | Multiple, independent, can replay | One logical consumer group per queue |
| Best for | Real-time analytics/ingestion pipelines | Simple decoupling/buffering |
| Full details | [kinesis.md](../services/domain-3-performing/kinesis.md) | [sqs.md](../services/domain-2-resilient/sqs.md) |

> **Decision Rule:** Need ordered replay by multiple independent consumers or real-time analytics → Kinesis. Simple decouple-and-delete-once semantics → SQS.

## Architecture Diagrams

Multi-service reference patterns that don't belong to a single service file:

![Adding a public serverless REST API: CloudFront (OAC) → API Gateway → Lambda → DynamoDB, with DAX as a caching layer.](../assets/domain-3-performing/serverless-public-rest-api-pattern.png)
*Source: course slide 501.*

![User Welcome email flow: the serverless REST API pattern above, extended with a DynamoDB Stream invoking a Lambda that sends email via SES.](../assets/domain-3-performing/serverless-user-welcome-email-flow.png)
*Source: course slide 503.*

![Thumbnail Generation flow: photo upload to S3 (via Transfer Acceleration) triggers a Lambda that writes a thumbnail back to S3 and optionally notifies via SQS/SNS.](../assets/domain-3-performing/serverless-thumbnail-generation-flow.png)
*Source: course slide 504.*

![Microservices environment: Route 53 routing to independent service stacks (ELB+ECS, API Gateway+Lambda, ELB+EC2 Auto Scaling), each with its own data store.](../assets/domain-3-performing/microservices-environment-pattern.png)
*Source: course slide 507.*

![Big Data ingestion pipeline: IoT devices → Kinesis Data Streams → Firehose → S3, queried by Athena and loaded into Redshift/QuickSight for reporting.](../assets/domain-3-performing/big-data-ingestion-pipeline.png)
*Source: course slide 558 — spans Kinesis, Firehose, S3, Athena, Lambda, Redshift, and QuickSight.*

## Coverage gaps

See [../README.md](../README.md#coverage-gap-analysis) for the full cross-check against the SAA-C03 service checklist.
