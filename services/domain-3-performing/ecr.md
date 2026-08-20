# Amazon ECR — Containers (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Elastic Container Registry — store and manage Docker container images on AWS |
| **Serverless?** | Fully managed |
| **Security** | Access controlled through IAM (permission errors indicate a policy problem); private repositories, plus a public repository option (Amazon ECR Public Gallery) |
| **Resiliency / HA** | Backed by Amazon S3 |
| **Performance** | Fully integrated with ECS for image pulls at task launch |
| **Cost model** | Pay for image storage and data transfer; no separate registry infrastructure to manage *(gk)* |
| **Integrates with** | Amazon ECS (pulls images via EC2 Instance Profile IAM role), Docker CLI (build → push → pull workflow) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "store private Docker images on AWS, integrated with ECS/EKS" | ECR is the AWS-native private registry, fully integrated with ECS |
| "need vulnerability scanning, versioning, or lifecycle policies for container images" | ECR supports image vulnerability scanning, tags, versioning, and lifecycle policies |
| "publish container images publicly for anyone to pull" | Amazon ECR Public Gallery |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "just need a public base image (Ubuntu, MySQL, etc.)" | Docker Hub is the standard public repository for base OS/technology images | Docker Hub |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Storage backend | Amazon S3 | ECR is backed by S3 |
| Access control | IAM policies | Permission errors point to a policy issue |
