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

## Exam key points

- CloudFront vs Global Accelerator: CloudFront caches HTTP(S)/cacheable content at edge locations with a TTL; Global Accelerator is for static anycast IPs and non-HTTP TCP/UDP traffic (gaming, VoIP, IoT MQTT) needing fast deterministic failover.
- Use Origin Access Control (OAC), the current recommended mechanism, to lock an S3 origin down to CloudFront only — legacy OAI still appears as a distractor on older-style questions *(gk)*.
- CloudFront Functions = lightweight JS running at every edge location for simple viewer request/response tweaks; Lambda@Edge = heavier logic that can also touch origin request/response, at higher latency cost.
- CloudFront is a read-mostly cache bound by a TTL, not a real-time replication mechanism — real-time multi-region data availability is an S3 Cross-Region Replication problem, not a CDN problem.
- Cache Invalidation forces a refresh before TTL expiry when the origin changes but users still see stale content.

## Real-world use case

Netflix stores video assets at an origin and uses CloudFront to cache and stream them from edge locations close to viewers around the world, cutting buffering and latency compared to serving every request from a single origin region.

## Architecture Diagrams

![CloudFront edge locations serving an S3 origin, secured with Origin Access Control (OAC) plus a bucket policy that only authorizes the distribution.](../../assets/domain-3-performing/cloudfront-s3-origin.png)
*Source: course slide 339*

![CloudFront with an ALB or EC2 origin over the public network - the origin's security group must allow CloudFront's public edge-location IPs (or the ALB's SG, if the ALB is the direct origin).](../../assets/domain-3-performing/cloudfront-alb-ec2-origin.png)
*Source: course slide 342*
