# AWS Certificate Manager — Security/Encryption (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Provision, manage, and deploy TLS certificates for in-flight (HTTPS) encryption |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Supports both public and private TLS certificates; DNS or Email validation for public certs |
| **Resiliency / HA** | Certificate must reside in the same region as the resource using it (e.g., us-east-1 for CloudFront/edge-optimized API Gateway) |
| **Performance** | N/A (control plane) |
| **Cost model** | Free for public TLS certificates; private CA has separate cost *(gk)* |
| **Integrates with** | Elastic Load Balancers (CLB/ALB/NLB), CloudFront, API Gateway, AWS Config (`acm-certificate-expiration-check` rule), EventBridge |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "provide HTTPS on an ALB/CloudFront/API Gateway with free auto-renewing certs" | ACM issues and auto-renews public certs at no charge |
| "certificate must automatically renew before expiry" | ACM-generated public certificates auto-renew **60 days** before expiry |
| "imported certificate approaching expiry, need alerting" | ACM sends daily expiration events (starting **45 days** prior) via EventBridge; also check AWS Config's `acm-certificate-expiration-check` |
| "custom domain for API Gateway edge-optimized endpoint" | Certificate must be requested/imported in **us-east-1** (same region as CloudFront) |
| "custom domain for regional API Gateway" | Certificate must be imported in the same region as the API stage |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Certificate imported from outside ACM, need auto-renewal" | Imported certificates do NOT get automatic renewal — must be manually replaced before expiry | Track expiry via EventBridge/Config alerts and re-import manually |
| "Need TLS on a Network Load Balancer with WAF" | WAF isn't compatible with NLB (Layer 4) directly regardless of ACM cert | Use ALB (with WAF) or pair NLB + Global Accelerator differently |
| "Encrypt data at rest" | ACM handles in-flight (TLS) encryption, not at-rest data encryption | AWS KMS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| ACM-generated cert auto-renewal window | **60 days** before expiry | |
| Imported cert expiration event start | **45 days** before expiry | configurable |
| Public cert cost | **Free** | |
| Edge-optimized API Gateway cert region requirement | **us-east-1** | must match CloudFront |
