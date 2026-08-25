# Amazon MQ — Application Integration (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Managed message broker service supporting open, standard messaging protocols (not AWS-proprietary), for migrating traditional/on-premises brokers to AWS |
| **Serverless?** | Managed (runs on servers you don't fully manage, but it's not serverless — it doesn't scale the way SQS/SNS do) |
| **Security** | Runs inside a VPC; broker-level access control; standard AWS managed-service security (IAM for control plane) *(gk)* |
| **Resiliency / HA** | Runs Multi-AZ with failover: an ACTIVE broker in one AZ and a STANDBY broker in another AZ, backed by shared Amazon EFS storage; client fails over automatically to the standby |
| **Performance** | Does not scale as much as SQS/SNS — broker capacity is bounded by the underlying instance |
| **Cost model** | Pay for broker instance uptime (and storage), similar to a managed EC2-based service, not per-request like SQS/SNS *(gk)* |
| **Integrates with** | Legacy/on-prem apps using MQTT, AMQP, STOMP, Openwire, WSS protocols |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "migrating an on-premises message broker", "legacy app uses JMS/AMQP/MQTT/STOMP" | Amazon MQ speaks open protocols so you don't have to re-engineer the app to use SQS/SNS APIs |
| "need both queue and topic semantics in one broker" | Amazon MQ has both queue features (like SQS) and topic features (like SNS) in a single broker |
| "want Multi-AZ broker failover without re-architecting" | Amazon MQ supports Multi-AZ deployment with active/standby failover backed by EFS |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "cloud-native app being built from scratch, needs massive scale" | Amazon MQ doesn't scale like SQS/SNS; it's meant for migrating existing brokers, not new cloud-native design | Amazon SQS / SNS |
| "unlimited throughput, pay-per-request, no server management" | Amazon MQ runs on provisioned broker instances, not a serverless pay-per-request model | Amazon SQS / SNS |
| "need pub/sub fan-out to many AWS-native subscribers (Lambda, Kinesis)" | Amazon MQ is protocol-compatible for legacy apps, not optimized for native AWS service fan-out | Amazon SNS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| HA storage backing | Amazon EFS | Shared between ACTIVE/STANDBY brokers |
| Supported open protocols | MQTT, AMQP, STOMP, Openwire, WSS | |
| Deployment model | Multi-AZ active/standby | Automatic client failover |

## Exam key points

- Amazon MQ = "lift-and-shift" migration tool for existing brokers speaking open protocols (JMS/AMQP/MQTT/STOMP/Openwire); SQS/SNS are AWS-proprietary APIs for new cloud-native builds — pick MQ only when the question mentions a legacy protocol or existing broker.
- A single MQ broker gives you both queue semantics (like SQS) and topic semantics (like SNS) — useful when a question needs "pub/sub and point-to-point in one product."
- HA is active/standby across two AZs backed by shared EFS storage, not the elastic, effectively-infinite scaling of SQS/SNS.
- Billed for broker instance uptime, not per-request — the opposite cost model from SQS/SNS.

## Real-world use case

A company is migrating an on-premises order-processing system that uses ActiveMQ with JMS clients off of a physical data center and onto AWS without rewriting the messaging code. Amazon MQ lets them point the existing JMS/AMQP clients at a managed, Multi-AZ broker instead of re-engineering the app to call the SQS/SNS APIs.
