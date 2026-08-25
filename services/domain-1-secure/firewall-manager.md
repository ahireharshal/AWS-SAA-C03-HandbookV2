# AWS Firewall Manager — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Centrally manage firewall/security rules across all accounts in an AWS Organization |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Security policy = common set of rules applied org-wide: WAF rules, Shield Advanced, Security Groups, Network Firewall, Route 53 Resolver DNS Firewall |
| **Resiliency / HA** | Policies created at the region level; automatically applied to new resources as they're created |
| **Performance** | N/A (control plane) |
| **Cost model** | Pay per policy per account/resource *(gk)* |
| **Integrates with** | AWS WAF, AWS Shield Advanced, Security Groups (EC2/ALB/ENI), AWS Network Firewall, Route 53 Resolver DNS Firewall, AWS Organizations |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "apply the same WAF rules across all accounts in the Organization" | Firewall Manager security policy for WAF, org-wide |
| "ensure Shield Advanced protection is applied to all ALBs across accounts" | Firewall Manager security policy for Shield Advanced |
| "enforce consistent Security Group rules across many accounts/VPCs" | Firewall Manager security policy for Security Groups |
| "new resources automatically get the compliance-required firewall rules" | Policies auto-apply to new resources as created — good for org-wide compliance |
| "centrally manage VPC-level Network Firewall or DNS Firewall across the org" | Firewall Manager also manages Network Firewall and Route 53 Resolver DNS Firewall |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need to define Web ACL rules for one account" | Firewall Manager adds cross-account orchestration overhead when only one account is involved | AWS WAF directly |
| "Need the actual threat detection or DDoS mitigation logic" | Firewall Manager is an orchestration/deployment layer, not the underlying WAF/Shield engine | AWS WAF / AWS Shield (Firewall Manager just deploys/manages them) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Policy scope | **Region level** | applied across accounts in an Organization |
| Managed rule types | WAF, Shield Advanced, Security Groups, Network Firewall, Route 53 Resolver DNS Firewall | |

## Exam key points

- Firewall Manager doesn't do detection or filtering itself — it's a pure orchestration/deployment layer that pushes WAF, Shield Advanced, Security Group, Network Firewall, and DNS Firewall policies out across an Organization
- Requires AWS Organizations to be in use; policies are defined once and auto-applied to new accounts/resources as they appear, which is the key "compliance at scale" selling point
- If a question only involves a single account, Firewall Manager adds overhead for no benefit — go directly to WAF/Shield/Security Groups
- Policies are created at the region level, not globally

## Real-world use case

A large enterprise with 200 AWS accounts under one Organization uses Firewall Manager to guarantee that every new ALB created anywhere in the org automatically gets the same baseline WAF rule group and Shield Advanced protection, without any account team needing to remember to configure it manually.
