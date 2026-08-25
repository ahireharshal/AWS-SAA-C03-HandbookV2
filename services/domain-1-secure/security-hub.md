# AWS Security Hub — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Aggregates, organizes, and prioritizes security findings/alerts from multiple AWS security services and partner tools into one dashboard *(gk — not in this slide range)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Runs automated, continuous compliance checks against security standards (e.g., CIS AWS Foundations, PCI DSS) *(gk)* |
| **Resiliency / HA** | Regional; supports multi-account aggregation via a delegated administrator with AWS Organizations *(gk)* |
| **Performance** | Continuous checks; findings normalized into AWS Security Finding Format (ASFF) *(gk)* |
| **Cost model** | Pay per security check + per finding ingested *(gk)* |
| **Integrates with** | GuardDuty, Inspector, Macie, IAM Access Analyzer, Config, EventBridge, 3rd-party security tools |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "single pane of glass for security findings across GuardDuty, Inspector, Macie" | Security Hub aggregates findings from these + partner tools *(gk)* |
| "check compliance against CIS/PCI DSS benchmarks automatically" | Security Hub runs automated compliance standard checks *(gk)* |
| "centralize security posture across an AWS Organization" | Multi-account aggregation via delegated administrator *(gk)* |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need the actual threat detection engine" | Security Hub aggregates findings, it doesn't generate GuardDuty-style behavioral detections itself | Amazon GuardDuty (feeds Security Hub) |
| "Need vulnerability scanning of EC2/ECR/Lambda" | Security Hub is an aggregator, not a scanner | Amazon Inspector (feeds Security Hub) |
| "Track resource configuration compliance history" | Security Hub shows current findings/standards, not the detailed config timeline | AWS Config |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Finding format | **AWS Security Finding Format (ASFF)** | *(gk)* |
| Common standards checked | **CIS AWS Foundations, PCI DSS** | *(gk)* |

## Exam key points

- Security Hub is the aggregator/dashboard, not a detection engine — it normalizes and consolidates findings from GuardDuty, Inspector, Macie, IAM Access Analyzer, Config, and partner tools into one place using ASFF
- If a question wants "one pane of glass" for security across multiple services or accounts, Security Hub is the answer; if it wants the actual detection logic (threats, vulnerabilities, PII), pick the specific underlying service instead
- Runs automated, continuous compliance checks against named standards like CIS AWS Foundations and PCI DSS, distinct from Config's resource-configuration compliance rules
- Supports multi-account aggregation through a delegated administrator under AWS Organizations, mirroring the pattern used by GuardDuty

## Real-world use case

A company running dozens of AWS accounts under an Organization designates one account as the Security Hub delegated administrator, so its security team can see GuardDuty threat findings, Inspector vulnerabilities, and Macie PII alerts from every account in a single consolidated dashboard instead of logging into each account separately.
