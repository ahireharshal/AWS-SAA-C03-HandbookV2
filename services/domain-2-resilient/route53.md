# Amazon Route 53 — Networking (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Highly available, scalable, fully managed Authoritative DNS service (translates hostnames to IP addresses); also functions as a Domain Registrar |
| **Serverless?** | Fully managed |
| **Security** | Authoritative DNS = customer can update records directly; Route 53 Resolver handles Hybrid DNS between VPCs and on-premises networks (via Direct Connect or AWS VPN); Inbound/Outbound Resolver Endpoints for cross-network DNS resolution; Private Hosted Zones scope records to one or more VPCs |
| **Resiliency / HA** | The only AWS service with a **100%** availability SLA; Health Checks (endpoint, calculated/composite, or CloudWatch Alarm-based) drive automated DNS failover; Failover routing policy is Active-Passive |
| **Performance** | Latency-based routing directs users to the lowest-latency region; Geoproximity/Geolocation route by geography; Alias records automatically track changes in target AWS resource IPs at no extra query cost |
| **Cost model** | **$0.50**/month per hosted zone; Alias records are free of charge; low TTL = more Route 53 query traffic/cost but fresher records, high TTL = less traffic but possibly stale records |
| **Integrates with** | ELB, CloudFront, API Gateway, Elastic Beanstalk, S3 static websites, VPC Interface Endpoints, Global Accelerator, CloudWatch Alarms |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "route traffic to a single resource, no special logic" | Simple routing policy |
| "control % of traffic across resources", "canary/blue-green testing" | Weighted routing policy — assign relative weights, weight of **0** stops traffic to a resource |
| "route to lowest-latency region for users" | Latency-based routing policy |
| "active-passive DR failover for DNS" | Failover routing policy — mandatory Health Check on primary |
| "route by user's country/state/continent", "content localization/restriction" | Geolocation routing policy — requires a Default record |
| "shift traffic between regions using a bias value" | Geoproximity routing policy (via Route 53 Traffic Flow) |
| "return multiple healthy IPs to the client, simple client-side balancing without an ELB" | Multi-Value Answer routing — up to **8** healthy records returned |
| "route by client IP/CIDR to a specific endpoint" | IP-based routing policy — CIDR Collections |
| "point root/apex domain (example.com) to an ALB/CloudFront" | Alias record — works at zone apex, free, native health check |
| "point a subdomain to another hostname, non-root only" | CNAME record |
| "check health of an application/CloudWatch alarm and auto-remove unhealthy endpoints from DNS" | Route 53 Health Checks (endpoint, calculated, or CloudWatch Alarm-based) |
| "resolve DNS between on-prem network and VPC" | Route 53 Resolver Inbound/Outbound Endpoints (Hybrid DNS) |
| "private internal domain names scoped to a VPC" | Private Hosted Zone |
| "bought domain at GoDaddy but want to manage DNS records in AWS" | Route 53 as DNS service (update NS records at registrar to point to Route 53 name servers) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Want to point the root/zone apex domain via CNAME | CNAME cannot be created for the zone apex (top node of namespace) | Alias record (A/AAAA type, works at apex) |
| Think "Routing Policy" load-balances traffic like an ELB | DNS routing policies only control what IP a DNS query resolves to — they don't route live traffic like a Load Balancer | Elastic Load Balancer for actual traffic routing |
| Multi-Value Answer looks like a full ELB replacement | Multi-Value is explicitly "not a substitute for having an ELB" — no true health-based traffic shifting/logic at the connection level | Elastic Load Balancer |
| Want failover but only configured Simple routing | Simple routing policy can't be associated with Health Checks | Failover routing policy |
| Assume Health Checks can directly monitor a private VPC resource | Route 53 health checkers run outside the VPC and can't reach private endpoints directly | CloudWatch Alarm + Health Check that monitors the alarm |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Route 53 availability SLA | **100%** | Only AWS service with this SLA |
| Hosted zone cost | **$0.50** per month per hosted zone | — |
| Health check interval | **30 sec** default, can set to **10 sec** | Lower interval = higher cost |
| Health check healthy/unhealthy threshold | **3** (default) | Consecutive checks |
| Health checker consensus threshold | **> 18%** of health checkers must report healthy | Otherwise considered Unhealthy |
| Health check response codes accepted | **2xx** and **3xx** | — |
| Health check response text match window | first **5120 bytes** | For text-based pass/fail |
| Global health checkers | about **15** | Distributed globally |
| Calculated Health Check max child checks | **256** | Combine via OR/AND/NOT |
| Multi-Value Answer max healthy records returned | **8** | Per query |
| Geoproximity bias range | **1 to 99** (expand), **-1 to -99** (shrink) | Requires Route 53 Traffic Flow |

## Exam key points

- Route 53 is DNS only — routing policies decide which IP a query resolves to, they do NOT load-balance live connections the way an ELB does. Multi-Value Answer is explicitly not a substitute for an ELB.
- Alias records (not CNAME) are required at the zone apex/root domain (e.g. example.com) and are free with native health-tracking of the target AWS resource; CNAME cannot be used at the apex at all.
- Failover routing policy is the only policy that requires a mandatory Health Check on the primary and gives true active-passive DR failover — Simple routing cannot be tied to a Health Check.
- Health checks run from outside the VPC and cannot reach private endpoints directly — to monitor a private resource, point a Health Check at a CloudWatch Alarm instead.
- Route 53 carries the only 100% availability SLA in AWS — a strong signal in "which service guarantees availability" questions.
- Latency-based routing picks the lowest-latency region for the user; Geoproximity (via Traffic Flow) lets you shift traffic using a bias value; Geolocation routes strictly by the user's geographic location (needs a Default record) — don't mix these three up.

## Real-world use case

A global SaaS company runs its application in multiple AWS regions and uses Route 53 latency-based routing so each user is directed to the region that responds fastest for them, backed by health checks on each regional ALB so that if one region's health check fails, Route 53 stops sending traffic there automatically — all without provisioning a global load balancer.

## Architecture Diagrams

![Public Hosted Zone resolving internet-facing records vs. a Private Hosted Zone resolving internal records only inside a VPC.](../../assets/domain-2-resilient/route53-public-vs-private-hosted-zones.png)
*Source: course slide 201*

![Inbound/outbound Resolver Endpoints enabling hybrid DNS resolution between a VPC and an on-premises data center.](../../assets/domain-2-resilient/route53-resolver-endpoints-hybrid-dns.png)
*Source: course slide 225*
