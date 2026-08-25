# AWS Elastic Beanstalk — Compute/PaaS (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Developer-centric PaaS to deploy an application on AWS — you supply code, Beanstalk handles capacity provisioning, load balancing, scaling, and health monitoring using EC2, ASG, ELB, RDS underneath |
| **Serverless?** | Managed (EC2-based); Beanstalk itself is free, you pay for the underlying resources it provisions |
| **Security** | Full control over configuration retained by the developer despite the managed layer *(gk)* |
| **Resiliency / HA** | Deployment modes: Single Instance (dev, one EC2 + Elastic IP, no ELB) vs High Availability with Load Balancer (prod, ALB + ASG across multiple AZs, with RDS Multi-AZ standby) |
| **Performance** | Two environment tiers: Web Server Environment Tier (ELB + ASG of web-server EC2 instances) and Worker Environment Tier (SQS queue + ASG of worker EC2 instances that pull/process messages, can scale on SQS queue depth) |
| **Cost model** | No charge for Beanstalk itself; pay only for underlying EC2/ELB/RDS/ASG resources it provisions |
| **Integrates with** | EC2, Auto Scaling Group, Elastic Load Balancing, RDS, SQS (Worker tier), CloudFormation (used internally to provision resources) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "deploy application quickly without managing individual infrastructure pieces" | Beanstalk automates EC2/ASG/ELB provisioning while keeping developer control of config |
| "background job processing tied to a web front end, want it managed" | Worker Environment Tier auto-provisions an SQS queue + worker ASG, scaling on message count |
| "quick dev environment vs full HA production environment" | Choose Single Instance mode for dev, HA with Load Balancer mode for prod |
| "supports multiple languages/platforms (Java, .NET, Node.js, Python, Docker, etc.) with minimal setup" | Beanstalk has prebuilt platform support for Go, Java, .NET, Node.js, PHP, Python, Ruby, Docker |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "need fine-grained control over every infrastructure detail / custom orchestration" | Beanstalk abstracts away infrastructure management — less granular control | Direct EC2/ASG/ELB/CloudFormation setup |
| "fully serverless, no EC2 instances at all" | Beanstalk provisions and runs on EC2 instances under the hood, even though it's "managed" | AWS Lambda + API Gateway, or Fargate |
| "container orchestration at scale with Kubernetes/ECS-native features" | Beanstalk supports Docker but isn't a full container orchestrator like ECS/EKS | Amazon ECS or Amazon EKS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Beanstalk service cost | **$0** | You pay only for underlying resources (EC2, ELB, RDS, etc.) |
| Environment tiers | **2**: Web Server, Worker | Worker tier is backed by SQS |

## Exam key points

- Beanstalk itself is free — you only pay for the EC2/ELB/ASG/RDS resources it provisions, and it still runs on EC2 under the hood (not serverless).
- Single Instance mode (dev, one EC2 + Elastic IP, no ELB) vs. High Availability with Load Balancer mode (prod, ALB + ASG across AZs) — a classic "which environment for which stage" question.
- Worker Environment Tier auto-provisions an SQS queue plus a worker ASG that scales on queue depth — pick this when a scenario needs background job processing behind a web tier.
- Beanstalk trades fine-grained infrastructure control for deployment speed — if the scenario wants full custom orchestration control, the answer is direct EC2/ASG/ELB/CloudFormation, not Beanstalk.

## Real-world use case

A small startup wants to deploy a Python web app quickly without hand-configuring EC2, load balancers, and Auto Scaling, so it uses Elastic Beanstalk in High Availability mode for production and Single Instance mode for its dev environment to save cost.
