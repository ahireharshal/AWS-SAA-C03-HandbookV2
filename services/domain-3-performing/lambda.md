# AWS Lambda — Serverless/Compute (Domain(s): 2, 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Run code ("functions") on-demand without provisioning or managing servers; scaling is automatic |
| **Serverless?** | Fully serverless |
| **Security** | Execution role (IAM) per function; by default launched outside your VPC (in an AWS-owned VPC) so it cannot reach VPC-only resources (RDS, ElastiCache, internal ELB) unless explicitly placed in your VPC (Lambda creates an ENI in your subnets — requires VPC ID, subnets, security groups) |
| **Resiliency / HA** | Async invocations retry automatically on throttling (429) or system errors (500-series), returning the event to be retried for up to **6 hours**, with exponential backoff from **1 second** up to a max of **5 minutes**; after exhausting retries, events can go to a configured DLQ |
| **Performance** | Cold start on new instances (init code runs before handler); Provisioned Concurrency pre-allocates warm instances to eliminate cold starts; Lambda SnapStart improves performance up to **10x** at no extra cost (Java, Python, .NET) by invoking from a pre-initialized snapshot; increasing RAM also increases CPU and network allocation |
| **Cost model** | Pay per request + pay per duration (billed in 1 ms increments); Free tier: **1,000,000** requests and **400,000** GB-seconds of compute per month free; after free tier: **$0.20** per 1M requests, **$1.00** per 600,000 GB-seconds |
| **Integrates with** | API Gateway, Kinesis, DynamoDB (Streams), S3, CloudFront (Lambda@Edge), CloudWatch Events/Logs, SNS, SQS, Cognito, EventBridge, RDS/Aurora (invoke Lambda from PostgreSQL/Aurora MySQL) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run code only in response to events, no idle server cost" | Lambda runs on-demand, pay per request/duration, automatic scaling |
| "process S3 upload to generate a thumbnail" | Classic S3 event → Lambda trigger pattern |
| "serverless CRON job / scheduled task" | EventBridge (CloudWatch Events) schedule rule triggers Lambda |
| "need consistently low latency, cannot tolerate cold starts" | Provisioned Concurrency (or SnapStart for Java/Python/.NET) removes/reduces cold start latency |
| "Lambda function needs to reach an RDS/ElastiCache instance inside a VPC" | Deploy the Lambda function inside the VPC (ENI in your subnets, with a security group) |
| "Lambda opening too many DB connections under load" | Add RDS Proxy — pools/shares connections, reduces failover time by **66%**, supports IAM auth |
| "customize CDN requests/responses at the edge with low latency, millions of req/s" | CloudFront Functions (lightweight JS, sub-ms) |
| "edge logic needing network access, larger memory, or 3rd-party libraries" | Lambda@Edge (Node.js/Python, up to **10 GB** RAM, network/file access) |
| "process database changes and trigger downstream logic (e.g., welcome email)" | RDS/Aurora can invoke Lambda directly (PostgreSQL, Aurora MySQL), or via DynamoDB Streams |
| "arbitrary custom runtime (Rust, Go) or Docker container as a function" | Lambda Container Image implementing the Lambda Runtime API |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "long-running process (over 15 minutes)" | Lambda max execution time is **900 seconds (15 minutes)** | ECS/Fargate, EC2, or Step Functions to orchestrate longer workflows |
| "need to run arbitrary Docker images with full OS control" | Lambda Container Image must implement the Lambda Runtime API — not for arbitrary Docker workloads | ECS / Fargate |
| "very high sustained concurrency beyond account limits with no throttle risk" | Default concurrency limit is **1,000** concurrent executions per region (raisable via support ticket); unreserved functions can throttle each other | Reserved/Provisioned Concurrency, or re-architect with SQS buffering |
| "need millions of requests/second edge customization with sub-ms latency" | Lambda@Edge scales to thousands of req/s, not millions, and has higher latency | CloudFront Functions |
| "state machine / multi-step orchestration with retries and conditions" | Lambda executes one function; orchestrating many steps in a single function is an anti-pattern | AWS Step Functions |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Memory allocation range | **128 MB – 10 GB** | 1 MB increments |
| Max execution timeout | **900 seconds** (15 minutes) | |
| Environment variables size | **4 KB** | |
| /tmp disk capacity | **512 MB – 10 GB** | |
| Default concurrency limit (per region) | **1,000** | Raisable via support ticket |
| Deployment package (zip, compressed) | **50 MB** | |
| Deployment package (uncompressed) | **250 MB** | |
| Free tier requests/month | **1,000,000** | |
| Free tier compute | **400,000 GB-seconds**/month | = 400,000 sec at 1 GB RAM, or 3,200,000 sec at 128 MB RAM |
| Price per 1M requests (after free tier) | **$0.20** | $0.0000002 per request |
| Price per 600,000 GB-seconds (after free tier) | **$1.00** | |
| Async retry window | Up to **6 hours** | Exponential backoff **1 sec → max 5 min** |
| RDS Proxy failover time reduction | **66%** | |
| DAX default cache TTL | **5 minutes** | (DynamoDB Accelerator, commonly paired with Lambda) |
| SnapStart performance improvement | Up to **10x** | Java, Python, .NET; no extra cost |
| CloudFront Functions max execution time | **< 1 ms** | vs Lambda@Edge **5–10 seconds** |
| CloudFront Functions max memory | **2 MB** | vs Lambda@Edge **128 MB – 10 GB** |
| CloudFront Functions max package size | **10 KB** | vs Lambda@Edge **1 MB – 50 MB** |

## Exam key points

- 15-minute max execution time is the hard ceiling that rules Lambda out for any "long-running batch job" scenario — the answer becomes ECS/Fargate, EC2, or Step Functions for orchestration.
- Lambda is not automatically in your VPC — by default it can't reach RDS/ElastiCache/internal ELBs unless you explicitly attach it to your VPC (which then costs an ENI and adds cold-start latency).
- Lambda@Edge vs CloudFront Functions: CloudFront Functions are for lightweight, sub-ms, millions-of-req/s edge logic (viewer request/response only); Lambda@Edge is for heavier logic needing more memory, runtime, or network access, at higher latency and lower scale.
- Provisioned Concurrency and SnapStart both target cold starts but differently: Provisioned Concurrency keeps instances warm continuously (costs money even when idle); SnapStart resumes from a pre-initialized snapshot (Java/Python/.NET only, no extra cost).
- Default concurrency limit is 1,000 per region — a scenario about one function starving others under load points to Reserved Concurrency, not just "add more Lambda."
- Lambda is single-function execution — a question describing multi-step state with retries/branching/waiting is a Step Functions problem, not "chain more Lambdas together."

## Real-world use case

A photo-sharing app triggers a Lambda function on every S3 upload event to generate a thumbnail and write it back to S3; because traffic is bursty (mostly idle overnight, spiky during the day), Lambda's pay-per-invocation model avoids paying for idle EC2 capacity, and S3 event notifications remove the need for any polling infrastructure.

## Architecture Diagrams

![RDS Proxy pooling and sharing DB connections between VPC-deployed Lambda functions and an RDS instance, avoiding connection exhaustion under high concurrency.](../../assets/domain-3-performing/lambda-with-rds-proxy.png)
*Source: course slide 463*
