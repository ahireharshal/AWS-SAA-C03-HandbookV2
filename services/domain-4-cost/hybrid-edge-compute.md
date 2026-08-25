# AWS Outposts, Wavelength & Local Zones — Hybrid/Edge (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Extend AWS infrastructure, services, and APIs outside of standard AWS Regions — on-premises (Outposts), at telco 5G edge (Wavelength), or in metro areas (Local Zones) |
| **Serverless?** | Managed hardware/infrastructure by AWS in all three cases |
| **Security** | Customer responsible for physical security of Outposts racks; standard AWS shared responsibility otherwise |
| **Resiliency / HA** | Tied to the physical location — no built-in cross-location failover; still connects back to the parent AWS Region |
| **Performance** | All three exist to reduce latency to a specific physical location (on-prem, mobile network edge, or metro area) |
| **Cost model** | Outposts: pay for the rack (capacity-based) + usage; Wavelength/Local Zones: pay standard usage rates for resources launched there |
| **Integrates with** | EC2, EBS, S3, EKS, ECS, RDS, EMR (Outposts); mobile carrier 5G networks (Wavelength); parent Region via low-latency link (all three) |

## AWS Outposts

| Field | Detail |
|---|---|
| What it is | AWS-managed server racks installed in your own on-premises data center, offering the same AWS infrastructure/services/APIs/tools as in the cloud |
| Benefits | Low-latency access to on-premises systems, local data processing, data residency, easier migration path from on-prem to cloud, fully managed |
| Customer responsibility | Physical security of the Outposts Rack |
| Supported services | EC2, EBS, S3, EKS, ECS, RDS, EMR |

## AWS Wavelength *(gk)*

| Field | Detail |
|---|---|
| What it is | AWS compute/storage embedded within telecom providers' 5G networks, at the edge of the mobile network |
| Use case | Ultra-low-latency applications for mobile/connected devices (AR/VR, gaming, IoT, live video) |
| Access | Through the 5G network's edge, extending a VPC to Wavelength Zones |

## AWS Local Zones *(gk)*

| Field | Detail |
|---|---|
| What it is | AWS infrastructure placed in large metro areas closer to end users, extending a Region |
| Use case | Single-digit-millisecond latency for latency-sensitive apps (media/entertainment, real-time gaming) in a specific city |
| Access | Enabled as an extension of an existing Region/VPC — opt in per Local Zone |

## Comparison

| Attribute | Outposts | Wavelength | Local Zones |
|---|---|---|---|
| Location | Customer's own data center | Telco 5G network edge | Large metro/city area |
| Primary driver | Data residency, on-prem latency, hybrid migration | Mobile/5G device latency | Metro-area end-user latency |
| Managed by | AWS (hardware in your facility) | AWS (embedded in carrier network) | AWS (AWS-operated site) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "run AWS services on-premises for data residency or local latency" | AWS Outposts |
| "ultra-low latency for mobile/5G connected application" | AWS Wavelength |
| "single-digit-millisecond latency to end users in a specific city" | AWS Local Zones |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Outposts for mobile-device low latency | Outposts targets on-prem data centers, not carrier networks | AWS Wavelength |
| Local Zones for full on-premises data residency requirement | Local Zones are still AWS-operated sites, not the customer's own facility | AWS Outposts |
| Wavelength for a general metro-latency web app (no mobile/5G requirement) | Overkill — tied to telco 5G infrastructure | AWS Local Zones |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Source material doesn't give hard capacity numbers for these three; content marked *(gk)* where not from slides |

## Exam key points

- Outposts = AWS hardware installed in your own data center (you own physical security); Wavelength = AWS compute embedded inside telco 5G networks; Local Zones = AWS-operated sites in metro areas — all three extend a Region closer to something
- None of the three provides cross-location failover — each connects back to a parent Region, it doesn't replace it
- Choose by what needs to be close: on-prem systems/data residency → Outposts; mobile/5G devices → Wavelength; end users in a specific city → Local Zones
- Local Zones and Wavelength Zones are opt-in extensions of an existing Region/VPC; Outposts is physical rack hardware you order and host yourself

## Real-world use case

A hospital must keep patient imaging data physically on-site for regulatory reasons while still using familiar AWS APIs and tooling. It deploys an AWS Outposts rack in its own data center, running EC2/EBS/S3 locally through the same consoles/CLI as the cloud, while non-sensitive workloads stay in the parent AWS Region.
