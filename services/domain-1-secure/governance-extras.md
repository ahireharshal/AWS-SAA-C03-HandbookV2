# AWS Artifact, Audit Manager & Amazon Detective — Security/Governance (Domain(s): 1)

*(gk — none of these three appear in this slide range; general knowledge summary for exam coverage)*

## AWS Artifact

| Field | Detail |
|---|---|
| **Purpose** | On-demand, self-service portal for AWS compliance reports (SOC, PCI, ISO) and agreements (BAA, NDA) *(gk)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Read-only access to AWS's own audited compliance artifacts; no data of yours is stored here *(gk)* |
| **Cost model** | Free *(gk)* |

| Scenario keyword | Why this service fits |
|---|---|
| "download AWS's SOC 2 report / PCI DSS attestation for our auditors" | AWS Artifact provides these documents directly *(gk)* |
| "accept AWS's Business Associate Addendum (BAA) for HIPAA" | AWS Artifact Agreements *(gk)* |

## AWS Audit Manager

| Field | Detail |
|---|---|
| **Purpose** | Continuously audits AWS usage to simplify assessing risk and compliance against frameworks (e.g., PCI DSS, GDPR) *(gk)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Automatically collects evidence from CloudTrail, Config, Security Hub for chosen framework controls *(gk)* |
| **Cost model** | Pay per assessment resource evaluated *(gk)* |

| Scenario keyword | Why this service fits |
|---|---|
| "continuously collect evidence for an upcoming compliance audit" | Audit Manager automates evidence collection against a chosen framework *(gk)* |
| "map AWS resource configs to specific compliance controls automatically" | Audit Manager prebuilt frameworks *(gk)* |

## Amazon Detective

| Field | Detail |
|---|---|
| **Purpose** | Analyzes, investigates, and visualizes security data to quickly identify the root cause of findings (e.g., from GuardDuty) *(gk)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Builds a graph model from VPC Flow Logs, CloudTrail, GuardDuty findings to visualize relationships over time *(gk)* |
| **Cost model** | Pay per GB of data ingested *(gk)* |

| Scenario keyword | Why this service fits |
|---|---|
| "investigate the root cause of a GuardDuty finding, visualize related entities over time" | Detective's graph-based investigation is purpose-built for this *(gk)* |
| "need to understand the security-related relationships across resources after an incident" | Detective visualizes/correlates cross-log activity *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need to generate the initial threat finding" | Detective investigates findings, it doesn't generate them | Amazon GuardDuty *(gk)* |
| "Need AWS's compliance certifications for internal use" | Audit Manager builds YOUR compliance evidence, not AWS's own reports | AWS Artifact *(gk)* |
| "Need continuous automated evidence collection against a framework" | Artifact only provides static AWS-authored reports, no evidence automation | AWS Audit Manager *(gk)* |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | — | No hard numbers surfaced in source material; all facts *(gk)* |
