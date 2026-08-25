# AWS Network Firewall — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Managed, stateful, VPC-level network firewall — filters traffic to/from/between VPCs at L3-L7 *(gk — appears only as a Firewall Manager rule type in this slide range)* |
| **Serverless?** | Fully serverless / Managed *(gk)* |
| **Security** | Supports stateful and stateless rule groups, intrusion detection/prevention (IDS/IPS) style rules, domain-name filtering *(gk)* |
| **Resiliency / HA** | Deployed across multiple AZs within a VPC *(gk)* |
| **Performance** | Scales automatically with traffic *(gk)* |
| **Cost model** | Pay per firewall endpoint-hour + per GB processed *(gk)* |
| **Integrates with** | VPC (deployed via endpoints in a dedicated subnet), AWS Firewall Manager (org-wide deployment) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "need a stateful, VPC-wide firewall for all traffic, not just HTTP" | Network Firewall inspects all traffic (any protocol) at the VPC level, unlike WAF (HTTP only) *(gk)* |
| "filter outbound traffic to specific domain names" | Network Firewall supports domain-name filtering *(gk)* |
| "need IDS/IPS-style deep packet inspection within a VPC" | Network Firewall stateful rule groups *(gk)* |
| "centrally deploy the same VPC firewall rules across the Organization" | AWS Firewall Manager can manage Network Firewall policies org-wide |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just need basic stateless allow/deny by IP and port at the subnet boundary" | Network Firewall is heavier/costlier than needed for simple stateless filtering | Network ACLs |
| "Just need instance-level stateful allow rules" | Network Firewall operates at the VPC level, not per-ENI | Security Groups |
| "Only need to filter/inspect HTTP(S) web application traffic" | Network Firewall is broad L3-L7 traffic filtering; WAF is purpose-built and cheaper for HTTP-only needs | AWS WAF |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Traffic layers inspected | **L3–L7** (all protocols) | *(gk)* — vs WAF's L7 HTTP-only scope |
| Deployment unit | Firewall endpoint per **AZ** | *(gk)* |

## Exam key points

- Network Firewall inspects all protocols at L3-L7 across an entire VPC; WAF only inspects HTTP(S) traffic on specific integrated services (ALB, CloudFront, API Gateway, AppSync) — pick based on whether the traffic is HTTP-only or general/non-HTTP
- Sits above Security Groups (instance-level) and NACLs (subnet-level, stateless-only) in capability — use it when you need stateful, IDS/IPS-style deep packet inspection or domain-name filtering at the VPC boundary
- Overkill for simple stateless allow/deny by IP+port (NACLs) or simple instance-level allow rules (Security Groups) — those are cheaper and simpler when that's all that's needed
- Can be centrally deployed org-wide via AWS Firewall Manager, just like WAF and Shield Advanced policies

## Real-world use case

A company running a hybrid on-prem/AWS network needs to block all outbound traffic to known malicious domains and inspect non-HTTP protocol traffic (e.g., FTP, custom TCP) leaving its VPC — something WAF can't do since it's HTTP-only — so it deploys AWS Network Firewall with domain-name filtering rules across every AZ in the VPC.
