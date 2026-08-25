# AWS Fargate — Containers/Serverless (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Amazon's serverless container launch type — run containers without provisioning or managing any EC2 instances; works with both ECS and EKS |
| **Serverless?** | Fully serverless |
| **Security** | Uses the same ECS Task Role model for per-task IAM permissions (ECS mode) *(gk)* |
| **Resiliency / HA** | AWS manages placement and infrastructure health; scaling is just increasing task count — no EC2 instances to manage |
| **Performance** | You define task definitions specifying CPU/RAM; AWS runs tasks to match — no manual capacity planning |
| **Cost model** | Pay per task based on CPU/RAM requested and run time — no cost for idle/unused EC2 capacity; Fargate Auto Scaling is much easier to set up than EC2 launch type because there's no instance layer to scale |
| **Integrates with** | Amazon EFS (mount for persistent multi-AZ storage — "Fargate + EFS = Serverless"), EventBridge (scheduled/triggered Fargate tasks), ECS, EKS |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run containers with zero infrastructure/EC2 management" | Fargate removes all EC2 instance provisioning/maintenance |
| "simplify auto scaling of container workloads" | Fargate Auto Scaling only scales task count, no instance-level ASG needed |
| "batch processing container task on a schedule, no server upkeep" | EventBridge schedule rule → Run ECS Task on Fargate |
| "containers need shared persistent storage but still serverless" | Fargate + EFS combination keeps the whole stack serverless |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "need fine-grained control over the underlying EC2 instance (custom AMI, GPU, placement)" | Fargate abstracts away the instance entirely — no custom instance-level control | ECS EC2 launch type or EKS with self-managed/managed EC2 nodes |
| "need to run arbitrary long/short functions, not full container tasks" | Fargate still requires a container image and task definition — heavier than a function | AWS Lambda |
| "want the cheapest possible option for large steady-state, high-density workloads" | Fargate's per-task pricing can cost more than well-utilized EC2 instances at scale | ECS/EKS EC2 launch type with Reserved/Spot Instances |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Works with | ECS and EKS | Same serverless launch type for both orchestrators |
| Scaling unit | Number of tasks | No EC2 instance-level scaling required |

## Exam key points

- Fargate is a launch type, not a separate orchestrator — it runs under either ECS or EKS to eliminate EC2 instance management.
- Fargate scaling happens purely at the task-count level; there's no instance-level Auto Scaling Group to configure, which is why it's simpler than the EC2 launch type.
- At large, steady-state, high-density workloads, well-utilized EC2 (Reserved/Spot) can be cheaper than Fargate's per-task pricing — don't default to Fargate purely for "lowest cost at scale."
- Fargate tasks can mount EFS for shared persistent storage while remaining fully serverless ("Fargate + EFS = Serverless").
- Fargate removes access to the underlying instance — a scenario needing custom AMIs, GPUs, or placement groups needs ECS/EKS with EC2 nodes instead.

## Real-world use case

A startup runs a batch of short-lived image-processing containers triggered by EventBridge whenever a file lands in S3, using Fargate so there is no EC2 fleet to size or keep running between jobs.
