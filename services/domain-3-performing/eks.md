# Amazon EKS — Containers (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Amazon's managed Kubernetes service — launch managed Kubernetes clusters on AWS, an alternative to ECS with the open-source Kubernetes API |
| **Serverless?** | Managed control plane; worker nodes can be EC2-based (managed or self-managed) or Fargate (serverless) |
| **Security** | Standard Kubernetes RBAC plus AWS IAM integration for cluster/node access *(gk)* |
| **Resiliency / HA** | Managed Node Groups: EC2 nodes created/managed by EKS as part of an ASG, supports On-Demand or Spot; Self-Managed Nodes: created and registered by you, managed by an ASG, can use the EKS-Optimized AMI, supports On-Demand or Spot; AWS Fargate: no nodes to manage at all |
| **Performance** | Collect logs/metrics via CloudWatch Container Insights; for multi-region, deploy one EKS cluster per region |
| **Cost model** | Pay for the managed control plane plus whatever compute (EC2 nodes or Fargate tasks) backs the worker nodes |
| **Integrates with** | Amazon EBS, Amazon EFS (works with Fargate), Amazon FSx for Lustre, Amazon FSx for NetApp ONTAP (all via CSI-compliant drivers and a StorageClass manifest) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "already using Kubernetes on-premises or in another cloud, migrating to AWS" | EKS is cloud-agnostic Kubernetes management — same API as on-prem/other clouds |
| "need cloud-portable container orchestration (Azure/GCP compatibility)" | Kubernetes is cloud-agnostic; EKS is AWS's managed distribution of it |
| "want Kubernetes worker nodes with no server management" | EKS supports Fargate as a node type — no EC2 nodes to manage |
| "need CSI-compliant persistent volumes for Kubernetes pods (EBS/EFS/FSx)" | EKS data volumes support EBS, EFS (with Fargate), FSx for Lustre, FSx for NetApp ONTAP |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "want AWS-native container orchestration without learning Kubernetes" | EKS requires Kubernetes API/concepts knowledge; adds complexity if you don't already use K8s | Amazon ECS |
| "single region-only workload, no Kubernetes requirement" | EKS's main advantage (K8s portability) is unused; ECS is simpler for AWS-only workloads | Amazon ECS |
| "need per-region EKS to span multiple regions in one cluster" | EKS clusters are single-region; multi-region needs one cluster per region | Deploy one EKS cluster per region (no single cross-region cluster) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Multi-region model | One EKS cluster per region | No native cross-region single cluster |
| Node group types | Managed Node Groups, Self-Managed Nodes, Fargate | Managed/Self-Managed both support On-Demand or Spot |

## Exam key points

- EKS is the answer specifically when a scenario mentions "already using Kubernetes" or needs cloud-portable/multi-cloud container orchestration — otherwise ECS is simpler for AWS-only workloads.
- EKS clusters are single-region; multi-region requires deploying one independent EKS cluster per region, not a single cross-region cluster.
- Three node options: Managed Node Groups (EKS-managed ASG of EC2), Self-Managed Nodes (you manage the ASG/AMI), or Fargate (no nodes to manage at all).
- Persistent volumes for EKS pods (EBS, EFS, FSx for Lustre/ONTAP) require a CSI-compliant driver and a StorageClass manifest — EFS is the one that also works with Fargate-backed pods.

## Real-world use case

An enterprise already running Kubernetes workloads on-premises migrates them to Amazon EKS to keep the same Kubernetes manifests and tooling while gaining a managed control plane and integration with IAM and EBS/EFS storage.
