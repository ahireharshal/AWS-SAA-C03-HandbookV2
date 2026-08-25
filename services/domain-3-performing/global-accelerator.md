# AWS Global Accelerator — Networking/Edge (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Uses the AWS global network + Anycast IP to route client traffic to the optimal (lowest-latency) application endpoint |
| **Serverless?** | Fully serverless / Managed |
| **Security** | Only **2** external (Anycast) IPs need to be whitelisted; integrates with AWS Shield for DDoS protection |
| **Resiliency / HA** | Performs health checks on application endpoints; automatic regional failover in **< 1 minute** for unhealthy endpoints; great for disaster recovery |
| **Performance** | Intelligent routing to lowest latency via AWS internal network (not public internet); no client-side DNS cache issues since IP never changes |
| **Cost model** | Fixed hourly fee + data transfer premium; pay for consistent performance/static IPs, not for caching |
| **Integrates with** | Elastic IP, EC2 instances, ALB, NLB (public or private targets), AWS Shield |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "static IP addresses that never change for my application" | Global Accelerator provisions 2 fixed Anycast IPs |
| "non-HTTP use case (gaming UDP, IoT MQTT, VoIP)" | Global Accelerator works over TCP/UDP, not just HTTP |
| "fast deterministic regional failover for disaster recovery" | Built-in health checks + automatic failover < 1 minute |
| "route global users through AWS backbone instead of public internet to cut latency/hops" | Traffic enters AWS network at nearest edge location immediately |
| "whitelist only a small number of IPs at the firewall" | Only 2 external IPs required |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Cache static content like images/videos at the edge" | Global Accelerator proxies packets, it does not cache content | CloudFront |
| "Serve dynamic HTTP content with edge caching + WAF rules" | CloudFront is purpose-built for HTTP content acceleration + caching | CloudFront |
| "Just need a CDN for a public website" | Global Accelerator isn't a CDN, no caching layer | CloudFront |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Anycast IPs created per application | **2** | Fixed entry points |
| Unhealthy endpoint failover time | **< 1 minute** | Health-check driven |
| External IPs to whitelist | **2** | Simplifies firewall rules |
| Supported targets | Elastic IP, EC2 instances, ALB, NLB (public or private) | |

## Exam key points

- Global Accelerator proxies packets at the transport layer (TCP/UDP) and never caches content — if the question mentions caching images/video/API responses, the answer is CloudFront, not this.
- Both services use the AWS edge network and integrate with Shield, but CloudFront optimizes HTTP(S) delivery while Global Accelerator optimizes any TCP/UDP traffic, including non-HTTP protocols (gaming UDP, IoT MQTT, VoIP).
- The 2 static Anycast IPs never change, which is why it's the answer whenever a scenario needs a fixed IP for firewall whitelisting or DNS-cache-proof failover.
- Traffic enters the AWS backbone at the nearest edge location immediately, rather than at the origin region, cutting the public-internet hop count versus a plain ALB/NLB endpoint.

## Real-world use case

A multiplayer mobile game needs consistent low-latency UDP connections for players worldwide and cannot tolerate the multi-minute DNS propagation delay of a regional failover; Global Accelerator gives it 2 fixed Anycast IPs baked into the client and reroutes to a healthy region in under a minute if one region's game servers go down.
