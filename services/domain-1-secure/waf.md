# AWS WAF — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Layer 7 (HTTP) web application firewall protecting against common web exploits (SQL injection, XSS) |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Web ACL rules: IP sets, HTTP header/body/URI matching, size constraints, geo-match, rate-based rules |
| **Resiliency / HA** | Web ACLs are Regional, except for CloudFront (global) |
| **Performance** | Rate-based rules count occurrences of events for DDoS-style protection at L7 |
| **Cost model** | Pay per Web ACL, per rule, per request evaluated *(gk)* |
| **Integrates with** | Application Load Balancer, API Gateway, CloudFront, AppSync GraphQL API, Cognito User Pool |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "protect against SQL injection or XSS" | WAF Web ACL rules matching HTTP headers/body/URI strings |
| "block traffic by country" | Geo-match rule in a Web ACL |
| "rate-limit/block IPs making excessive requests" | Rate-based rules |
| "protect an ALB, API Gateway, CloudFront, AppSync, or Cognito User Pool at L7" | WAF deploys directly on all of these |
| "reusable set of rules across multiple Web ACLs" | Rule Groups |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Protect a Network Load Balancer (Layer 4)" | WAF does not support NLB directly | Use Global Accelerator (fixed IP) + WAF on an ALB behind it, or Shield/Network ACLs for L4 |
| "Protect against volumetric/network-layer DDoS (SYN/UDP floods)" | WAF operates at L7 (HTTP), not L3/L4 | AWS Shield (Standard/Advanced) |
| "Need a general stateful firewall at the VPC/subnet level for all protocols" | WAF only inspects HTTP(S) traffic on specific integrated services | AWS Network Firewall |
| "Manage WAF rules consistently across many AWS accounts automatically" | Native WAF is per Web ACL/account, not centrally orchestrated | AWS Firewall Manager (with WAF) |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max IPs per IP Set | **10,000** | use multiple rules/sets for more |
| Web ACL scope | Regional, except **CloudFront** (global) | |
| Layer protected | **Layer 7 (HTTP)** | |

## Exam key points

- WAF = L7 HTTP-specific exploits (SQLi, XSS, bad bots, rate-limiting); Shield = L3/L4 volumetric DDoS; Network Firewall = general L3-L7 VPC-wide filtering for all protocols — match the attack layer/type in the question to the right service
- WAF cannot protect a Network Load Balancer directly (NLB is L4) — put an ALB behind it, or front the NLB with Global Accelerator plus WAF on an ALB elsewhere
- Web ACLs are regional except for CloudFront, which is global — a common "where do I attach this" trap
- Blocking by client IP must happen at the WAF layer in front of CloudFront, not at an ALB's Security Group/NACL, because those only ever see CloudFront's own IPs, not the original client's
- Rule Groups let you reuse the same rule set across multiple Web ACLs instead of duplicating rules
- Managing WAF consistently across many accounts requires AWS Firewall Manager — native WAF is scoped per Web ACL/account

## Real-world use case

An e-commerce site under a wave of credential-stuffing bot traffic attaches a WAF Web ACL to its CloudFront distribution with a rate-based rule limiting requests per IP and a managed rule group blocking known bad bot signatures, stopping the attack at the edge before it ever reaches the origin ALB.

## Architecture Diagrams

![Why an IP block must sit at WAF in front of CloudFront: an ALB-level NACL/SG block only sees CloudFront's own IPs, not the client's.](../../assets/domain-1-secure/waf-blocking-ip-alb-cloudfront-layers.png)
*Source: course slide 814*
