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
