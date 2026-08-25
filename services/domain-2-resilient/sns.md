# Amazon SNS — Application Integration (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Fully managed pub/sub messaging: one producer publishes to a topic, many subscribers receive it |
| **Serverless?** | Fully serverless |
| **Security** | IAM policies for API access; SNS access policies (similar to S3 bucket policies) for cross-account access and letting other services (S3, CloudWatch, etc.) publish; in-flight encryption via HTTPS, at-rest encryption via KMS, optional client-side encryption |
| **Resiliency / HA** | Data is **not persisted** — a message is lost if not delivered to a subscriber that isn't up (unlike SQS); fronting subscribers with SQS adds persistence/retry |
| **Performance** | No need to provision throughput; near-instant push delivery; FIFO topics share SQS FIFO's throughput limits (**300/3,000 msg/s**) |
| **Cost model** | Pay per publish/notification delivered; no infra to manage; cost-optimization angle: use filter policies so subscribers only get relevant messages (avoids wasted downstream processing) |
| **Integrates with** | SQS (fan-out), Lambda, Kinesis Data Firehose, HTTP(S) endpoints, Email, SMS/Mobile push; native publishers: CloudWatch Alarms, AWS Budgets, ASG notifications, S3 events, DynamoDB, CloudFormation, DMS, RDS events |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "send one message to many receivers", "notify multiple systems of the same event" | SNS pub/sub — one publish, many subscriptions, each subscriber gets all messages |
| "fan-out to SQS queues", "decouple with persistence and retries per consumer" | SNS + SQS fan-out: push once to SNS, each subscribed SQS queue gets its own durable copy with retry/delay |
| "only some subscribers care about certain message types" | SNS Message Filtering — JSON filter policy per subscription; subscriptions without a filter get every message |
| "ordered pub/sub with deduplication" | SNS FIFO topic + SQS FIFO subscribers — ordering by Message Group ID, dedup by Deduplication ID or content-based |
| "send the same S3 event to multiple SQS queues" | S3 only allows one event rule per prefix/event type; fan out via SNS topic to multiple SQS queues |
| "CloudWatch alarm should email/SMS someone" | CloudWatch Alarms publish directly to an SNS topic for notification |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "durable queue, message must not be lost if no consumer is up" | SNS doesn't persist messages — undelivered messages are lost | Amazon SQS (or SNS+SQS fan-out for durability) |
| "consumers pull messages at their own pace" | SNS pushes messages to subscribers; it isn't a pull/poll model | Amazon SQS |
| "content-based routing across many custom event sources/SaaS partners with schema discovery" | SNS filtering is simpler pub/sub filtering, not a full event bus with schema registry | Amazon EventBridge |
| "real-time streaming/replay of high-volume data" | SNS has no storage/replay capability | Amazon Kinesis Data Streams |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max subscriptions per topic | **12,500,000** | |
| Max topics per account | **100,000** | |
| FIFO topic throughput | Same as SQS FIFO: **300 msg/s** (no batching) / **3,000 msg/s** (with batching) | |
| Cross-region delivery | Supported | SNS→SQS fan-out works with SQS queues in other regions |

## Exam key points

- SNS pushes to subscribers and does NOT persist undelivered messages — if a subscriber is down when a message is published, that message is lost. Front subscribers with SQS (fan-out) whenever durability/retry is required.
- SNS is one-to-many push (pub/sub); SQS is one-to-one pull (queue); EventBridge is a full event bus with schema registry and richer content-based routing across many sources — pick based on "many receivers of the same message" (SNS), "single consumer decoupling" (SQS), or "route by event content/schema from many sources" (EventBridge).
- The SNS+SQS fan-out pattern is the standard fix when S3 needs to notify multiple consumers, since an S3 bucket only allows one event notification rule per prefix/event type.
- SNS FIFO topics inherit SQS FIFO's throughput ceiling (300 msg/s without batching, 3,000 msg/s with batching) and require FIFO SQS subscribers for ordering/dedup guarantees.
- Message filtering (JSON filter policies) lets each subscription receive only relevant messages, cutting downstream processing cost — a subscription with no filter policy gets everything.

## Real-world use case

An e-commerce order system publishes a single "OrderPlaced" event to an SNS topic, which fans out to three independent SQS queues — one for inventory decrement, one for the shipping service, and one for the customer notification service — so each downstream system processes the same event at its own pace, and if one consumer's queue backs up or fails, the others are unaffected.

## Architecture Diagrams

![SNS fan-out: one publish to an SNS topic delivered to multiple independent SQS queues for parallel processing.](../../assets/domain-2-resilient/sns-sqs-fan-out.png)
*Source: course slide 399*
