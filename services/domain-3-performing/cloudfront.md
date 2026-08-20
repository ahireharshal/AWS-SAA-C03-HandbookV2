# Amazon CloudFront — Networking/Edge (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Content Delivery Network (CDN) — caches content at edge locations to improve read performance and user experience |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Origin Access Control (OAC) to restrict S3 origin access to CloudFront only; signed URLs/signed cookies for private content; Geo Restriction (allowlist/blocklist by country via 3rd-party Geo-IP database); field-level encryption; integrates with AWS Shield (DDoS) and AWS WAF |
| **Resiliency / HA** | Hundreds of Points of Presence (edge locations) globally; regional failover possible via origin groups *(gk)* |
| **Performance** | Content cached at edge for a TTL; Cache Invalidations force refresh before TTL expiry (all files `*` or specific paths like `/images/*`); Lambda@Edge / CloudFront Functions run compute at the edge |
| **Cost model** | Pay for data transfer out + requests; Price Classes let you limit which edge locations are used to control cost |
| **Integrates with** | S3 (via OAC), VPC Origins (private ALB/NLB/EC2), custom HTTP origins (public ALB, S3 static website), AWS Shield, AWS WAF, Lambda@Edge, Route 53 |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "static content must be available everywhere, low latency globally" | CloudFront caches content at edge locations worldwide |
| "serve private video/content to only logged-in users" | Signed URLs / signed cookies restrict access |
| "deliver content from a private ALB/EC2 in a VPC without exposing to internet" | CloudFront VPC Origins deliver to private ALB/NLB/EC2 |
| "restrict access to content by country / copyright law" | CloudFront Geo Restriction (allowlist/blocklist) |
| "run lightweight logic at the edge (redirects, header rewrites)" | CloudFront Functions (lightweight JS) |
| "customize requests/responses with more compute at the edge" | Lambda@Edge (heavier logic, longer execution) |
| "origin updated but users still see old content" | CloudFront Cache Invalidation to bypass TTL |
| "encrypt sensitive form fields end-to-end to the origin" | CloudFront Field-Level Encryption |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need global static IP addresses for a TCP/UDP app" | CloudFront serves HTTP(S)/cacheable content, not arbitrary TCP/UDP with static IPs | AWS Global Accelerator |
| "Need real-time replicated data available in a few AWS regions" | CloudFront caches for a TTL (not real-time); read-only cache | S3 Cross-Region Replication |
| "Non-HTTP protocol (gaming UDP, IoT MQTT, VoIP)" | CloudFront is edge-caching for HTTP(S)-oriented content | AWS Global Accelerator |
| "Need to cache database query results" | CloudFront caches HTTP responses/objects, not raw DB queries | ElastiCache / DAX |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Points of presence | **hundreds** of edge locations globally | |
| Origins supported | S3 bucket, VPC Origin (private ALB/NLB/EC2), Custom HTTP origin (public ALB, S3 website) | |
| Cache invalidation scope | all files (`*`) or specific paths (e.g. `/images/*`) | |
| Field-level encryption | protects specific sensitive fields through to origin | *(gk)* |
| Lambda@Edge max execution time (viewer request/response) | **5 seconds** *(web)* | CloudFront Functions are lighter-weight and faster (sub-ms) *(web)* |
| Price Classes | All / **200** / **100** — limits edge locations used to control cost *(web)* | Not explicit in slides |
