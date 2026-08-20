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
