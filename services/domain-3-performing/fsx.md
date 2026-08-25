# Amazon FSx — Storage (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Launch 3rd-party high-performance file systems on AWS as a fully managed service — Windows File Server, Lustre, NetApp ONTAP, OpenZFS |
| **Serverless?** | Managed |
| **Security** | Microsoft Active Directory integration + ACLs + user quotas (Windows); IAM for API control; access from on-premises via VPN or Direct Connect; encryption at rest/in transit *(gk)* |
| **Resiliency / HA** | FSx for Windows can be configured Multi-AZ; data backed up daily to S3; FSx for Lustre Persistent file systems replicate within same AZ and replace failed files within minutes; Scratch file systems are NOT replicated (no persistence) |
| **Performance** | Windows: scales to **10s of GB/s**, millions of IOPS, **100s of PB** of data; Lustre: scales to **100s of GB/s**, millions of IOPS, sub-ms latencies; OpenZFS: up to **1,000,000 IOPS** with **< 0.5ms** latency |
| **Cost model** | Pay for provisioned storage capacity + throughput; choose SSD (latency-sensitive) vs HDD (broad/throughput workloads) to control cost |
| **Integrates with** | EC2, ECS, EKS, VMware Cloud on AWS, Amazon WorkSpaces & AppStream 2.0, on-premises servers (VPN/Direct Connect), S3 (Lustre data repository) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "Windows file share, SMB protocol, Active Directory integration" | FSx for Windows File Server — native SMB + NTFS + AD integration |
| "High Performance Computing, Machine Learning training, video processing at massive throughput" | FSx for Lustre — parallel distributed file system, sub-ms latency |
| "temporary/short-term HPC processing to optimize cost, don't need data replicated" | FSx for Lustre Scratch file system |
| "long-term HPC storage, sensitive data, needs replication within AZ" | FSx for Lustre Persistent file system |
| "migrate NetApp ONTAP / NAS workloads to AWS, need NFS+SMB+iSCSI compatibility" | FSx for NetApp ONTAP |
| "migrate ZFS workloads to AWS, need point-in-time instantaneous cloning" | FSx for OpenZFS |
| "read S3 as a file system for compute, write results back to S3" | FSx for Lustre integrates seamlessly with S3 as a data repository |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need a simple Linux-native NFS file system, no Windows/HPC requirement" | FSx variants are for specific 3rd-party file system compatibility, not the general-purpose Linux option | Amazon EFS |
| "Just need object storage for a data lake" | FSx is file storage, not object storage | Amazon S3 |
| "Single EC2 instance disk" | FSx is a shared network file system, overkill for one instance | Amazon EBS |
| "Need SMB share but no HPC/no AD" | FSx for Lustre is HPC-focused, not SMB; use Windows variant instead | FSx for Windows File Server |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| FSx for Windows scale | **10s of GB/s**, millions of IOPS, **100s of PB** | |
| FSx for Lustre scale | **100s of GB/s**, millions of IOPS, sub-ms latency | |
| FSx for Lustre Scratch burst throughput | **6x** faster, **200 MBps per TiB** | Temporary, not replicated |
| FSx for OpenZFS IOPS | up to **1,000,000 IOPS** | **< 0.5ms** latency |
| FSx for Windows backup | daily to S3 | Automated |
| FSx for Windows storage options | SSD (latency-sensitive) / HDD (broad workloads) | |
| FSx for Lustre storage options | SSD (low-latency, small/random I/O) / HDD (throughput, large/sequential I/O) | |

## Exam key points

- FSx is for 3rd-party *file* system compatibility (Windows/Lustre/NetApp/OpenZFS) — pick it only when the question names a specific non-Linux-native protocol or vendor (SMB, Lustre, ONTAP, ZFS); otherwise the generic Linux NFS answer is EFS, not FSx.
- Lustre Scratch = cheaper/faster but zero replication (data lost if a file server fails); Lustre Persistent = replicated within the AZ and self-heals — pick based on whether the scenario says data loss is acceptable.
- FSx for Lustre can mount S3 directly as a file system and write compute results back to S3 — a key HPC/ML pattern.
- FSx for Windows needs Active Directory integration for SMB/NTFS permissions; that's the tell vs. EFS (POSIX/Linux) in a mixed-OS question.

## Real-world use case

A visual-effects studio runs a render farm on EC2 that needs a shared, high-throughput file system for temporary frame-rendering jobs — FSx for Lustre Scratch gives sub-millisecond, massively parallel access without paying for replication on data that's discarded once the render is done.
