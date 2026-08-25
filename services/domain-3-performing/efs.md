# Amazon EFS — Storage (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Network File System (NFS) for Linux instances — POSIX-compliant, shared elastic file storage mountable by many EC2 instances/AZs concurrently |
| **Serverless?** | Fully serverless / Managed |
| **Security** | IAM policies for API-level access, NFS-level POSIX permissions, security groups control network access via mount targets/ENIs, encryption at rest (KMS) and in transit (TLS) *(gk)* |
| **Resiliency / HA** | Data stored redundantly across multiple AZs within a region (Standard storage classes); mount targets (ENIs) placed in each AZ for multi-AZ access, unlike single-instance EBS |
| **Performance** | Performance modes: **General Purpose** (default, low latency) and **Max I/O** (higher throughput/latency, massively parallel) *(gk)*; Throughput modes: **Bursting**, **Provisioned**, **Elastic** *(gk)*; scales elastically as files are added/removed |
| **Cost model** | Pay per GB stored + throughput mode charges; EFS Lifecycle Management auto-moves files to Infrequent Access (EFS-IA) or Archive class after a configurable period of no access to cut cost |
| **Integrates with** | EC2 (via ENI/mount target per AZ), Lambda (EFS mount for functions), ECS/EKS, DataSync, AWS Backup |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "shared file storage across multiple Linux EC2 instances / multiple AZs" | EFS is a distributed, multi-AZ, multi-attach NFS file system |
| "WordPress image uploads shared across an Auto Scaling fleet" | EFS lets every instance in the ASG read/write the same files, unlike EBS which attaches to one instance |
| "POSIX file system for Linux" | EFS is natively NFSv4 / POSIX-compliant |
| "auto-scaling storage capacity, no capacity planning" | EFS grows/shrinks elastically, no pre-provisioning of size |
| "infrequently accessed files, reduce file storage cost automatically" | EFS Lifecycle Management to EFS-IA / Archive class |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Single EC2 instance needs a disk" | EFS is overkill/network-shared; a single-instance disk is cheaper and simpler as block storage | Amazon EBS |
| "Windows file share needed (SMB)" | EFS is Linux/NFS only, not SMB/Windows-native | Amazon FSx for Windows File Server |
| "High Performance Computing / ML training, sub-ms latency at massive scale" | EFS not optimized for HPC-scale throughput like Lustre | Amazon FSx for Lustre |
| "Data lake / unstructured object storage" | EFS is a file system, not built for object-store access patterns/scale | Amazon S3 |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Protocol | NFSv4.1 / NFSv4.0 *(gk)* | POSIX file system |
| Availability | Multi-AZ (Standard classes) | Mount target per AZ |
| Storage classes | Standard, Standard-IA, One Zone, One Zone-IA *(gk)* | Lifecycle Management moves files automatically |
| Throughput modes | Bursting, Provisioned, Elastic *(gk)* | Elastic auto-scales throughput with workload |
| Performance modes | General Purpose, Max I/O *(gk)* | Max I/O trades latency for higher aggregate throughput/parallelism |

## Exam key points

- EFS is the answer whenever many Linux EC2 instances across multiple AZs need to read/write the same files concurrently — EBS is single-instance/AZ-locked, and S3 is object storage (not a mountable POSIX filesystem).
- EFS vs FSx: EFS is Linux/NFS/POSIX only — Windows SMB shares go to FSx for Windows, and HPC/ML-scale parallel throughput goes to FSx for Lustre.
- EFS scales storage capacity elastically with no pre-provisioning, unlike EBS which requires sizing upfront.
- Lifecycle Management automatically moves infrequently accessed files to EFS-IA/Archive tiers, cutting cost without any application changes.
- EFS costs roughly 3x gp2 EBS per GB — it's a "pay for shared access" tradeoff, not the cheapest storage option available.

## Real-world use case

A WordPress site running on an Auto Scaling group of EC2 instances behind a load balancer mounts an EFS file system so every instance can read and write the same uploaded media files, regardless of which instance serves a given request.
