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

## Exam key points

- DNS validation (via a CNAME record, ideally in Route 53) is preferred over email validation because it's automatable and doesn't depend on WHOIS contact addresses
- Auto-renewal only applies to ACM-generated certificates; anything imported must be manually replaced before it expires
- Regional endpoint certs must sit in the same region as the API stage, but edge-optimized API Gateway (and CloudFront) always need the cert in us-east-1 regardless of where the API actually runs
- ACM is for in-flight/TLS encryption only — don't confuse it with KMS, which handles at-rest data encryption
- Private certificates (via ACM Private CA) are not free, unlike public ones *(gk)*

## Real-world use case

A SaaS company fronts its Application Load Balancer with a free ACM public certificate for `app.example.com`, using DNS validation through Route 53 so the certificate renews automatically forever without anyone having to buy or manually reinstall a certificate from a third-party CA.
