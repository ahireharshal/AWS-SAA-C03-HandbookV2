# AWS Step Functions — Application Integration (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Serverless visual workflow service to orchestrate multiple steps/services (state machine) — sequencing, parallelism, conditions, error handling |
| **Serverless?** | Fully serverless |
| **Security** | IAM roles/policies control what the state machine and each task can invoke *(gk)* |
| **Resiliency / HA** | Built-in error handling, retries, and timeouts as first-class workflow features |
| **Performance** | Coordinates Lambda functions and other AWS services (EC2, ECS, on-premises servers, API Gateway, SQS queues) as workflow steps |
| **Cost model** | Pay per state transition; no infrastructure to manage *(gk)* |
| **Integrates with** | AWS Lambda, EC2, ECS, on-premises servers (via activities), API Gateway, SQS |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "orchestrate a multi-step workflow with sequencing/parallel steps/conditions" | Step Functions state machine natively models sequence, parallel branches, choice/conditions, timeouts, and error handling |
| "order fulfillment", "data processing pipeline", "workflow needing human approval" | Purpose-built for these orchestration use cases, including a human-approval wait pattern |
| "coordinate multiple Lambda functions with retry/error handling logic" | Removes the need to hand-write orchestration/retry glue code inside Lambda itself |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "just need to trigger one function on an event, no multi-step logic" | Step Functions adds orchestration overhead not needed for a single trigger | EventBridge rule → Lambda, or direct event source mapping |
| "need simple decoupled queue between two services" | Step Functions orchestrates workflow steps; it isn't a message queue | Amazon SQS |
| "fan-out one event to many independent subscribers" | Step Functions is a single workflow/state machine, not a pub/sub broadcast mechanism | Amazon SNS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Billing unit | Per state transition | *(gk)* — verify current pricing model at execution time |

## Exam key points

- Step Functions is for orchestrating a defined multi-step workflow (sequence, parallel branches, choice/conditions, retries, timeouts) — if a question only needs "trigger one function on an event" with no multi-step logic, that's just an EventBridge rule or direct event source mapping, not Step Functions.
- It is a workflow orchestrator, not a queue (SQS) and not a pub/sub fan-out mechanism (SNS) — don't reach for it when the need is simple decoupling or broadcast.
- Built-in retry/error-handling/timeout logic removes the need to hand-write that glue code inside Lambda itself — a strong signal phrase is "coordinate multiple Lambda functions with error handling."
- Supports a human-approval wait pattern natively, useful for workflows that pause for manual sign-off (e.g. an approval step in order fulfillment).
- Can orchestrate non-Lambda targets too: EC2, ECS, on-premises servers (via Activities), API Gateway, SQS — not limited to Lambda-only workflows.

## Real-world use case

An online retailer builds an order-fulfillment workflow in Step Functions that validates payment, checks inventory, and — only if a high-value order is flagged for manual review — pauses on a human-approval step before triggering the shipping Lambda function, with built-in retries if the payment service is temporarily unavailable.
