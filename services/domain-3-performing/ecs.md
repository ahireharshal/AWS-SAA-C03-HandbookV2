# Amazon ECS — Containers (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Amazon's own container orchestration platform to launch and manage Docker containers as "ECS Tasks" on "ECS Clusters" |
| **Serverless?** | Managed (EC2 launch type) or Fully serverless (Fargate launch type) |
| **Security** | Two IAM role types: EC2 Instance Profile (EC2 launch type only — used by the ECS Agent to call the ECS service, send logs to CloudWatch, pull images from ECR, read Secrets Manager/SSM Parameter Store) and ECS Task Role (per-task role defined in the task definition, lets each task/service have distinct permissions) |
| **Resiliency / HA** | ECS Service Auto Scaling adjusts desired task count via AWS Application Auto Scaling; EC2 launch type also needs EC2 Auto Scaling (ASG) at the instance level, tied via ECS Cluster Capacity Providers |
| **Performance** | ALB supported for most use cases; NLB recommended only for high-throughput/high-performance or with AWS PrivateLink; CLB supported but not recommended (no advanced features, no Fargate support) |
| **Cost model** | EC2 launch type: pay for provisioned EC2 instances regardless of task packing efficiency; Fargate launch type: pay per task based on CPU/RAM requested — no idle EC2 cost |
| **Integrates with** | Amazon ECR (image registry), EventBridge (scheduled/triggered tasks, task-stopped events), SQS (task consumers with Service Auto Scaling), Amazon EFS (persistent shared multi-AZ storage), CloudWatch Container Insights |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run Docker containers, want AWS-native orchestration (not Kubernetes)" | ECS is AWS's own container platform, simpler API than Kubernetes |
| "need full control of underlying EC2 instances for containers" | EC2 launch type — you provision/maintain instances, each runs the ECS Agent |
| "container workload should have no server management at all" | Fargate launch type — serverless, just define tasks by CPU/RAM, AWS runs them |
| "scale ECS tasks automatically based on CPU/memory/ALB request count" | ECS Service Auto Scaling via Application Auto Scaling (target tracking, step scaling, scheduled scaling) |
| "run a container task on a schedule or in response to an S3 upload" | EventBridge rule with target "Run ECS Task" (typically on Fargate) |
| "process messages from a queue using containers, scale with queue depth" | ECS tasks poll SQS; Service Auto Scaling scales task count with queue metrics |
| "containers need shared, persistent, multi-AZ storage" | Mount Amazon EFS onto ECS tasks (works for both EC2 and Fargate launch types) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "already running Kubernetes on-prem or another cloud, want to migrate" | ECS uses a different (proprietary) API, not Kubernetes-compatible | Amazon EKS |
| "want zero infrastructure management for containers" | ECS EC2 launch type still requires you to provision/maintain EC2 instances and the ECS Agent | AWS Fargate (launch type of ECS or EKS) |
| "single short function, no need for a full container/task definition" | ECS still requires building/maintaining a container image and task definition — heavier than needed | AWS Lambda |
| "need to mount S3 directly as a filesystem to a container" | S3 cannot be mounted as a file system | Amazon EFS (mounted onto ECS tasks) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Recommended LB for high throughput | Network Load Balancer | Also used with AWS PrivateLink |
| Classic Load Balancer + Fargate | Not supported | CLB lacks advanced features and Fargate support |

## Exam key points

- ECS vs EKS vs Fargate: ECS is AWS's own proprietary orchestration API (simpler); EKS runs actual Kubernetes (choose it for portability or existing K8s skills); Fargate is a launch type usable under either ECS or EKS to remove EC2 instance management.
- Two distinct IAM roles are a classic distractor pair: EC2 Instance Profile (EC2 launch type only, used by the ECS Agent) vs. ECS Task Role (per-task permissions defined in the task definition).
- Fargate still requires building/maintaining a container image and task definition — for a single short-lived function, Lambda is lighter-weight.
- Classic Load Balancer is not supported with Fargate at all; NLB is recommended for high-throughput/PrivateLink use cases, ALB for most typical HTTP workloads.
- ECS tasks can mount EFS for shared, persistent, multi-AZ storage — S3 cannot be mounted as a filesystem for this purpose.

## Real-world use case

A company running a microservices REST API deploys it on ECS with the Fargate launch type behind an ALB, using Service Auto Scaling to adjust task count based on request count, without managing any EC2 instances.

## Architecture Diagrams

![S3 object upload triggers an EventBridge event, which runs a new ECS Fargate task (via an ECS task role) that saves its result to DynamoDB.](../../assets/domain-3-performing/ecs-tasks-invoked-by-eventbridge.png)
*Source: course slide 429*
