# Amazon SQS — Application Integration (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed message queue to decouple producers and consumers (async, pull-based) |
| **Serverless?** | Fully serverless |
| **Security** | IAM policies control API access; SQS access policies (similar to S3 bucket policies) for cross-account access and allowing other services (SNS, S3) to write to a queue; in-flight encryption via HTTPS API, at-rest encryption via KMS keys, optional client-side encryption |
| **Resiliency / HA** | Messages persisted until deleted by consumer; default retention **4 days**, up to **14 days**; at least once delivery; best-effort ordering (Standard) |
| **Performance** | Standard queue: unlimited throughput, low latency (**<10 ms** on publish and receive); FIFO queue: **300 msg/s** without batching, **3,000 msg/s** with batching |
| **Cost model** | Pay per request/API call; no infrastructure to provision; cost-optimization angle: batch requests, use long polling to cut API call volume |
| **Integrates with** | AWS Lambda, EC2/ASG consumers, SNS (fan-out), EventBridge, RDS/DynamoDB (buffer for writes), CloudWatch (queue length alarms for ASG scaling) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "decouple application tiers", "buffer database writes" | SQS absorbs traffic spikes so backend/database isn't overwhelmed; front-end and back-end scale independently |
| "process messages in strict order", "exactly-once", "deduplication ID" | Use SQS FIFO queue — ordering by Message Group ID, dedup via Deduplication ID or content-based dedup |
| "sudden spike of traffic", "1000 videos to encode instead of 10" | Async queue model absorbs spikes; consumers scale independently of producers |
| "scale consumers with Auto Scaling based on queue length" | CloudWatch metric `ApproximateNumberOfMessages` drives ASG scaling |
| "retry failed messages without losing them", "isolate poison-pill messages" | SQS Dead-Letter Queue (DLQ) captures messages that repeatedly fail processing |
| "delay individual message processing" | SQS supports per-message delay (delay queues), up to a max delay setting *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "send one message to many receivers" | SQS is one-to-one (point-to-point); a queue is consumed once per message | Amazon SNS (pub/sub) or SNS+SQS fan-out |
| "real-time streaming analytics on high-volume data" | SQS is a queue, not a stream; no replay capability, no shard-based ordering | Amazon Kinesis Data Streams |
| "guaranteed ordering with unlimited throughput" | SQS Standard has no ordering guarantee; SQS FIFO is ordered but throughput-limited (**300**/**3,000** msg/s) | Kinesis Data Streams (ordering per partition key, higher throughput) |
| "on-premises app needs JMS/AMQP protocol support" | SQS uses AWS proprietary APIs, not open messaging protocols | Amazon MQ |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Default message retention | **4 days** | Configurable |
| Maximum message retention | **14 days** | |
| Max message size | **1,024 KB** (1 MB) | Larger payloads need S3 + pointer pattern *(gk)* |
| Default visibility timeout | **30 seconds** | Message invisible to other consumers after being polled |
| Max messages per ReceiveMessage call | **10** | |
| Long polling wait time range | **1–20 seconds** | **20 sec** preferable; set via `WaitTimeSeconds` |
| Standard queue publish/receive latency | **<10 ms** | |
| FIFO throughput without batching | **300 msg/s** | |
| FIFO throughput with batching | **3,000 msg/s** | |
| SQS FIFO ordering scope | Per Message Group ID | Mandatory parameter for FIFO |

## Exam key points

- SQS is point-to-point/pull (one message consumed once); if a question needs one message delivered to many independent receivers, that's SNS pub/sub, not SQS.
- Standard queues give unlimited throughput but best-effort ordering and possible duplicate delivery; FIFO queues give strict ordering (per Message Group ID) and exactly-once processing but cap throughput at 300/3,000 msg/s — trade-off is the exam's favorite SQS question.
- Visibility timeout (default 30s) is how long a message is hidden from other consumers after being polled, not a retention setting — if processing takes longer than the timeout, the message reappears and can be processed twice.
- A Dead-Letter Queue captures messages that fail processing repeatedly (isolates "poison pill" messages) — it's a redrive policy on the source queue, not a separate service.
- Long polling (WaitTimeSeconds up to 20s) reduces empty responses and API call cost versus short polling — a cost-optimization angle that shows up in "reduce SQS costs" questions.
- Max message size is 1 MB; for larger payloads, store the object in S3 and pass a pointer/reference through the queue (the SQS Extended Client pattern).

## Real-world use case

A video-encoding platform lets users upload videos that need transcoding; upload events are pushed into an SQS queue so a fleet of worker EC2 instances (scaled by an Auto Scaling Group watching `ApproximateNumberOfMessages`) can pull and process jobs at their own pace, absorbing sudden spikes — like 1,000 uploads at once during a viral moment — without overwhelming the encoding backend.
