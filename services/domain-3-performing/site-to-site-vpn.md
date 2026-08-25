# AWS Site-to-Site VPN & Client VPN — Networking (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Site-to-Site VPN: encrypted network-to-network tunnel between an on-premises network and a VPC. Client VPN: encrypted connection for individual remote users into a VPC or on-prem network *(gk)* |
| **Serverless?** | Managed (VPN endpoints are AWS-managed) |
| **Security** | IPsec encryption over the public internet for both; Client VPN also supports Active Directory / mutual certificate / SAML federated authentication *(gk)* |
| **Resiliency / HA** | Each Site-to-Site VPN connection provisions **2** tunnels for redundancy; AWS VPN CloudHub gives hub-and-spoke resilience across multiple sites |
| **Performance** | Variable — rides the public internet; ECMP with Transit Gateway can combine multiple VPN tunnels for higher aggregate throughput |
| **Cost model** | Per-connection-hour + data transfer; no long lead time/setup cost unlike Direct Connect |
| **Integrates with** | Virtual Private Gateway (VGW), Customer Gateway (CGW), Transit Gateway, Direct Connect (as backup/combo), Route Propagation |

## AWS Site-to-Site VPN

| Field | Detail |
|---|---|
| Virtual Private Gateway (VGW) | VPN concentrator on the AWS side; attached to the VPC; can customize the ASN |
| Customer Gateway (CGW) | Software app or physical device on the customer side of the connection |
| Customer Gateway IP | Must be a public, internet-routable IP (or public IP of a NAT device with NAT-T) |
| Route Propagation | Must be enabled on the VGW's route table for routes to propagate automatically |
| ICMP/ping | Add ICMP to inbound Security Group rules if you need to ping EC2 from on-premises |
| AWS VPN CloudHub | Low-cost hub-and-spoke model over multiple VPN connections on the same VGW for multi-site connectivity (still travels over public internet) |

## AWS Client VPN

| Field | Detail |
|---|---|
| Purpose | OpenVPN-based managed client VPN so individual users/devices connect to AWS VPC resources or on-premises networks *(gk)* |
| Connects from | Anywhere using an OpenVPN-based client, not a site-to-site tunnel *(gk)* |
| Authentication | Active Directory, mutual certificate authentication, or federated (SAML-based) *(gk)* |
| Scope | Can route to VPC resources AND on-premises networks (via VPN/DX behind the VPC) *(gk)* |
| Billing | Per-connection-hour + per-subnet-association-hour *(gk)* |

## Site-to-Site VPN vs. Direct Connect (quick contrast)

| Attribute | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Setup time | Minutes/hours | Often **> 1 month** |
| Path | Public internet (encrypted) | Dedicated private line |
| Encryption | Always IPsec | Not encrypted by default |
| Typical role | Quick setup, backup for DX, or ECMP bandwidth boost via TGW | Primary path for large, consistent, low-cost-at-scale transfer |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "quickly establish encrypted connection to on-prem, no long lead time" | Site-to-Site VPN |
| "backup connection if Direct Connect goes down" | Site-to-Site VPN as DX backup |
| "connect multiple remote sites cheaply over VPN" | AWS VPN CloudHub |
| "individual remote employees need secure access to VPC resources" | AWS Client VPN |
| "increase VPN bandwidth using multiple tunnels" | Site-to-Site VPN + Transit Gateway + ECMP |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Site-to-Site VPN for high-volume, steady, low-latency transfer | Rides the public internet — inconsistent performance/bandwidth at scale | Direct Connect |
| Site-to-Site VPN for individual remote users/laptops | It's a network-to-network (gateway-to-gateway) tunnel, not per-user | AWS Client VPN |
| Client VPN for connecting an entire on-prem data center | Designed for individual client connections, not site-to-site aggregate traffic | Site-to-Site VPN |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Tunnels per Site-to-Site VPN connection | **2** | For redundancy |
| ECMP VPN-to-VGW throughput | **1.25 Gbps** per tunnel | No ECMP without Transit Gateway |
| ECMP VPN-to-Transit-Gateway throughput | **2.5 Gbps** (2 tunnels) scaling up | Enabled by ECMP |

## Exam key points

- Site-to-Site VPN vs Direct Connect: VPN sets up in minutes/hours over the encrypted public internet with variable bandwidth; Direct Connect takes often over a month to provision a dedicated private line with consistent bandwidth but no encryption by default — pick VPN for fast setup or as a DX backup, DX for large steady low-latency transfer.
- Site-to-Site VPN is gateway-to-gateway (network-to-network); Client VPN is per-user/device — don't use Site-to-Site VPN for individual remote employees, and don't use Client VPN to connect an entire on-prem data center.
- A single VPN tunnel to a Virtual Private Gateway caps at 1.25 Gbps; only routing the VPN through a Transit Gateway with ECMP across multiple tunnels lets you combine bandwidth beyond that cap.
- Each Site-to-Site VPN connection always provisions 2 tunnels for redundancy — a fact worth knowing cold for numeric questions.
- AWS VPN CloudHub gives cheap hub-and-spoke connectivity for multiple on-prem sites through a single VGW, still over the public internet — different from Transit Gateway, which is the AWS-side hub for many VPCs/VPNs/DX.

## Real-world use case

A retail chain needs to quickly connect a newly acquired subsidiary's on-premises data center to its AWS VPC while a Direct Connect circuit is being provisioned (which can take over a month); it stands up a Site-to-Site VPN connection in a single afternoon as an interim link, then keeps it as an automatic failover once Direct Connect goes live.

## Architecture Diagrams

![Site-to-Site VPN: a VPC's Virtual Private Gateway connected to an on-premises Customer Gateway over the public internet.](../../assets/domain-3-performing/site-to-site-vpn-layout.png)
*Source: course slide 743*

![AWS VPN CloudHub: low-cost hub-and-spoke connectivity between multiple on-premises sites through a single Virtual Private Gateway.](../../assets/domain-3-performing/site-to-site-vpn-cloudhub.png)
*Source: course slide 746*
