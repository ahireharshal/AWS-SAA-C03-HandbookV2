# Amazon EC2 — Compute (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Rent virtual machines (IaaS) with configurable OS, CPU, RAM, storage, and networking |
| **Serverless?** | Self-managed (EC2-based) — you choose instance type, patch OS, manage capacity |
| **Security** | Security Groups (stateful firewall, instance-level), IAM Roles attached to instance, key pairs for SSH/RDP, EC2 Instance Connect (browser-based, temporary key upload), VPC placement |
| **Resiliency / HA** | Not HA by itself — HA achieved via Multi-AZ deployment behind a Load Balancer + Auto Scaling Group; Placement Groups (Spread/Partition) reduce correlated hardware failure |
| **Performance** | Varies by instance family (General Purpose, Compute Optimized, Memory Optimized, Storage Optimized); Placement Groups (Cluster) give up to **10 Gbps** network between instances; ENI for network flexibility |
| **Cost model** | Pay for compute by the second/hour depending on purchasing option (On-Demand, Reserved, Savings Plans, Spot, Dedicated Host/Instance, Capacity Reservation) — see `ec2-auto-scaling.md` and domain-4 cost files for the full purchasing-options comparison |
| **Integrates with** | EBS (block storage), EFS (shared file storage), ELB, EC2 Auto Scaling, IAM, VPC, CloudWatch, AMI/AWS Marketplace |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "full control over OS", "custom software stack", "IaaS" | EC2 gives root/admin access to the OS, unlike managed/serverless compute |
| "batch processing", "media transcoding", "HPC", "machine learning training" | Compute Optimized instance family (C-series) built for high-performance processors |
| "in-memory database", "real-time big data processing" | Memory Optimized instance family (R/X-series) *(gk: family letters)* |
| "high-frequency OLTP", "data warehousing on local disk" | Storage Optimized instance family (I/D-series) *(gk: family letters)* |
| "low-latency, high-throughput cluster in one AZ", "big data job needs to finish fast" | Cluster Placement Group — same AZ, up to **10 Gbps** low-latency network |
| "maximize availability, isolate critical instances from each other" | Spread Placement Group — different underlying hardware, max **7** instances per AZ per group |
| "Hadoop/Cassandra/Kafka across racks", "100s of instances" | Partition Placement Group — up to **7** partitions per AZ, spans multiple AZs |
| "fixed public IP that survives stop/start" | Elastic IP — but slides note it often reflects poor architecture; prefer DNS or a Load Balancer |
| "preserve RAM state across stop/start", "fast resume for long-running job" | EC2 Hibernate — RAM state written to encrypted root EBS volume |
| "bootstrap script at first launch" | EC2 User Data — runs once as root at first boot |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need a fixed IP, so use Elastic IP" | Elastic IP is capped at **5** per account and "often reflects poor architectural decisions" per the slides | DNS name (Route 53) or a Load Balancer in front of the instances |
| "Need shared storage across many EC2 in multiple AZs, so use EBS" | EBS attaches to only one instance at a time (except io1/io2 Multi-Attach, same-AZ only) | Amazon EFS (multi-AZ, mountable by 100s of Linux instances) |
| "Need to run without managing servers, so use EC2" | EC2 requires you to patch/manage the OS yourself | Lambda / Fargate / other serverless compute *(gk)* |
| "Placement Group guarantees availability across AZ failure" | Cluster Placement Group is single-AZ — if the AZ fails, all instances in it fail together | Spread or Partition Placement Group for multi-AZ resilience |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Naming convention example | `m5.2xlarge` | m = instance class, 5 = generation, 2xlarge = size |
| Cluster Placement Group network | up to **10 Gbps** | Between instances, same AZ, Enhanced Networking recommended |
| Spread Placement Group limit | max **7** instances per AZ per group | Different underlying hardware |
| Partition Placement Group limit | up to **7** partitions per AZ | Spans multiple AZs; scales to **100s** of instances |
| Elastic IP limit | **5** per account (soft limit, increasable) | AWS recommends avoiding Elastic IPs generally |
| EC2 Hibernate — RAM size limit | must be less than **150 GB** | Instance RAM size restriction |
| EC2 Hibernate — max hibernation duration | **60 days** | Cannot hibernate an instance longer than this |
| On-Demand billing granularity | per second (Linux/Windows) after first minute; per hour for other OS | — |
| Vertical scaling range example | t2.nano (**0.5 GB** RAM, **1** vCPU) to u-12tb1.metal (**12.3 TB** RAM, **448** vCPUs) | Illustrates upper bound of vertical scaling |

## Exam key points

- EC2 requires you to patch/manage the OS yourself — if a scenario wants zero server management, the answer is Lambda/Fargate, not EC2.
- Elastic IPs are capped at 5 per account and are generally a design smell on the exam — prefer a Route 53 DNS name or a Load Balancer instead.
- Cluster Placement Group = same AZ, up to 10 Gbps, low latency, but no protection from AZ failure; Spread (max 7/AZ) and Partition (up to 7 partitions/AZ, spans AZs) placement groups exist for HA instead of raw throughput.
- Instance family letters are a fast decode for scenario questions: C = compute-optimized, R/X = memory-optimized, I/D = storage-optimized, M/T = general purpose *(gk)*.
- EC2 Hibernate persists RAM to the encrypted root EBS volume, but only works under 150 GB of RAM and is capped at 60 days.
- User Data runs once, at first boot, as root — it is not a recurring configuration-management mechanism.

## Real-world use case

An e-commerce company runs its checkout service on EC2 instances in a Cluster Placement Group for low-latency inter-service calls during flash sales, backed by an Auto Scaling Group spanning multiple AZs behind an ALB for resilience.
