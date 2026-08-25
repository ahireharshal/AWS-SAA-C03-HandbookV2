# AWS X-Ray — Management/Observability (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Distributed tracing — visualizes and analyzes requests as they travel across microservices to pinpoint latency and errors *(gk — not in this slide range; exam guide lists X-Ray under Domain 2.2 workload visibility)* |
| **Serverless?** | Fully serverless / Managed (X-Ray daemon or auto-instrumentation on Lambda) *(gk)* |
| **Security** | IAM controls who can write/read trace data; traces encrypted at rest by default *(gk)* |
| **Resiliency / HA** | Regional service; sampling reduces load so tracing doesn't become a bottleneck *(gk)* |
| **Performance** | Provides a Service Map showing latency, error, and fault rates per node/edge in near real time *(gk)* |
| **Cost model** | Pay per trace recorded and per trace retrieved/scanned; sampling rules reduce cost *(gk)* |
| **Integrates with** | Lambda, API Gateway, ECS/EKS, EC2 (via X-Ray daemon), SDKs for instrumentation, CloudWatch (ServiceLens) *(gk)* |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "identify which microservice in a request chain is causing latency" | X-Ray builds a Service Map from segments/subsegments across the call chain *(gk)* |
| "workload visibility across a distributed/microservices architecture" | Named explicitly in exam guide Domain 2.2 as the workload-visibility tool *(gk)* |
| "trace a request end-to-end through API Gateway -> Lambda -> DynamoDB" | X-Ray segments (per service) and subsegments (per downstream call) capture the full path *(gk)* |
| "find the root cause of intermittent errors in a serverless app" | X-Ray traces + annotations/metadata pinpoint the failing segment *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need CPU/memory/network metrics" | X-Ray traces requests, it isn't a general resource-metrics tool | Amazon CloudWatch *(gk)* |
| "Need Lambda-specific cold-start/memory diagnostics only" | CloudWatch Lambda Insights is purpose-built for that; X-Ray is for cross-service tracing | CloudWatch Lambda Insights |
| "Audit who called which API" | X-Ray traces application requests, not IAM/API-call audit history | AWS CloudTrail |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Trace components | **Segments** (per service) and **subsegments** (per sub-call) | *(gk)* |
| Default sampling | **1 request/sec + 5%** of additional requests *(gk)* | verify against current AWS docs *(gk)* |

## Exam key points

- X-Ray traces individual requests end-to-end across services (segments per service, subsegments per downstream call) — it is request-tracing, not general resource metrics; CloudWatch is the answer for CPU/memory/network metrics *(gk)*.
- Use X-Ray specifically when a question asks to find which microservice/hop in a distributed call chain is causing latency or errors — its Service Map visualizes latency/error/fault rates per node and edge *(gk)*.
- X-Ray is not an API-call audit tool — "who called which API" is CloudTrail's job, not X-Ray's *(gk)*.
- For Lambda-specific cold-start/memory diagnostics only (not cross-service tracing), CloudWatch Lambda Insights is the more targeted tool *(gk)*.
- Sampling exists so tracing overhead doesn't become a bottleneck at high request volume — expect a "reduce X-Ray cost/overhead" question to point at adjusting sampling rules *(gk)*.

## Real-world use case

A team running a serverless order API (API Gateway → Lambda → DynamoDB, with a downstream call to a third-party payment API) sees intermittent slow responses and can't tell which hop is responsible. Instrumenting the stack with X-Ray produces a Service Map showing that the third-party payment API call is the latency bottleneck, letting the team add a timeout and retry there instead of over-provisioning Lambda. *(gk)*
