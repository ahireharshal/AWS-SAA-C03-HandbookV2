# AWS Transit Gateway — Networking (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Regional hub-and-spoke (star) transitive connectivity between thousands of VPCs and on-premises networks |
| **Serverless?** | Managed |
| **Security** | Route tables per Transit Gateway attachment limit which VPCs/networks can talk to each other |
| **Resiliency / HA** | Regional resource; can be peered across regions for cross-region connectivity |
| **Performance** | Supports IP Multicast (unique among AWS networking services); ECMP (Equal-Cost Multi-Path) lets multiple Site-to-Site VPN tunnels combine bandwidth |
| **Cost model** | Per-attachment hourly charge + per-GB data processed |
| **Integrates with** | VPC (via attachments), Direct Connect Gateway, Site-to-Site VPN, AWS Resource Access Manager (RAM) for cross-account sharing |

## Hub-and-spoke model

| Field | Detail |
|---|---|
| Architecture | All VPCs/VPNs/DX attach to the Transit Gateway (the hub); TGW routes between them |
| Transitivity | **Transitive** — VPC A can reach VPC C through the TGW without a direct peering connection |
| Cross-account | Share a TGW across accounts using AWS Resource Access Manager (RAM) |
| Cross-region | Peer Transit Gateways across regions |
| ECMP use case | Create multiple Site-to-Site VPN connections to a TGW to increase aggregate bandwidth (not possible with a VPN to a single Virtual Private Gateway) |

## Transit Gateway vs. VPC Peering

| Attribute | VPC Peering | Transit Gateway |
|---|---|---|
| Transitivity | Not transitive — needs a connection per VPC pair | Transitive — hub-and-spoke, one attachment per VPC |
| Scale | Becomes an unmanageable mesh beyond a handful of VPCs | Built for **thousands** of VPCs |
| Cross-region | Supported directly | Supported via TGW peering |
| Cost | No hourly charge, only data transfer | Hourly per-attachment charge + data processed |
| Multicast | Not supported | Supported |
| Direct Connect / VPN integration | Not directly integrated | Native integration with DX Gateway and S2S VPN |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "connect hundreds/thousands of VPCs" | Transit Gateway hub-and-spoke avoids full-mesh VPC Peering |
| "share Direct Connect across many accounts/VPCs" | TGW + Direct Connect Gateway + RAM |
| "increase bandwidth of a Site-to-Site VPN connection" | TGW + ECMP across multiple VPN tunnels |
| "IP multicast between AWS resources" | Transit Gateway — the only AWS networking service that supports multicast |
| "simplify complex VPC peering mesh" | Replace mesh with a single Transit Gateway |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Just 2 VPCs need to talk, use TGW" | Overkill — adds hourly cost for a simple pairwise link | VPC Peering |
| VPC Peering "should transitively route" | Peering is explicitly non-transitive | Transit Gateway |
| Direct Connect alone for multi-VPC, multi-account | DX alone doesn't provide hub-and-spoke routing | Direct Connect Gateway + Transit Gateway |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Scope | Regional resource | Peerable cross-region |
| Scale | **Thousands** of VPC/VPN attachments | Star/hub-and-spoke topology |
| VPN to Virtual Private Gateway throughput | **1.25 Gbps** per tunnel (no ECMP) | Single VPN tunnel to a VGW is capped |
| VPN to Transit Gateway throughput (ECMP) | **2.5 Gbps** (1x, 2 tunnels) → **5.0 Gbps** (2x) → **7.5 Gbps** (3x) | Scales per additional GB of TGW-processed data via ECMP |

## Exam key points

- Transit Gateway vs VPC Peering: Peering is non-transitive (needs a direct connection per VPC pair, becomes an unmanageable mesh at scale) while TGW is transitive hub-and-spoke, built for thousands of VPCs with one attachment each — a question about connecting "hundreds/thousands" of VPCs or wanting non-direct-pair connectivity always points to TGW.
- TGW is the only AWS networking service in this set supporting IP Multicast — a distinguishing feature VPC Peering and plain VPN cannot provide.
- TGW natively integrates with Direct Connect Gateway and Site-to-Site VPN (share one DX connection across many accounts/VPCs via TGW + RAM); VPC Peering has no such native DX/VPN integration.
- ECMP through a Transit Gateway lets multiple VPN tunnels combine bandwidth beyond the 1.25 Gbps single-tunnel-to-VGW cap — the standard "increase VPN throughput" answer.
- TGW has an hourly per-attachment charge plus per-GB data processed, unlike VPC Peering's data-transfer-only cost — for just 2 VPCs, Peering is usually cheaper and sufficient; TGW is overkill unless transitivity/scale is needed.

## Real-world use case

A large enterprise with 200 VPCs across many business units and a single on-premises data center wants every VPC to reach the data center and, in some cases, each other, without building a 200-way VPC Peering mesh; Transit Gateway lets each VPC attach once to a central hub, with per-attachment route tables controlling which VPCs can talk to which.

## Architecture Diagrams

![Transit Gateway as a regional hub-and-spoke connecting multiple VPCs, a Site-to-Site VPN, and a Direct Connect Gateway.](../../assets/domain-3-performing/transit-gateway-hub-and-spoke.png)
*Source: course slide 755*

![ECMP (equal-cost multi-path) across multiple Site-to-Site VPN connections through one Transit Gateway, to increase aggregate bandwidth.](../../assets/domain-3-performing/transit-gateway-ecmp-vpn.png)
*Source: course slide 756*

![Sharing one Direct Connect Gateway across multiple accounts' VPCs, via a Transit Gateway shared using AWS RAM.](../../assets/domain-3-performing/transit-gateway-shared-direct-connect.png)
*Source: course slide 758*
