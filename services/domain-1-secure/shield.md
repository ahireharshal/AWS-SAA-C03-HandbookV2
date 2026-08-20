# AWS Shield — Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | DDoS protection service |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Protects against Layer 3/4 attacks (SYN/UDP floods, reflection attacks); Advanced tier adds automatic Layer 7 WAF rule deployment |
| **Resiliency / HA** | Protects EC2, ELB, CloudFront, Global Accelerator, Route 53 (Advanced) |
| **Performance** | Advanced includes protection against usage-fee spikes caused by DDoS |
| **Cost model** | Standard: free, automatic for every AWS customer; Advanced: **$3,000/month** per organization |
| **Integrates with** | WAF (auto-creates/deploys rules under Advanced), CloudFront, Global Accelerator, Route 53, ELB |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "protect against basic DDoS (SYN/UDP floods) at no extra cost" | Shield Standard — free, automatically active for every AWS account |
| "need 24/7 access to a DDoS response team (DRT)" | Shield Advanced |
| "protect against higher bills caused by DDoS traffic spikes" | Shield Advanced cost protection |
| "need automatic L7 mitigation via WAF rules during an attack" | Shield Advanced's automatic application-layer DDoS mitigation |
| "protect Elastic IPs, ELB, CloudFront, Global Accelerator, Route 53 comprehensively" | Shield Advanced explicitly covers these resource types |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need SQL injection/XSS protection" | Shield handles L3/L4 DDoS, not L7 application exploits directly (Advanced auto-deploys WAF for that) | AWS WAF |
| "Want to manage DDoS/WAF/Security Group protections consistently across accounts" | Shield alone is not a centralized cross-account manager | AWS Firewall Manager (with Shield Advanced + WAF) |
| "Budget-constrained project, don't need dedicated DRT support" | Shield Advanced is $3,000/month — expensive for basic protection needs | Shield Standard (free) is sufficient |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Shield Standard cost | **Free** | automatic for all customers |
| Shield Advanced cost | **$3,000/month** | per organization |
| Layers protected (Standard) | **Layer 3/4** | |
| Layers protected (Advanced, w/ WAF) | **Layer 3/4/7** | |
