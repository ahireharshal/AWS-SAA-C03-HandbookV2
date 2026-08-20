# Amazon QLDB — Database (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Ledger database: immutable, cryptographically verifiable transaction log *(gk)* |
| **Serverless?** | Fully managed / serverless *(gk)* |
| **Security** | IAM, encryption at rest and in transit *(gk)* |
| **Resiliency / HA** | Fully managed, replicated across multiple AZ *(gk)* |
| **Performance** | Designed for **2-3x** better throughput than common ledger blockchain frameworks *(gk)* |
| **Cost model** | Pay for I/O, storage, and journal storage *(gk)* |
| **Integrates with** | Used where a centrally-owned, trusted authority needs an audit trail (banking, supply chain) *(gk)* |

## Key concepts

| Concept | Detail |
|---|---|
| **Immutable journal** | Every change is appended, never deleted or modified — full history is cryptographically verifiable *(gk)* |
| **Not a blockchain** | Single trusted central owner (AWS/you), unlike decentralized blockchain networks *(gk)* |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "immutable audit trail", "cryptographically verifiable ledger" | Purpose-built ledger database with built-in verification *(gk)* |
| "who changed what and when, complete history" | Append-only journal preserves full change history *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need decentralized multi-party trust (no single owner)" | QLDB has one central trusted owner, not decentralized | Managed Blockchain *(gk)* |
| "General relational transactional workload" | Ledger use case is narrower (audit trail), not general OLTP | RDS / Aurora |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't cover QLDB numeric limits; not detailed in source deck |
