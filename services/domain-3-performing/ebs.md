# Amazon EBS — Storage (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Network-attached block storage ("network USB stick") that persists data independent of EC2 instance lifecycle |
| **Serverless?** | Managed (provisioned capacity: size in GB + IOPS) |
| **Security** | Encryption at rest and in-flight (instance↔volume) via KMS (AES-256); encrypted snapshots and volumes created from them stay encrypted; no direct IAM resource policy — controlled via instance access |
| **Resiliency / HA** | Locked to a single Availability Zone; not inherently HA — durability comes from snapshots (stored in S3, can copy across AZ/Region); EBS Snapshot Archive and Recycle Bin add backup protection |
| **Performance** | Characterized by Size \| Throughput \| IOPS; varies drastically by volume type (SSD vs HDD, general purpose vs provisioned IOPS) |
| **Cost model** | Billed for all provisioned capacity regardless of usage; HDD types (st1/sc1) far cheaper than SSD; Snapshot Archive tier is **75%** cheaper than standard snapshot storage |
| **Integrates with** | EC2 (attach/detach), KMS (encryption), AMI (snapshots used to build AMIs), Recycle Bin |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "boot volume", "general workload", "cost-effective SSD" | gp2/gp3 — balances price and performance, only gp2/gp3 and io1/io2 can be boot volumes |
| "sustained high IOPS", "mission-critical database storage", "sub-millisecond latency" | io1/io2 Block Express — highest performance SSD, supports Multi-Attach |
| "big data / data warehouse / log processing, throughput-heavy, infrequent boot" | st1 (Throughput Optimized HDD) — cannot be a boot volume |
| "lowest cost storage for rarely accessed data" | sc1 (Cold HDD) — lowest cost, cannot be a boot volume |
| "clustered Linux application needs shared block volume, multiple instances writing" | EBS Multi-Attach (io1/io2 family) — up to **16** instances in same AZ, needs cluster-aware file system |
| "move an EBS volume to another AZ" | Snapshot the volume, then restore the snapshot into the new AZ |
| "preserve root volume after instance termination" | Disable the "Delete on Termination" attribute on the root EBS volume |
| "encrypt an existing unencrypted volume" | Snapshot it → copy snapshot with encryption enabled → create new volume from encrypted snapshot → attach |
| "high-performance hardware disk, ephemeral scratch/cache data acceptable" | EC2 Instance Store instead of EBS — better raw I/O, but data lost on stop |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need storage shared by 100s of EC2 across multiple AZs" | EBS is AZ-locked and (outside Multi-Attach) attaches to one instance only | Amazon EFS |
| "Need the fastest possible local disk performance and don't care about persistence" | EBS is a network drive with some inherent latency vs local disk | EC2 Instance Store |
| "gp2 volume needs more IOPS, so just add more IOPS directly" | On gp2, IOPS is tied to volume size (**3** IOPS/GiB) — can't scale IOPS independently | gp3 or io1/io2 — IOPS provisioned independently of size |
| "Want a boot volume using st1/sc1 for cost savings" | HDD volume types (st1, sc1) cannot be used as boot volumes | gp2/gp3 or io1/io2 |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| gp2/gp3 size range | **1 GiB – 16 TiB** | General purpose SSD |
| gp3 baseline IOPS / throughput | **3,000 IOPS** / **125 MiB/s** | Can increase to **16,000 IOPS** / **1,000 MiB/s** independently |
| gp2 burst IOPS (small volumes) | up to **3,000 IOPS** | IOPS linked to size: **3 IOPS per GiB**, max **16,000 IOPS** reached at **5,334 GiB** |
| io1 size range | **4 GiB – 16 TiB** | Provisioned IOPS SSD |
| io1 max PIOPS | **64,000** (Nitro instances) / **32,000** (other instances) | — |
| io2 Block Express size range | **4 GiB – 64 TiB** | — |
| io2 Block Express max PIOPS | **256,000** | IOPS:GiB ratio of **1,000:1**; sub-millisecond latency |
| HDD (st1/sc1) size range | **125 GiB – 16 TiB** | Cannot be boot volumes |
| st1 max throughput / IOPS | **500 MiB/s** / **500 IOPS** | Throughput Optimized HDD |
| sc1 max throughput / IOPS | **250 MiB/s** / **250 IOPS** | Cold HDD, lowest cost |
| EBS Multi-Attach instance limit | **16** EC2 instances | io1/io2 family only, same AZ |
| Snapshot Archive tier savings | **75%** cheaper | Restore takes **24–72 hours** |
| Snapshot Archive restore time | **24–72 hours** | — |
| Recycle Bin retention range | **1 day – 1 year** | Configurable retention for deleted snapshots |
| EFS cost vs gp2 (comparison) | roughly **3x** gp2 cost | EFS is more expensive, pay-per-use |
| EFS storage tier cost savings | over **90%** | Using lifecycle policies to move to IA/Archive tiers |
| EFS Archive tier savings | **50%** cheaper | vs Standard tier |

## Exam key points

- EBS vs Instance Store: EBS persists independently of the instance and survives stop/start; Instance Store is ephemeral, faster raw local I/O, and loses data on stop/termination.
- EBS vs EFS: EBS attaches to one instance at a time in one AZ (except same-AZ io1/io2 Multi-Attach); EFS is the multi-AZ, many-instances-at-once shared file system.
- gp3 vs io2: default to gp3 for general workloads (IOPS/throughput scale independently of size, cheaper); reach for io2 Block Express only for mission-critical DBs needing sustained extreme IOPS or sub-ms latency.
- On gp2 specifically, IOPS is tied to volume size (3 IOPS/GiB) — you can't raise IOPS without growing the volume, unlike gp3 where they're independent.
- HDD volumes (st1/sc1) can never be boot volumes — only SSD types (gp2/gp3/io1/io2) can boot.
- Moving a volume to another AZ, or encrypting an existing unencrypted volume, is always "snapshot → create new volume" (in the target AZ, or from an encrypted copy of the snapshot).

## Real-world use case

A relational database on EC2 needing sustained high IOPS with sub-millisecond latency runs on an io2 Block Express volume, while a companion log-processing job on the same account uses cheaper st1 HDD volumes for its throughput-heavy, sequential workload.
