# Domain 2: Design Resilient Architectures (26%)

Covers loose coupling/decoupling, high availability/fault tolerance, disaster recovery, and workload visibility. See [scenario-index.md](../scenario-index.md) for the full scenario→service lookup and [numbers-masterlist.md](../numbers-masterlist.md) for every hard number.

## Services in this domain

| Service | Purpose | When to use | Full details |
|---|---|---|---|
| **Amazon API Gateway** | Managed REST/HTTP/WebSocket API front door | Expose Lambda/HTTP/AWS services as APIs with auth, throttling, caching | [link](../services/domain-2-resilient/api-gateway.md) |
| **Elastic Load Balancing** | Distribute traffic across multiple targets with health checks | Need a single DNS entry point, HA across AZs, and Layer 7/4/3 routing (ALB/NLB/GWLB) | [link](../services/domain-2-resilient/elb.md) |
| **EC2 Auto Scaling** | Automatically scale EC2 count to match load and replace unhealthy instances | Need horizontal scaling, self-healing, and cost-matched capacity to variable/predictable traffic | [link](../services/domain-2-resilient/ec2-auto-scaling.md) |
| **Amazon RDS** | Managed relational (SQL) database | Standard SQL engines, need Multi-AZ DR or Read Replicas | [link](../services/domain-2-resilient/rds.md) |
| **Amazon Aurora** | AWS cloud-optimized relational database (MySQL/Postgres-compatible) | Need higher performance/HA/global DR than standard RDS engines | [link](../services/domain-2-resilient/aurora.md) |
| **Amazon Route 53** | Managed Authoritative DNS + domain registrar | DNS routing policies, health-check-based failover, hybrid DNS | [link](../services/domain-2-resilient/route53.md) |
| **AWS Backup** | Centralized managed backup across AWS services | Unified backup plans, cross-region/account copy, compliance lock | [link](../services/domain-2-resilient/aws-backup.md) |
| **Amazon SQS** | Managed message queue for async decoupling | Buffer traffic spikes, decouple tiers, ordered processing (FIFO) | [link](../services/domain-2-resilient/sqs.md) |
| **Amazon SNS** | Pub/sub topic, one publish to many subscribers | Fan-out notifications, broadcast to multiple systems/SQS queues | [link](../services/domain-2-resilient/sns.md) |
| **Amazon EventBridge** | Serverless event bus with rules and schema registry | Route events from many AWS/SaaS sources, schedule tasks, cross-account event aggregation | [link](../services/domain-2-resilient/eventbridge.md) |
| **Amazon MQ** | Managed broker for open messaging protocols | Migrating legacy on-prem brokers (JMS/AMQP/MQTT/STOMP) without app rewrite | [link](../services/domain-2-resilient/amazon-mq.md) |
| **AWS Step Functions** | Serverless workflow orchestration (state machines) | Multi-step workflows with sequencing, parallelism, retries, human approval | [link](../services/domain-2-resilient/step-functions.md) |
| **AWS Lambda** | Serverless function compute | Event-driven short-lived code execution, no server management | [link](../services/domain-3-performing/lambda.md) |
| **AWS Machine Learning Services Overview** | Pre-built + custom ML services | Match task (vision/speech/text/search/forecast/fraud) to the right purpose-built API vs SageMaker for custom models | [link](../services/domain-2-resilient/machine-learning-services.md) |
| **AWS X-Ray** | Distributed tracing | Find latency/errors across microservices | [link](../services/domain-2-resilient/x-ray.md) |
| **Disaster Recovery Strategies** | Four DR patterns trading cost against RTO/RPO | Choosing a DR strategy based on downtime/data-loss tolerance and budget | [link](../services/domain-2-resilient/dr-strategies.md) |
| **AWS CloudFormation** | Declarative Infrastructure as Code | Reproducible, reviewable, multi-account/region infrastructure deployment | [link](../services/domain-2-resilient/cloudformation.md) |

## Commonly Confused Services

### SQS vs SNS vs EventBridge vs Kinesis

| Service | Model | Best for | Key limitation |
|---|---|---|---|
| [Amazon SQS](../services/domain-2-resilient/sqs.md) | Point-to-point queue | Buffering/decoupling, one consumer per message | No native fan-out; polling model |
| [Amazon SNS](../services/domain-2-resilient/sns.md) | Pub/sub topic | Broadcasting one event to many subscribers | No persistence — undelivered messages lost if subscriber down |
| [Amazon EventBridge](../services/domain-2-resilient/eventbridge.md) | Event bus + rules | Routing many AWS/SaaS event sources with filtering/schema registry | Heavier setup than a simple queue/topic |
| [Amazon Kinesis](../services/domain-3-performing/kinesis.md) | Sharded stream | Real-time ordered ingestion with replay by multiple consumers | Overkill for simple point-to-point decoupling |

> **Decision Rule:** Simple one-to-one buffering → SQS. One-to-many broadcast → SNS (or SNS+SQS fan-out for durable multi-consumer). Routing/filtering events from many heterogeneous sources → EventBridge. Ordered, replayable, high-throughput streaming → Kinesis.

### RDS Multi-AZ vs Read Replica

| Feature | Multi-AZ | Read Replica |
|---|---|---|
| Purpose | High availability / disaster recovery | Read scaling |
| Replication | Synchronous | Asynchronous |
| Queryable | No (standby not accessible) | Yes (SELECT-only) |
| Failover | Automatic (DNS flip to standby) | Manual promotion required |
| Full details | [rds.md](../services/domain-2-resilient/rds.md) | [rds.md](../services/domain-2-resilient/rds.md) |

> **Decision Rule:** "Disaster recovery" / "automatic failover" → Multi-AZ. "Offload read traffic" / "reporting without impacting production" → Read Replica. They are not substitutes for each other — a classic exam trap is picking Read Replica for HA.

### Aurora Replica vs RDS Read Replica

| Feature | Aurora Replica | RDS Read Replica |
|---|---|---|
| Replication lag | Sub-10ms typical | Seconds, workload-dependent |
| Failover | Automatic (< 30 sec), can be a failover target | Manual promotion only |
| Max count | 15 | 5 (most engines), 15 for Aurora |
| Full details | [aurora.md](../services/domain-2-resilient/aurora.md) | [rds.md](../services/domain-2-resilient/rds.md) |

> **Decision Rule:** If the scenario needs the replica to also serve as a fast automatic-failover target, that's an Aurora-specific capability RDS Read Replicas don't have.

### Backup & Restore vs Pilot Light vs Warm Standby vs Multi-Site Active/Active

| Strategy | RTO/RPO | Cost | Full details |
|---|---|---|---|
| Backup & Restore | Highest (hours) | Lowest | [dr-strategies.md](../services/domain-2-resilient/dr-strategies.md) |
| Pilot Light | High-medium | Low | [dr-strategies.md](../services/domain-2-resilient/dr-strategies.md) |
| Warm Standby | Medium-low | Medium | [dr-strategies.md](../services/domain-2-resilient/dr-strategies.md) |
| Multi-Site Active/Active | Lowest (near-zero) | Highest | [dr-strategies.md](../services/domain-2-resilient/dr-strategies.md) |

> **Decision Rule:** RTO/RPO and cost move together in the same order: **Multi-Site Active/Active < Warm Standby < Pilot Light < Backup & Restore** (fastest/most expensive to slowest/cheapest). Match the strategy to the budget and downtime tolerance stated in the scenario — don't over-provision resilience the question didn't ask for.

### ALB vs NLB vs GWLB

| Service | Layer | Best for | Full details |
|---|---|---|---|
| Application Load Balancer | L7 | Path/host-based routing, microservices | [elb.md](../services/domain-2-resilient/elb.md) |
| Network Load Balancer | L4 | Extreme performance, static IP, raw TCP/UDP | [elb.md](../services/domain-2-resilient/elb.md) |
| Gateway Load Balancer | L3 | Transparently chaining 3rd-party virtual appliances (firewalls/IDS) | [elb.md](../services/domain-2-resilient/elb.md) |

> **Decision Rule:** HTTP(S) routing by path/host → ALB. Millions of req/s, static IP, non-HTTP protocols → NLB. Inserting a security appliance transparently in the traffic path → GWLB.

## Architecture Diagrams

![Classic 3-tier web app: Route 53 → ELB (public subnet) → Auto Scaling EC2 (private subnet) → RDS + ElastiCache (data subnet).](../assets/domain-2-resilient/web-app-3-tier-architecture.png)
*Source: course slide 260 — spans Route 53, ELB, EC2 Auto Scaling, RDS, and ElastiCache; see also [elb.md](../services/domain-2-resilient/elb.md).*

## Coverage gaps

See [../README.md](../README.md#coverage-gap-analysis) for the full cross-check against the SAA-C03 service checklist.
