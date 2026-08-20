# Amazon Inspector — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Automated security assessments — vulnerability scanning for EC2, container images in ECR, and Lambda functions |
| **Serverless?** | Fully serverless / Managed (uses SSM Agent for EC2) |
| **Security** | Checks against a CVE database; assigns a risk score per vulnerability for prioritization |
| **Resiliency / HA** | Continuous scanning of infrastructure, only when needed |
| **Performance** | Assesses container images as they're pushed to ECR, and Lambda functions as they're deployed |
| **Cost model** | Pay per resource assessed (EC2 instance, ECR image scan, Lambda function) *(gk)* |
| **Integrates with** | SSM Agent (EC2), Amazon ECR, AWS Lambda, AWS Security Hub, EventBridge |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "scan EC2 instances for OS-level vulnerabilities and unintended network exposure" | Inspector leverages SSM Agent to analyze running OS against known CVEs and network reachability |
| "scan container images pushed to ECR for vulnerabilities" | Inspector assesses container images as they are pushed |
| "identify vulnerable software dependencies in Lambda function code" | Inspector assesses Lambda functions as they are deployed |
| "prioritize which vulnerabilities to fix first" | Inspector risk score per finding |
| "send vulnerability findings to a central dashboard/automation" | Inspector integrates with Security Hub and EventBridge |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Detect PII in S3" | Inspector only covers EC2/ECR/Lambda vulnerability scanning, not data classification | Amazon Macie |
| "Detect live threats/anomalous account behavior" | Inspector is proactive vulnerability scanning, not behavioral threat detection | Amazon GuardDuty |
| "Assess RDS or on-prem servers" | Inspector's scope is EC2, ECR container images, and Lambda only | N/A — not covered by Inspector |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Scope | **EC2, ECR container images, Lambda functions** only | |
| Vulnerability database | **CVE** | |
