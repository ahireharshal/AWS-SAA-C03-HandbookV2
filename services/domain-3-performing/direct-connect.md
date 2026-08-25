# AWS Direct Connect — Networking (Domain(s): 3, 4)

| Field | Detail |
|---|---|
| **Purpose** | Dedicated private physical network connection from an on-premises network to AWS, bypassing the public internet |
| **Serverless?** | Managed (physical cross-connect at an AWS Direct Connect Location) |
| **Security** | Data in transit is **not encrypted by default** (private, but not encrypted); combine with VPN for IPsec encryption |
| **Resiliency / HA** | High Resiliency = one connection at multiple DX locations; Maximum Resiliency = separate connections terminating on separate devices at more than one location; can use Site-to-Site VPN as a lower-cost backup |
| **Performance** | Increases bandwidth throughput and provides a more consistent network experience than internet/VPN — good for real-time data feeds and large data sets |
| **Cost model** | Port-hour charge + data transfer out; lower egress cost than internet transfer for large, steady volumes |
| **Integrates with** | Virtual Private Gateway (VGW), Direct Connect Gateway (multi-region/multi-VPC), Transit Gateway, Site-to-Site VPN (as backup or for encryption) |

## Connection types

| Type | Speed range | How provisioned |
|---|---|---|
| Dedicated Connection | **1 Gbps** to **400 Gbps** | Physical Ethernet port dedicated to one customer; request to AWS, completed by an AWS Direct Connect Partner |
| Hosted Connection | **50 Mbps** to **25 Gbps** | Requested via AWS Direct Connect Partners; capacity can be added/removed on demand |
| Lead time | Often **longer than 1 month** | New physical connection setup |

## Direct Connect Gateway

| Field | Detail |
|---|---|
| Purpose | Set up Direct Connect to one or more VPCs across **different AWS Regions** (same account) |
| Without it | A single DX connection/VIF is tied to one region's VPC |
| Works with | Transit Gateway (share DX across multiple accounts/VPCs via TGW + RAM) |

## Direct Connect vs. Site-to-Site VPN

| Attribute | Direct Connect | Site-to-Site VPN |
|---|---|---|
| Connection | Dedicated private physical link | Encrypted tunnel over the public internet |
| Setup time | **> 1 month** typically | Minutes to hours |
| Encryption | Not encrypted by default (private, not encrypted) | Always IPsec encrypted |
| Cost | Lower per-GB cost at scale, but higher fixed/setup cost | Lower setup cost, pay-as-you-go |
| Bandwidth consistency | Consistent, dedicated bandwidth | Variable — depends on internet conditions |
| Best combined use | DX + VPN = private AND encrypted connection | VPN as a backup connection when DX fails |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "large, consistent data transfer to AWS, lower cost at scale" | Direct Connect — dedicated bandwidth, cheaper egress for high volume |
| "hybrid environment with real-time / consistent network performance" | Direct Connect avoids public internet variability |
| "Direct Connect to VPCs in multiple regions, same account" | Direct Connect Gateway |
| "private AND encrypted connection to AWS" | Direct Connect + VPN (IPsec over DX) |
| "backup connectivity if Direct Connect fails" | Site-to-Site VPN as failover |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need connectivity fast" and picks Direct Connect | DX setup lead time is often **> 1 month** | Site-to-Site VPN for immediate connectivity |
| Assumes DX is encrypted "because it's private" | DX traffic is private but **not encrypted** by default | Add Site-to-Site VPN over DX for encryption |
| Uses DX for connecting many VPCs across regions without DX Gateway | A single DX connection alone doesn't span regions | Direct Connect Gateway |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Dedicated Connection speed range | **1 Gbps – 400 Gbps** | Physical dedicated port |
| Hosted Connection speed range | **50 Mbps – 25 Gbps** | Via AWS Direct Connect Partner |
| Typical new-connection lead time | **> 1 month** | Physical provisioning |
| Example: 200 TB over 1 Gbps DX | **~18.5 days** | From slide worked example |
| Example: 200 TB over 100 Mbps internet/VPN | **~185 days** | From slide worked example — illustrates why DX/Snowball beat internet for bulk transfer |

## Exam key points

- DX is private but NOT encrypted by default — layer a Site-to-Site VPN over DX if the scenario needs both privacy and encryption.
- DX has a long lead time (often > 1 month); if a scenario needs connectivity fast, the answer is VPN, not DX.
- Direct Connect Gateway is required to reach VPCs in multiple regions from a single DX connection — a bare DX connection alone is regionally scoped.
- Use Site-to-Site VPN as a low-cost backup path for when DX fails, not as the primary link for large, steady-state transfers.
- High Resiliency = one connection at multiple DX locations; Maximum Resiliency = separate connections terminating on separate devices at more than one location.

## Real-world use case

A media company transferring hundreds of terabytes daily between its on-premises data center and AWS provisions Direct Connect for consistent, low-latency bandwidth, with a Site-to-Site VPN configured as an automatic failover path if the DX link goes down.

## Architecture Diagrams

![Direct Connect: private/public virtual interfaces from a customer router, through a DX location, into an AWS VPC's Virtual Private Gateway.](../../assets/domain-3-performing/direct-connect-diagram.png)
*Source: course slide 748*

![High resiliency (multiple connections, one DX location) vs. maximum resiliency (multiple connections terminating at separate devices in separate DX locations).](../../assets/domain-3-performing/direct-connect-resiliency-models.png)
*Source: course slide 752*
