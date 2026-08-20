# Numbers Masterlist

Every hard number across every service, grouped by category so numbers can be contrasted side by side. **Bold** = the value to memorize. `*(web)*` = pulled from current AWS documentation because the course slides did not state it (re-verify before exam day in case AWS has changed the limit/quota). `*(gk)*` = general AWS knowledge not explicit in the slides. Every row links back to the relevant service file.

See also: [scenario-index.md](scenario-index.md) for which-service decisions, and [README.md](README.md) for the full handbook index.

## Compute (EC2, Lambda, Containers, Beanstalk)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Amazon EC2](services/domain-3-performing/ec2.md) | Naming convention example | m5.2xlarge | m=class, 5=generation, 2xlarge=size |
| [Amazon EC2](services/domain-3-performing/ec2.md) | Cluster Placement Group network | **10 Gbps** | Same AZ, Enhanced Networking |
| [Amazon EC2](services/domain-3-performing/ec2.md) | Spread Placement Group limit | **7** instances per AZ per group | Different hardware |
| [Amazon EC2](services/domain-3-performing/ec2.md) | Partition Placement Group limit | **7** partitions per AZ | Scales to 100s of instances, spans multiple AZs |
| [Amazon EC2](services/domain-3-performing/ec2.md) | Elastic IP limit | **5** per account | Soft limit, increasable |
| [Amazon EC2](services/domain-3-performing/ec2.md) | EC2 Hibernate RAM size limit | **150 GB** | Must be less than this |
| [Amazon EC2](services/domain-3-performing/ec2.md) | EC2 Hibernate max duration | **60 days** | Cannot hibernate longer |
| [Amazon EC2](services/domain-3-performing/ec2.md) | Vertical scaling range | **0.5 GB**/**1** vCPU (t2.nano) to **12.3 TB**/**448** vCPUs (u-12tb1.metal) | Upper bound of vertical scaling |
| [Elastic Load Balancing](services/domain-2-resilient/elb.md) | LB generation years | CLB **2009**, ALB **2016**, NLB **2017**, GWLB **2020** | — |
| [Elastic Load Balancing](services/domain-2-resilient/elb.md) | Connection Draining / Deregistration Delay default | **300 seconds** | Range **1–3,600 seconds** |
| [Elastic Load Balancing](services/domain-2-resilient/elb.md) | GWLB protocol port | **6081** | GENEVE protocol |
| [Elastic Load Balancing](services/domain-2-resilient/elb.md) | Health check unhealthy signal | non-**200** response | — |
| [EC2 Auto Scaling](services/domain-2-resilient/ec2-auto-scaling.md) | Default scaling cooldown | **300 seconds** | — |
| [EC2 Auto Scaling](services/domain-2-resilient/ec2-auto-scaling.md) | Example target tracking value | **~40%** CPU | Illustrative |
| [EC2 Auto Scaling](services/domain-2-resilient/ec2-auto-scaling.md) | Example step scaling thresholds | CPU > **70%** → add **2**; CPU < **30%** → remove **1** | Illustrative |
| [EC2 Auto Scaling](services/domain-2-resilient/ec2-auto-scaling.md) | Example scheduled scaling | min capacity → **10** at **5 pm** Fridays | Illustrative |
| [EC2 Auto Scaling](services/domain-2-resilient/ec2-auto-scaling.md) | Example RequestCountPerTarget | **3** | Illustrative |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Memory allocation range | **128 MB – 10 GB** | 1 MB increments |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Max execution timeout | **900 seconds** (15 min) | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Environment variables size | **4 KB** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | /tmp disk capacity | **512 MB – 10 GB** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Default concurrency limit (per region) | **1,000** | Raisable via support ticket |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Deployment package (compressed) | **50 MB** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Deployment package (uncompressed) | **250 MB** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Free tier requests/month | **1,000,000** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Free tier compute | **400,000 GB-seconds**/month | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Price per 1M requests (post free tier) | **$0.20** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Price per 600,000 GB-seconds (post free tier) | **$1.00** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | Async retry window | Up to **6 hours** | Backoff **1 sec → max 5 min** |
| [AWS Lambda](services/domain-3-performing/lambda.md) | RDS Proxy failover time reduction | **66%** | |
| [AWS Lambda](services/domain-3-performing/lambda.md) | SnapStart performance improvement | Up to **10x** | Java, Python, .NET |
| [AWS Lambda](services/domain-3-performing/lambda.md) | CloudFront Functions max execution time | **< 1 ms** | vs Lambda@Edge **5–10 sec** |
| [AWS Lambda](services/domain-3-performing/lambda.md) | CloudFront Functions max memory | **2 MB** | vs Lambda@Edge **128 MB – 10 GB** |
| [AWS Lambda](services/domain-3-performing/lambda.md) | CloudFront Functions max package size | **10 KB** | vs Lambda@Edge **1 MB – 50 MB** |
| [AWS Elastic Beanstalk](services/domain-3-performing/elastic-beanstalk.md) | Service cost | **$0** | Pay only for underlying resources |

## Storage (S3, EBS, EFS, FSx, Storage Gateway, Snow Family)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Amazon EBS](services/domain-3-performing/ebs.md) | gp2/gp3 size range | **1 GiB – 16 TiB** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | gp3 baseline IOPS/throughput | **3,000 IOPS** / **125 MiB/s** | Increase to **16,000 IOPS** / **1,000 MiB/s** independently |
| [Amazon EBS](services/domain-3-performing/ebs.md) | gp2 burst IOPS | **3,000 IOPS** | Small volumes |
| [Amazon EBS](services/domain-3-performing/ebs.md) | gp2 IOPS ratio / max | **3 IOPS/GiB**, max **16,000 IOPS** at **5,334 GiB** | Size and IOPS linked |
| [Amazon EBS](services/domain-3-performing/ebs.md) | io1 size range | **4 GiB – 16 TiB** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | io1 max PIOPS | **64,000** (Nitro) / **32,000** (other) | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | io2 Block Express size range | **4 GiB – 64 TiB** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | io2 Block Express max PIOPS | **256,000** | Ratio **1,000:1** IOPS:GiB |
| [Amazon EBS](services/domain-3-performing/ebs.md) | HDD (st1/sc1) size range | **125 GiB – 16 TiB** | Not boot-capable |
| [Amazon EBS](services/domain-3-performing/ebs.md) | st1 max throughput/IOPS | **500 MiB/s** / **500 IOPS** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | sc1 max throughput/IOPS | **250 MiB/s** / **250 IOPS** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | EBS Multi-Attach instance limit | **16** instances | io1/io2 only, same AZ |
| [Amazon EBS](services/domain-3-performing/ebs.md) | Snapshot Archive savings | **75%** cheaper | Restore takes **24–72 hours** |
| [Amazon EBS](services/domain-3-performing/ebs.md) | Recycle Bin retention range | **1 day – 1 year** | — |
| [Amazon EBS](services/domain-3-performing/ebs.md) | EFS cost vs gp2 | ~**3x** | EFS more expensive |
| [Amazon EBS](services/domain-3-performing/ebs.md) | EFS storage tier savings | **90%+** | Via lifecycle policies |
| [Amazon EBS](services/domain-3-performing/ebs.md) | EFS Archive tier savings | **50%** cheaper | vs Standard |
| [Amazon S3](services/domain-3-performing/s3.md) | Durability (all storage classes) | **99.999999999%** (11 9's) | Across multiple AZs except One Zone-IA / S3 Express One Zone |
| [Amazon S3](services/domain-3-performing/s3.md) | Standard availability | **99.99%** | ~**53 min**/year downtime |
| [Amazon S3](services/domain-3-performing/s3.md) | Standard-IA availability | **99.9%** | |
| [Amazon S3](services/domain-3-performing/s3.md) | One Zone-IA availability | **99.5%** | Single AZ |
| [Amazon S3](services/domain-3-performing/s3.md) | Max object size | **5 TB** *(web)* | Slide text said 50TB — likely deck typo/OCR error; AWS docs say 5TB |
| [Amazon S3](services/domain-3-performing/s3.md) | Max single PUT size | **5 GB** | Must use multipart above this |
| [Amazon S3](services/domain-3-performing/s3.md) | Multipart upload recommended threshold | **> 100 MB** | Required above 5 GB |
| [Amazon S3](services/domain-3-performing/s3.md) | Max object tags | **10** | |
| [Amazon S3](services/domain-3-performing/s3.md) | PUT/COPY/POST/DELETE per prefix | **3,500** req/s | No limit on number of prefixes |
| [Amazon S3](services/domain-3-performing/s3.md) | GET/HEAD per prefix | **5,500** req/s | |
| [Amazon S3](services/domain-3-performing/s3.md) | Baseline request latency | **100–200 ms** | |
| [Amazon S3](services/domain-3-performing/s3.md) | Pre-signed URL expiry (Console) | **1–720 min** (12 hrs) | |
| [Amazon S3](services/domain-3-performing/s3.md) | Pre-signed URL expiry (CLI) | default **3,600 sec**, max **604,800 sec** (~168 hrs) | |
| [Amazon S3](services/domain-3-performing/s3.md) | Glacier Instant Retrieval min storage duration | **90 days** | Millisecond retrieval |
| [Amazon S3](services/domain-3-performing/s3.md) | Glacier Flexible Retrieval min storage duration | **90 days** | Expedited **1–5 min**, Standard **3–5 hrs**, Bulk **5–12 hrs** |
| [Amazon S3](services/domain-3-performing/s3.md) | Glacier Deep Archive min storage duration | **180 days** | Standard **12 hrs**, Bulk **48 hrs** |
| [Amazon S3](services/domain-3-performing/s3.md) | Intelligent-Tiering: Infrequent Access trigger | **30 days** no access | Automatic |
| [Amazon S3](services/domain-3-performing/s3.md) | Intelligent-Tiering: Archive Instant Access trigger | **90 days** no access | Automatic |
| [Amazon S3](services/domain-3-performing/s3.md) | Intelligent-Tiering: Archive Access tier (optional) | **90–700+ days** configurable | |
| [Amazon S3](services/domain-3-performing/s3.md) | Intelligent-Tiering: Deep Archive Access tier (optional) | **180–700+ days** configurable | |
| [Amazon S3](services/domain-3-performing/s3.md) | Min billable object size (Standard-IA/One Zone-IA/Glacier Instant) | **128 KB** | |
| [Amazon S3](services/domain-3-performing/s3.md) | Min billable object size (Glacier Flexible/Deep Archive) | **40 KB** | |
| [Amazon S3](services/domain-3-performing/s3.md) | S3 Express One Zone performance gain | up to **10x** faster, **50%** lower cost | vs S3 Standard |
| [Amazon S3](services/domain-3-performing/s3.md) | S3 Express One Zone durability / availability | **99.999999999%** / **99.95%** | Single AZ |
| [Amazon FSx](services/domain-3-performing/fsx.md) | FSx for Windows scale | **10s of GB/s**, millions of IOPS, **100s of PB** | |
| [Amazon FSx](services/domain-3-performing/fsx.md) | FSx for Lustre scale | **100s of GB/s**, millions of IOPS, sub-ms latency | |
| [Amazon FSx](services/domain-3-performing/fsx.md) | FSx for Lustre Scratch burst throughput | **6x** faster, **200 MBps per TiB** | Not replicated |
| [Amazon FSx](services/domain-3-performing/fsx.md) | FSx for OpenZFS IOPS | up to **1,000,000 IOPS**, **< 0.5ms** latency | |
| [AWS Storage Gateway](services/domain-4-cost/storage-gateway.md) | Gateway types | **3**: File, Volume, Tape | |
| [AWS Storage Gateway](services/domain-4-cost/storage-gateway.md) | Volume Gateway modes | **2**: Cached, Stored | |
| AWS Snowball (context, not a target file) | Snowball Edge Storage Optimized capacity | **210 TB** SSD, **416 GB** memory | From "Classic Solutions Architecture / Storage Extras" slides |
| AWS Snowball (context, not a target file) | Snowball Edge Compute Optimized capacity | **28 TB** SSD, **104 vCPUs**, **416 GB** memory | |
| AWS Snowball (context, not a target file) | Rule of thumb for Snowball vs network transfer | if transfer takes **> 1 week** over network, use Snowball | |
| AWS DataSync (context, not a target file) | Max throughput per agent task | **10 Gbps** | Bandwidth limit configurable |
| [AWS Backup](services/domain-2-resilient/aws-backup.md) | Backup Vault Lock mode | WORM (compliance mode) | *(gk)* |
| [AWS DataSync](services/domain-4-cost/datasync.md) | Max files per task | **50 million** *(web)* | On-prem ↔ AWS transfers |
| [AWS DataSync](services/domain-4-cost/datasync.md) | Concurrent tasks per agent | **1** *(web)* | — |
| [AWS Snow Family](services/domain-4-cost/snow-family.md) | Snowcone capacity | **8 TB (HDD) / 14 TB (SSD)** *(web)* | Smallest device |
| [AWS Snow Family](services/domain-4-cost/snow-family.md) | Snowball Edge Storage Optimized capacity | **up to 210 TB** *(web)* | Latest generation |
| [AWS Snow Family](services/domain-4-cost/snow-family.md) | Snowmobile capacity | **up to 100 PB** *(web)* | Per vehicle |
| [AWS Transfer Family](services/domain-4-cost/transfer-family.md) | Protocols supported | **SFTP, FTPS, FTP, AS2** *(web)* | Into S3/EFS |

## Database (RDS, Aurora, DynamoDB, ElastiCache, and other DBs)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Amazon RDS](services/domain-2-resilient/rds.md) | Max Read Replicas | **15** | Standard engines |
| [Amazon RDS](services/domain-2-resilient/rds.md) | Automated backup retention | **1–35 days** | 0 disables |
| [Amazon RDS](services/domain-2-resilient/rds.md) | Transaction log backup frequency | **5 minutes** | Point-in-Time Restore granularity |
| [Amazon RDS](services/domain-2-resilient/rds.md) | Storage Auto Scaling trigger | **< 10%** free storage | Sustained **5 min**, **6 hr** cooldown between modifications |
| [Amazon RDS](services/domain-2-resilient/rds.md) | RDS Proxy failover time reduction | up to **66%** | — |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Data copies / AZs | **6** copies across **3** AZs | 4/6 write quorum, 3/6 read quorum |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Master failover time | **< 30 seconds** | Automated |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Max Aurora Read Replicas | **15** | Sub-**10 ms** lag |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Storage auto-scaling | **10 GB** increments up to **256 TB** | — |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Performance claim | **5x** MySQL, **3x** Postgres | vs same engine on RDS |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Cost premium vs RDS | **~20%** more | — |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Global Database secondary regions | up to **10** | — |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Global Database replicas per secondary region | up to **16** | — |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Global Database replication lag | **< 1 second** | Typical |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Global Database failover RTO | **< 1 minute** | Promoting secondary region |
| [Amazon Aurora](services/domain-2-resilient/aurora.md) | Automated backup retention | **1–35 days** | Cannot be disabled |
| [DynamoDB](services/domain-3-performing/dynamodb.md) | Max item size | **400 KB** | Hard limit *(gk)* |
| [DynamoDB](services/domain-3-performing/dynamodb.md) | Automated backup / PITR retention | Up to **35 days** | Restores to a new table |
| [DynamoDB](services/domain-3-performing/dynamodb.md) | DAX read latency | **Microsecond** | vs single-digit ms direct reads |
| [DocumentDB](services/domain-3-performing/documentdb.md) | Replication AZs | **3 AZ** | Fully managed HA |
| [DocumentDB](services/domain-3-performing/documentdb.md) | Storage auto-growth increment | **10 GB** | Automatic |
| [Neptune](services/domain-3-performing/neptune.md) | HA AZs | **3 AZ** | Fully managed replication |
| [Neptune](services/domain-3-performing/neptune.md) | Max read replicas | **15** | |
| [Keyspaces](services/domain-3-performing/keyspaces.md) | Replication factor | **3x** across multiple AZ | Automatic |
| [Keyspaces](services/domain-3-performing/keyspaces.md) | PITR retention | Up to **35 days** | Same pattern as DynamoDB |
| [Redshift](services/domain-3-performing/redshift.md) | Performance vs other warehouses | **10x** better | Marketing figure from slides |
| [Redshift](services/domain-3-performing/redshift.md) | Automated snapshot frequency | Every **8 hours**, every **5 GB**, or on schedule | Incremental |
| [Redshift](services/domain-3-performing/redshift.md) | Snapshot retention (configurable) | **1**–**35 days** | Automated snapshots |
| [RDS (context)](services/domain-3-performing/dynamodb.md) | PITR retention | Up to **35 days** | For contrast with DynamoDB/Keyspaces |
| [Aurora Global (context)](services/domain-3-performing/dynamodb.md) | Read instances per region | Up to **16** | Storage replication < **1 second** — for contrast with DynamoDB Global Tables |

## Analytics & Streaming (Athena, EMR, Glue, MSK, Kinesis, OpenSearch, QuickSight)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Athena](services/domain-3-performing/athena.md) | Pricing | **$5.00 per TB** scanned | Reduce via columnar format/partitioning/compression |
| [Athena](services/domain-3-performing/athena.md) | Recommended file size | **> 128 MB** | Minimize overhead |
| [EMR](services/domain-3-performing/emr.md) | Reserved Instance minimum term | **1 year** | Cost savings, auto-used if available |
| [MSK](services/domain-3-performing/msk.md) | Multi-AZ HA | Up to **3 AZ** | |
| [MSK](services/domain-3-performing/msk.md) | Default message size | **1 MB** | Configurable up to e.g. **10 MB** |
| [Kinesis](services/domain-3-performing/kinesis.md) | Message size limit (Data Streams) | **1 MB** | |
| [Kinesis](services/domain-3-performing/kinesis.md) | Firehose delivery latency | As low as **1 minute** | Near-real-time batch delivery |

## Application Integration (SQS, SNS, EventBridge, Step Functions, API Gateway)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Default message retention | **4 days** | Configurable |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Maximum message retention | **14 days** | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Max message size | **1,024 KB** (1 MB) | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Default visibility timeout | **30 seconds** | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Max messages per ReceiveMessage call | **10** | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Long polling wait time range | **1–20 seconds** | 20 sec preferable |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | Standard queue publish/receive latency | **<10 ms** | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | FIFO throughput (no batching) | **300 msg/s** | |
| [Amazon SQS](services/domain-2-resilient/sqs.md) | FIFO throughput (with batching) | **3,000 msg/s** | |
| [Amazon SNS](services/domain-2-resilient/sns.md) | Max subscriptions per topic | **12,500,000** | |
| [Amazon SNS](services/domain-2-resilient/sns.md) | Max topics per account | **100,000** | |
| [Amazon SNS](services/domain-2-resilient/sns.md) | FIFO topic throughput | Same as SQS FIFO: **300**/**3,000 msg/s** | With/without batching |
| [Amazon API Gateway](services/domain-2-resilient/api-gateway.md) | Edge-Optimized cert region requirement | **us-east-1** | Regional endpoint cert must match API region |

## Networking (VPC, Route 53, CloudFront, Global Accelerator, Direct Connect, Transit Gateway, VPN)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Availability SLA | **100%** | Only AWS service with this SLA |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Hosted zone cost | **$0.50**/month | Per hosted zone |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Health check interval | **30 sec** default, **10 sec** option | Lower = higher cost |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Health/unhealthy threshold | **3** (default) | Consecutive checks |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Health checker consensus | **> 18%** healthy required | Else marked Unhealthy |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Response codes accepted | **2xx**, **3xx** | — |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Text match window | first **5120 bytes** | — |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Global health checkers | about **15** | — |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Calculated Health Check max children | **256** | — |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Multi-Value max healthy records | **8** | Per query |
| [Amazon Route 53](services/domain-2-resilient/route53.md) | Geoproximity bias range | **1 to 99** expand, **-1 to -99** shrink | Requires Traffic Flow |
| [Amazon CloudFront](services/domain-3-performing/cloudfront.md) | Points of presence | **hundreds** of edge locations | |
| [Amazon CloudFront](services/domain-3-performing/cloudfront.md) | Price Classes | All / **200** / **100** *(web)* | Not explicit in slides |
| [Amazon CloudFront](services/domain-3-performing/cloudfront.md) | Lambda@Edge max execution time (viewer trigger) | **5 sec** *(web)* | CloudFront Functions run sub-ms |
| [AWS Global Accelerator](services/domain-3-performing/global-accelerator.md) | Anycast IPs created | **2** | |
| [AWS Global Accelerator](services/domain-3-performing/global-accelerator.md) | Failover time (unhealthy endpoint) | **< 1 minute** | |
| [AWS Global Accelerator](services/domain-3-performing/global-accelerator.md) | External IPs to whitelist | **2** | |
| [Amazon VPC](services/domain-1-secure/vpc.md) | Max VPCs per region | **5** | Soft limit |
| [Amazon VPC](services/domain-1-secure/vpc.md) | VPC CIDR size range | **/16 to /28** | 65,536 to 16 IPs |
| [Amazon VPC](services/domain-1-secure/vpc.md) | Reserved IPs per subnet | **5** | AWS reserves first 4 + last 1 |
| [Amazon VPC](services/domain-1-secure/vpc.md) | NAT Gateway bandwidth | **5 Gbps baseline, up to 100 Gbps** | Auto-scaling |
| [AWS Transit Gateway](services/domain-3-performing/transit-gateway.md) | VPN-to-VGW throughput | **1.25 Gbps** per tunnel | No ECMP |
| [AWS Transit Gateway](services/domain-3-performing/transit-gateway.md) | VPN-to-TGW throughput (ECMP) | **2.5 Gbps (2 tunnels) → 7.5 Gbps (3x)** | Scales with ECMP |
| [AWS Direct Connect](services/domain-3-performing/direct-connect.md) | Dedicated Connection speed | **1 Gbps – 400 Gbps** | Physical dedicated port |
| [AWS Direct Connect](services/domain-3-performing/direct-connect.md) | Hosted Connection speed | **50 Mbps – 25 Gbps** | Via DX Partner |
| [AWS Direct Connect](services/domain-3-performing/direct-connect.md) | Typical new connection lead time | **> 1 month** | Physical provisioning |
| [AWS Site-to-Site VPN & Client VPN](services/domain-3-performing/site-to-site-vpn.md) | Tunnels per S2S VPN connection | **2** | Redundancy |

## Security & Identity (IAM, KMS, ACM, WAF, Shield, GuardDuty, Secrets/Systems Manager, etc.)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [AWS IAM](services/domain-1-secure/iam.md) | Policy language version | **"2012-10-17"** | Always included in Version field |
| [AWS IAM](services/domain-1-secure/iam.md) | Max IAM users per AWS account | **5,000** | Hard limit, not increasable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Groups per account (default / max) | **300** / **500** | Adjustable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Roles per account (default / max) | **1,000** / **10,000** | Adjustable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Customer managed policies per account (default / max) | **1,500** / **10,000** | Adjustable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Managed policies per user (default / max) | **10** / **20** | Adjustable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Managed policies per group (default / max) | **10** / **10** | Not increasable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Managed policies per role (default / max) | **20** / **25** | Adjustable *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Managed policy max size | **6,144** characters | Whitespace not counted *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Inline policy size — per user | **2,048** characters | Sum of all inline policies *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Inline policy size — per group | **5,120** characters | Sum of all inline policies *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Inline policy size — per role | **10,240** characters | Sum of all inline policies *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | User / Role name max length | **64** characters | *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Password length range | **1–128** characters | Login profile password *(web)* |
| [AWS IAM](services/domain-1-secure/iam.md) | Role session duration (default / max) | **1 hour** default, up to **12 hours** max | 15 min minimum via DurationSeconds *(web)* |
| [AWS KMS](services/domain-1-secure/kms.md) | Customer managed key cost | **$1/month** | |
| [AWS KMS](services/domain-1-secure/kms.md) | API call cost | **$0.03 per 10,000 requests** | |
| [AWS KMS](services/domain-1-secure/kms.md) | AWS-managed key rotation | automatic every **1 year** | |
| [AWS CloudHSM](services/domain-1-secure/cloudhsm.md) | Compliance standard | **FIPS 140-2 Level 3** | |
| [AWS Certificate Manager](services/domain-1-secure/acm.md) | ACM-generated cert auto-renewal window | **60 days** before expiry | |
| [AWS Certificate Manager](services/domain-1-secure/acm.md) | Imported cert expiration event start | **45 days** before expiry | |
| [AWS WAF](services/domain-1-secure/waf.md) | Max IPs per IP Set | **10,000** | |
| [AWS Shield](services/domain-1-secure/shield.md) | Shield Advanced cost | **$3,000/month** | per organization |
| [Amazon GuardDuty](services/domain-1-secure/guardduty.md) | Free trial | **30 days** | |
| [Systems Manager](services/domain-1-secure/systems-manager.md) | Parameter Store Standard max parameters | **10,000** | per account/region |
| [Systems Manager](services/domain-1-secure/systems-manager.md) | Parameter Store Advanced max parameters | **100,000** | per account/region |
| [Systems Manager](services/domain-1-secure/systems-manager.md) | Standard max parameter value size | **4 KB** | |
| [Systems Manager](services/domain-1-secure/systems-manager.md) | Advanced max parameter value size | **8 KB** | |
| [Systems Manager](services/domain-1-secure/systems-manager.md) | Advanced parameter tier cost | **$0.05** per parameter per month | |
| [AWS STS](services/domain-1-secure/sts.md) | Default AssumeRole session duration | **1 hour** (max **12 hours**) | *(gk)* |

## Management, Governance & Monitoring (CloudWatch, CloudTrail, Config, X-Ray, CloudFormation)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [CloudWatch](services/domain-3-performing/cloudwatch.md) | Max dimensions per metric | **30** | |
| [CloudWatch](services/domain-3-performing/cloudwatch.md) | Standard metric resolution | **1 minute** | |
| [CloudWatch](services/domain-3-performing/cloudwatch.md) | High-resolution custom metric period | **10 sec / 30 sec / multiples of 60 sec** | |
| [CloudWatch](services/domain-3-performing/cloudwatch.md) | Logs -> S3 export delay | up to **12 hours** | not real-time |
| [CloudTrail](services/domain-1-secure/cloudtrail.md) | Default event retention (console) | **90 days** | |
| [AWS Config](services/domain-1-secure/aws-config.md) | Managed config rules available | over **75** | |
| [AWS Config](services/domain-1-secure/aws-config.md) | Config item recorded cost | **$0.003** per item per region | |
| [AWS Config](services/domain-1-secure/aws-config.md) | Rule evaluation cost | **$0.001** per evaluation per region | |
| [AWS Config](services/domain-1-secure/aws-config.md) | Example remediation retries | **5** | configurable |

## Cost Management & Migration (Purchasing options, Cost tools, DMS, Trusted Advisor)

| Service | Metric | Value | Notes |
|---|---|---|---|
| [Disaster Recovery Strategies](services/domain-2-resilient/dr-strategies.md) | RTO/RPO ordering (fastest to slowest) | **Multi-Site Active/Active < Warm Standby < Pilot Light < Backup & Restore** | Faster RTO = higher cost |
| [Disaster Recovery Strategies](services/domain-2-resilient/dr-strategies.md) | AWS Elastic DRS failover time | **Minutes** | Staging to production |
| [Disaster Recovery Strategies](services/domain-2-resilient/dr-strategies.md) | AWS Elastic DRS replication lag | **Seconds** | Continuous block-level replication |
| [AWS Database Migration Service](services/domain-4-cost/dms.md) | Replication instances needed | **1** EC2 instance | Runs DMS tasks |
| [Cost Management Tools](services/domain-4-cost/cost-management-tools.md) | Cost Explorer forecast horizon | **18 months** | Based on historical usage |
| [Compute Purchasing Options](services/domain-4-cost/compute-purchasing-options.md) | RI / Savings Plans commitment terms | **1 or 3 years** *(gk)* | — |
| [Compute Purchasing Options](services/domain-4-cost/compute-purchasing-options.md) | RI discount (up to) | **~72%** *(gk)* | Vs. On-Demand |
| [Compute Purchasing Options](services/domain-4-cost/compute-purchasing-options.md) | Spot discount (up to) | **~90%** *(gk)* | Vs. On-Demand |
| [Compute Purchasing Options](services/domain-4-cost/compute-purchasing-options.md) | Spot interruption notice | **2 minutes** *(gk)* | — |
| [AWS Trusted Advisor](services/domain-4-cost/trusted-advisor.md) | Check categories | **6** | Cost, Performance, Security, Fault Tolerance, Service Limits, Operational Excellence |
| [AWS Trusted Advisor](services/domain-4-cost/trusted-advisor.md) | Support plan for full checks | **Business or Enterprise** | Basic/Developer = limited subset |
| Worked example (transfer time) | 200 TB over 100 Mbps internet | **~185 days** | From slides |
| Worked example (transfer time) | 200 TB over 1 Gbps Direct Connect | **~18.5 days** | From slides |
| Worked example (transfer time) | 200 TB via Snowball | **~1 week** | From slides |

