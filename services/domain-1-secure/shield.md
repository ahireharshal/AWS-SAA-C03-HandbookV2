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

## Exam key points

- Shield Standard is free and automatically active for every AWS account — no setup needed, and it already covers common L3/L4 attacks like SYN/UDP floods
- Shield is about volumetric/protocol-level DDoS (L3/L4); it is not the answer for HTTP-layer exploits like SQL injection/XSS — that's WAF, which Shield Advanced deploys automatically during an L7 attack
- Only Shield Advanced ($3,000/month per org) gets you 24/7 DDoS Response Team (DRT) access and cost protection against usage-fee spikes caused by an attack
- Shield alone doesn't give centralized, cross-account management — pair it with Firewall Manager for that

## Real-world use case

An online gaming company relies on Shield Standard for baseline protection at no cost, but after a competitor suffers a costly volumetric DDoS attack, it upgrades to Shield Advanced on its Global Accelerator and ELB resources to get automatic Layer 7 mitigation, 24/7 access to AWS's DDoS Response Team, and protection against the inflated bandwidth charges an attack would otherwise cause.
