# AWS Migration Services Overview — Migration (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Light combined overview of AWS's discovery, lift-and-shift, and tracking tools used before/during a migration project |
| **Serverless?** | Managed |
| **Security** | Standard IAM controls; agents run with least-privilege roles |
| **Resiliency / HA** | N/A — project/tooling services, not production runtime services |
| **Performance** | N/A |
| **Cost model** | Application Discovery Service and Migration Hub: no additional charge for the service itself; MGN: pay for the target EC2/EBS resources created |
| **Integrates with** | AWS Migration Hub aggregates data from Application Discovery Service, DMS, and MGN |

## AWS Application Discovery Service

| Field | Detail |
|---|---|
| Purpose | Gather information about on-premises data centers to plan a migration project |
| Agentless Discovery | AWS Agentless Discovery Connector — VM inventory, configuration, and performance history (CPU, memory, disk) |
| Agent-based Discovery | AWS Application Discovery Agent — system configuration, performance, running processes, network connection details between systems |
| Output | Server utilization data and dependency mapping, viewable in AWS Migration Hub |

## AWS Application Migration Service (MGN)

| Field | Detail |
|---|---|
| Purpose | Lift-and-shift (rehost) migration of physical, virtual, and cloud-based servers to run natively on AWS |
| Predecessor | The "AWS evolution" of CloudEndure Migration; replaces the older AWS Server Migration Service (SMS) |
| Mechanism | AWS Replication Agent performs continuous replication into a low-cost staging area, then cutover to production target EC2/EBS instances |
| Downside minimized | Minimal downtime, reduced migration cost |
| Supports | Wide range of platforms, operating systems, and databases |

## AWS Migration Hub

| Field | Detail |
|---|---|
| Purpose | Central place to track migration progress across tools (Application Discovery Service, DMS, MGN) *(gk, referenced in slides)* |
| Value | Single pane of glass instead of checking each migration tool separately |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "understand on-prem server utilization/dependencies before migrating" | Application Discovery Service |
| "lift-and-shift physical/virtual servers to EC2 with minimal downtime" | Application Migration Service (MGN) |
| "track progress of a migration across multiple tools/servers" | AWS Migration Hub |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Application Discovery Service to actually perform the migration | It only **gathers information**, it doesn't move anything | Application Migration Service (MGN) or DMS |
| MGN for database-only migrations needing schema conversion | MGN replicates whole servers, not database-schema-aware | AWS DMS + SCT |
| Using AWS Server Migration Service (SMS) today | SMS is the deprecated predecessor | Application Migration Service (MGN) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | These are project/tooling services without hard numeric limits emphasized in the source material |

## Exam key points

- Application Discovery Service only gathers information (agentless VM inventory or agent-based process/network data) — it never moves anything
- MGN (Application Migration Service) is the current AWS-recommended lift-and-shift tool, replacing the deprecated Server Migration Service (SMS) — if a question mentions SMS, the modern answer is MGN
- MGN replicates whole servers (any OS/platform) into a low-cost staging area, then cuts over — it is not database-schema-aware (that's DMS + SCT)
- Migration Hub is purely a tracking/aggregation dashboard across Discovery, DMS, and MGN — it doesn't perform migrations itself
- Typical exam-tested sequence: Discover (Application Discovery Service) → Track (Migration Hub) → Migrate (MGN for servers, DMS for databases)

## Real-world use case

An enterprise IT team planning a large data-center exit first runs AWS Application Discovery Service (agentless connector) for a month to map server utilization and dependencies, uses Migration Hub to consolidate that data, then migrates application servers with MGN and the underlying databases with DMS — tracking every wave's progress from a single Migration Hub dashboard.
