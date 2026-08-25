# Amazon EventBridge — Application Integration (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Serverless event bus that routes events from AWS services, SaaS partners, and custom apps to targets, based on rules (formerly CloudWatch Events) |
| **Serverless?** | Fully serverless |
| **Security** | Resource-based policies per event bus (e.g., allow/deny events from another AWS account or region); use case: aggregate all events from an AWS Organization into one central account/region |
| **Resiliency / HA** | Events can be archived (all or filtered) sent to an event bus, indefinitely or for a set period, with the ability to replay archived events |
| **Performance** | Event Pattern rules filter events (optional); supports Schedule (cron) rules and Event Pattern rules reacting to a service action |
| **Cost model** | Pay per event published/matched; no infrastructure to manage; cost angle: use filtering in rules instead of downstream Lambda filtering to reduce invocations *(gk)* |
| **Integrates with** | Sources: EC2, CodeBuild, S3 events, Trusted Advisor, CloudTrail (any API call), Schedule/Cron; Targets: Lambda, AWS Batch, ECS Task, SQS, SNS, Kinesis Data Streams, Step Functions, CodePipeline, CodeBuild, SSM, EC2 Actions |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run a task every hour", "cron job on Lambda" | EventBridge Schedule rule triggers a Lambda function (or ECS task) on a fixed interval |
| "react to a specific AWS API call", "detect IAM root user sign-in" | Event Pattern rule matches CloudTrail-sourced API events and routes to SNS/Lambda |
| "aggregate events across multiple AWS accounts/regions into one place" | Event bus resource-based policy allows PutEvents from other accounts; central event bus pattern |
| "need to know the structure of events in advance", "generate code from event schema" | EventBridge Schema Registry infers/stores schema, versioned, generates code bindings |
| "replay past events for reprocessing" | EventBridge event archive + replay capability |
| "route events from SaaS partners (Datadog, Zendesk, etc.)" | Partner event buses / SaaS partner integration |
| "run an ECS task on a schedule or on S3 upload" | EventBridge rule targets "Run ECS Task" (Fargate) on schedule or on object-created event |
| "detect and notify on stopped/failed ECS tasks" | EventBridge event pattern on ECS task state change → SNS notification |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "simple pub/sub, one publish many subscribers, no schema needs" | EventBridge is heavier-weight (event bus + rules); SNS is simpler for basic fan-out | Amazon SNS |
| "queue-based decoupling with per-message visibility timeout" | EventBridge routes events by rule matching, not a poll/visibility-timeout queue model | Amazon SQS |
| "high-throughput real-time streaming with replay by shard" | EventBridge event archive/replay is coarser than Kinesis' shard-based stream replay | Amazon Kinesis Data Streams |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Default event bus | Provided per account | Custom event buses can also be created |
| Event archive retention | Indefinite or set period | Configurable per archive |
| Cross-account/region access | Via resource-based policy on the event bus | |

## Exam key points

- EventBridge (formerly CloudWatch Events) is the answer for content-based routing across many AWS/SaaS/custom sources with schema discovery — SNS is simpler pub/sub without a schema registry, SQS is a plain queue, and Kinesis is for high-throughput ordered streaming with shard-based replay.
- Event Pattern rules react to specific API activity captured by CloudTrail (e.g. a root sign-in, a security group change) — this is the "detect a specific AWS API call and notify" pattern.
- Schedule (cron) rules replace/extend CloudWatch's old scheduled-event feature for running Lambda/ECS tasks on a fixed interval.
- Archive + Replay lets you resend past events to targets for reprocessing — coarser-grained than Kinesis's shard-based replay but simpler to use.
- Resource-based policies on an event bus enable a central "aggregator" account that ingests events from every account/region in an AWS Organization.

## Real-world use case

A company centralizes security monitoring by having EventBridge rules in every member account of its AWS Organization forward CloudTrail-sourced events — like IAM root sign-ins or unauthorized security group changes — into a central security account's event bus, which then routes matching events to an SNS topic that pages the on-call security engineer.

## Architecture Diagrams

![API calls logged by CloudTrail trigger EventBridge rules, which notify via SNS - used to react to specific API activity (e.g. a security group change).](../../assets/domain-2-resilient/eventbridge-cloudtrail-api-call-flow.png)
*Source: course slide 611*
