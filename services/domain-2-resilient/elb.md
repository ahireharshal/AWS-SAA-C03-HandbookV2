# Elastic Load Balancing (ALB/NLB/GWLB) — Networking (Domain(s): 2, 3)

| Field | Detail |
|---|---|
| **Purpose** | Managed server that distributes incoming traffic across multiple downstream targets (EC2, ECS, Lambda, IPs), exposing a single DNS entry point |
| **Serverless?** | Managed — AWS handles upgrades, maintenance, and HA of the load balancer itself |
| **Security** | Own Security Group (allows HTTP/HTTPS from anywhere); backend Security Group should allow traffic only from the LB's SG; SSL/TLS termination via ACM-issued or uploaded X.509 certs; internal (private) or external (public) deployment |
| **Resiliency / HA** | Spans multiple AZs by design; does regular health checks and stops routing to unhealthy targets; Cross-Zone Load Balancing evens distribution across all registered targets in all AZs |
| **Performance** | ALB = Layer 7 (HTTP/HTTPS/WebSocket, HTTP/2); NLB = Layer 4 (TCP/UDP/TLS), millions of req/s, ultra-low latency, static IP per AZ; GWLB = Layer 3 (IP), for 3rd-party virtual appliances via GENEVE protocol on port **6081** |
| **Cost model** | Pay for LB hours + LCUs; Cross-Zone data transfer is free on ALB, chargeable on NLB/GWLB when enabled |
| **Integrates with** | EC2, EC2 Auto Scaling Groups, ECS, ACM, CloudWatch, Route 53, AWS WAF, AWS Global Accelerator |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "route by URL path or hostname", "micro services", "container-based app", "path-based routing" | Application Load Balancer — Layer 7, routes to target groups by path/host/query string/header |
| "millions of requests per second", "ultra-low latency", "static IP needed", "TCP/UDP traffic" | Network Load Balancer — Layer 4, one static IP per AZ, supports Elastic IP |
| "deploy 3rd-party firewall / IDS/IPS appliances transparently" | Gateway Load Balancer — Layer 3, combines transparent gateway + load balancing, GENEVE protocol |
| "route to multiple SSL domains on same LB" | SNI support — works on ALB & NLB (newer gen), not on Classic LB |
| "same client should always reach same backend instance" | Sticky Sessions (session affinity) — works on CLB, ALB, NLB via cookie |
| "in-flight requests must finish before instance is removed" | Connection Draining (CLB) / Deregistration Delay (ALB & NLB) — default **300** seconds, range **1–3600** |
| "even traffic distribution across all AZ targets regardless of AZ instance count" | Cross-Zone Load Balancing — enabled by default on ALB |
| "translate HTTP request into event for serverless backend" | ALB target group of type Lambda — HTTP request translated into JSON event |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need path-based routing, so use Classic Load Balancer" | CLB (v1) has no path/host-based routing and needs multiple CLBs for multiple hostnames/certs | Application Load Balancer |
| "Need raw TCP/UDP at extreme scale, so use ALB" | ALB is Layer 7 (HTTP/HTTPS/WebSocket) only, not built for raw TCP/UDP at millions of req/s | Network Load Balancer |
| "Need to inspect/filter every packet through a firewall appliance, so use ALB/NLB" | ALB/NLB balance application traffic, not built to chain 3rd-party network appliances transparently | Gateway Load Balancer |
| "Want SNI-based multi-domain SSL on Classic Load Balancer" | SNI does not work on CLB (older generation), only ALB, NLB, CloudFront | Application Load Balancer or Network Load Balancer |
| "Cross-Zone LB is free on NLB like ALB" | NLB/GWLB charge for inter-AZ data transfer when Cross-Zone is enabled (disabled by default) | Design around AZ-local targets, or accept the charge |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Load balancer generations & years | CLB **2009**, ALB **2016**, NLB **2017**, GWLB **2020** | — |
| Spread Placement Group (cross-ref, EC2) | max **7** per AZ per group | Not ELB-specific but appears alongside HA discussion |
| Connection Draining / Deregistration Delay default | **300 seconds** | Range **1–3,600 seconds**; can be disabled by setting to **0** |
| GWLB protocol port | port **6081** | Uses GENEVE protocol |
| Health check failure threshold | non-**200** HTTP response = unhealthy | Health check on configurable port + route (e.g. `/health`) |
| ALB target types | EC2, ECS tasks, Lambda, IP addresses (must be private) | — |
| NLB target types | EC2, IP addresses (private), Application Load Balancer | Health checks support TCP, HTTP, HTTPS |
| GWLB target types | EC2, IP addresses (private) | — |

## Exam key points

- Layer clue is the fastest way to pick: ALB = Layer 7 (path/host routing, needs HTTP semantics), NLB = Layer 4 (raw TCP/UDP, static IP, extreme performance), GWLB = Layer 3 (transparent inline appliances via GENEVE).
- Only NLB gives you a static IP per AZ (assignable as an Elastic IP) — pick NLB whenever a question requires a fixed IP for a load balancer (e.g. allow-listing by IP on a partner firewall).
- SNI-based multi-domain HTTPS works on ALB and NLB (and CloudFront) but NOT on the legacy Classic Load Balancer — a classic "why not CLB" distractor.
- Cross-Zone Load Balancing is on by default and free on ALB; on NLB/GWLB it's off by default and costs inter-AZ data transfer when enabled.
- GWLB is for chaining third-party virtual appliances (firewalls, IDS/IPS) transparently in front of a VPC — it's not a substitute for ALB/NLB application traffic distribution.

## Real-world use case

A SaaS company runs a microservices app on ECS behind an Application Load Balancer that routes `/api/orders` and `/api/users` to different target groups by path, while a separate Network Load Balancer with a static IP fronts a high-throughput TCP-based IoT ingestion service that a partner's firewall allow-lists by that fixed address.

## Architecture Diagrams

![Classic 3-tier web app: Route 53 -> ELB (public subnet) -> Auto Scaling EC2 (private subnet) -> RDS + ElastiCache (data subnet).](../../assets/domain-2-resilient/web-app-3-tier-architecture.png)
*Source: course slide 260*
