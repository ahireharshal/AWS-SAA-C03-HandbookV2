# Domain 4: Design Cost-Optimized Architectures (20%)

Covers cost-optimized storage, compute, database, and network architectures. See [scenario-index.md](../scenario-index.md) for the full scenario→service lookup and [numbers-masterlist.md](../numbers-masterlist.md) for every hard number.

## Services in this domain

| Service | Purpose | When to use | Full details |
|---|---|---|---|
| **Amazon RDS** | Managed relational (SQL) database | Standard SQL engines, need Multi-AZ DR or Read Replicas | [link](../services/domain-2-resilient/rds.md) |
| **Amazon Aurora** | AWS cloud-optimized relational database | Higher performance/HA/global DR than standard RDS engines | [link](../services/domain-2-resilient/aurora.md) |
| **AWS Lambda** | Serverless function compute | Event-driven short-lived code, no idle-server cost | [link](../services/domain-3-performing/lambda.md) |
| **AWS Transit Gateway** | Hub-and-spoke transitive connectivity for many VPCs | Connecting thousands of VPCs, multicast/ECMP | [link](../services/domain-3-performing/transit-gateway.md) |
| **AWS Direct Connect** | Dedicated private physical connection to AWS | Large, consistent, low-cost-at-scale hybrid data transfer | [link](../services/domain-3-performing/direct-connect.md) |
| **AWS Site-to-Site VPN & Client VPN** | Encrypted tunnels over the public internet | Fast setup, DX backup, individual remote user access | [link](../services/domain-3-performing/site-to-site-vpn.md) |
| **AWS Storage Gateway** | Hybrid on-prem-to-cloud storage bridge | NFS/SMB/iSCSI/VTL access to S3-backed storage on-prem | [link](../services/domain-4-cost/storage-gateway.md) |
| **AWS Data Pipeline & Data Exchange** | Legacy orchestration / third-party data marketplace | Scheduled data movement (legacy) or subscribing to external datasets | [link](../services/domain-4-cost/data-pipeline.md) |
| **AWS Database Migration Service** | Migrate databases to AWS with source staying online | Homogeneous or heterogeneous (with SCT) DB migrations | [link](../services/domain-4-cost/dms.md) |
| **AWS DataSync** | Bulk file transfer/sync between on-prem and AWS storage | Ongoing or one-time large file-based transfers with verification | [link](../services/domain-4-cost/datasync.md) |
| **AWS Transfer Family** | Managed SFTP/FTPS/FTP/AS2 endpoint into S3/EFS | Partner file-transfer workflows without rewriting client protocols | [link](../services/domain-4-cost/transfer-family.md) |
| **AWS Snow Family** | Physical devices for large-scale offline data transfer | Petabyte-scale migration where network transfer is too slow | [link](../services/domain-4-cost/snow-family.md) |
| **Migration Services Overview** | Discovery (ADS), lift-and-shift (MGN), tracking (Migration Hub) | Planning and executing whole-server migration projects | [link](../services/domain-4-cost/migration-services-overview.md) |
| **Hybrid/Edge Compute** | Outposts (on-prem), Wavelength (5G edge), Local Zones (metro) | Extending AWS to specific physical/latency-sensitive locations | [link](../services/domain-4-cost/hybrid-edge-compute.md) |
| **Cost Management Tools** | Cost Explorer, Budgets, Cost Anomaly Detection, CUR, tagging | Visualizing, forecasting, and alerting on AWS spend | [link](../services/domain-4-cost/cost-management-tools.md) |
| **Compute Purchasing Options** | On-Demand/RI/Savings Plans/Spot pricing models | Matching EC2 pricing model to workload predictability | [link](../services/domain-4-cost/compute-purchasing-options.md) |
| **AWS Trusted Advisor** | Account-wide best-practice checks across 6 categories | Quick health check for cost, security, performance, fault tolerance | [link](../services/domain-4-cost/trusted-advisor.md) |
| **AWS Compute Optimizer** | ML-based right-sizing recommendations | Right-sizing over/under-provisioned compute resources | [link](../services/domain-4-cost/compute-optimizer.md) |
| **AWS License Manager** | Track/enforce BYOL software license compliance | Managing license usage across AWS and on-premises | [link](../services/domain-4-cost/license-manager.md) |

## Commonly Confused Services

### Reserved Instances vs Savings Plans vs Spot Instances

| Option | Discount (up to) | Commitment | Best for | Full details |
|---|---|---|---|---|
| On-Demand | 0% (baseline) | None | Unpredictable, short-term workloads | [compute-purchasing-options.md](../services/domain-4-cost/compute-purchasing-options.md) |
| Reserved Instances | ~72% *(gk)* | 1 or 3 years, specific instance family/region | Steady-state, predictable, known instance type | [compute-purchasing-options.md](../services/domain-4-cost/compute-purchasing-options.md) |
| Savings Plans (Compute) | High, flexible | 1 or 3 years, $/hour commitment | Predictable spend but need flexibility across instance families/regions/Fargate/Lambda | [compute-purchasing-options.md](../services/domain-4-cost/compute-purchasing-options.md) |
| Spot Instances | ~90% *(gk)* | None (2-min interruption notice) | Fault-tolerant, interruptible, batch/stateless workloads | [compute-purchasing-options.md](../services/domain-4-cost/compute-purchasing-options.md) |

> **Decision Rule:** Steady-state + known instance family/region → Reserved Instances (deepest discount but least flexible). Steady-state + need flexibility → Compute Savings Plans. Interruption-tolerant, cost-above-all → Spot. No commitment possible → On-Demand.

### S3 Storage Classes

| Class | Access pattern | Min duration | Full details |
|---|---|---|---|
| Standard | Frequent access | None | [s3.md](../services/domain-3-performing/s3.md) |
| Intelligent-Tiering | Unknown/changing access | None | [s3.md](../services/domain-3-performing/s3.md) |
| Standard-IA / One Zone-IA | Infrequent access, ms retrieval | 30 days | [s3.md](../services/domain-3-performing/s3.md) |
| Glacier Instant Retrieval | Archive, ms retrieval | 90 days | [s3.md](../services/domain-3-performing/s3.md) |
| Glacier Flexible Retrieval | Archive, minutes-hours retrieval | 90 days | [s3.md](../services/domain-3-performing/s3.md) |
| Glacier Deep Archive | Archive, 12-48 hr retrieval | 180 days | [s3.md](../services/domain-3-performing/s3.md) |

> **Decision Rule:** Unknown/changing access pattern and want automatic cost optimization with no retrieval fee risk → Intelligent-Tiering. Known infrequent access with ms retrieval → Standard-IA. Deepest archival, retrieval time not a concern, lowest cost → Glacier Deep Archive.

### NAT Gateway vs VPC Endpoint (cost angle)

| Option | Cost driver | Full details |
|---|---|---|
| NAT Gateway | Hourly charge + per-GB data processing, for **any** internet-bound traffic | [vpc.md](../services/domain-1-secure/vpc.md) |
| VPC Endpoint (Gateway, for S3/DynamoDB) | **Free** | [vpc.md](../services/domain-1-secure/vpc.md) |
| VPC Endpoint (Interface/PrivateLink, other services) | Hourly + per-GB, but cheaper than NAT for that traffic | [vpc.md](../services/domain-1-secure/vpc.md) |

> **Decision Rule:** If private subnet resources only need to reach S3/DynamoDB, replace the NAT Gateway route with a free Gateway VPC Endpoint — a classic cost-optimization answer. For other AWS services reachable via PrivateLink, an Interface Endpoint still usually beats routing that traffic through a NAT Gateway.

### Site-to-Site VPN vs Direct Connect

| Feature | Site-to-Site VPN | Direct Connect | Full details |
|---|---|---|---|
| Setup time | Minutes-hours | Typically **> 1 month** | [site-to-site-vpn.md](../services/domain-3-performing/site-to-site-vpn.md) / [direct-connect.md](../services/domain-3-performing/direct-connect.md) |
| Path | Public internet (encrypted) | Dedicated private physical line | — |
| Cost at scale | Cheaper for lower/variable volume | Lower per-GB egress at high, consistent volume | — |
| Encryption | Native (IPsec) | Not by default (add VPN over DX for both private + encrypted) | — |

> **Decision Rule:** Need it fast or volume is low/variable → VPN. Large, consistent, sustained data transfer where per-GB egress cost dominates → Direct Connect. Need both privacy and encryption → Direct Connect + VPN combined.

## Coverage gaps

See [../README.md](../README.md#coverage-gap-analysis) for the full cross-check against the SAA-C03 service checklist.
