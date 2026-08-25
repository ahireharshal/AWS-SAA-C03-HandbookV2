# AWS Compute Optimizer — Cost Management (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | ML-based right-sizing recommendations for compute resources based on utilization history *(gk)* |
| **Serverless?** | Fully managed |
| **Security** | Read-only access to CloudWatch metrics; no changes made automatically |
| **Resiliency / HA** | N/A |
| **Performance** | Analyzes historical CloudWatch utilization metrics (CPU, memory with agent, network, I/O) *(gk)* |
| **Cost model** | Free to use |
| **Integrates with** | EC2, EC2 Auto Scaling Groups, EBS, Lambda, ECS on Fargate *(gk)* |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "recommend better instance type/size based on actual usage" | Compute Optimizer |
| "right-size over-provisioned or under-provisioned EC2/Lambda/EBS" | Compute Optimizer |
| "free ML-driven sizing recommendations" | Compute Optimizer |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Trusted Advisor for detailed ML-based sizing history | Trusted Advisor gives simpler high-level idle-resource flags | AWS Compute Optimizer |
| Compute Optimizer for cost forecasting/budgeting | It recommends sizing, not spend forecasts | Cost Explorer / AWS Budgets |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Cost to use | **Free** *(gk)* | No additional charge |

## Exam key points

- Findings classify EC2 instances as **Under-provisioned**, **Over-provisioned**, or **Optimized** — not a numeric score *(web)*
- Vs. Trusted Advisor: Trusted Advisor gives simple point-in-time idle-resource flags; Compute Optimizer uses ML over CloudWatch history for deeper right-sizing with a "performance risk" rating *(web)*
- It only recommends — it never resizes or changes anything automatically
- Memory utilization analysis requires the CloudWatch agent installed; without it, only CPU/network/I/O metrics are used
- Free to use; covers EC2, Auto Scaling Groups, EBS volumes, Lambda functions, and ECS on Fargate
- Looks backward at actual historical usage — it is not a spend forecasting/budgeting tool (that's Cost Explorer/Budgets)

## Real-world use case

A company runs hundreds of EC2 instances sized "by guess" during a lift-and-shift migration and later notices ballooning compute spend. Enabling Compute Optimizer shows most instances are over-provisioned for their real CPU and network usage, letting the team downsize dozens of instance types and cut EC2 costs without touching any application code.
