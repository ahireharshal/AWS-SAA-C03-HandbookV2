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
