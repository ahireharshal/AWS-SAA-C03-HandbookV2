# Amazon VPC — Networking (Domain(s): 1, 3)

| Field | Detail |
|---|---|
| **Purpose** | Logically isolated virtual network in AWS where you launch resources (subnets, routing, gateways) |
| **Serverless?** | Managed (core constructs like route tables/IGW are AWS-managed; NAT Instance is self-managed EC2-based) |
| **Security** | Security Groups (instance-level, stateful) + NACLs (subnet-level, stateless); private subnets have no route to Internet Gateway |
| **Resiliency / HA** | Subnets tied to a single AZ; span multiple AZs for HA; IGW and Gateway VPC Endpoints are automatically HA/redundant; NAT Gateway is HA only within its own AZ (need one per AZ for fault tolerance) |
| **Performance** | NAT Gateway: **5 Gbps** baseline, scales automatically up to **100 Gbps**; VPC Peering/Endpoints add no extra hop overhead |
| **Cost model** | NAT Gateway: per-hour + per-GB processed; Interface Endpoint: per-hour + per-GB processed; Gateway Endpoint (S3/DynamoDB): **free** |
| **Integrates with** | Internet Gateway, NAT Gateway/Instance, VPC Peering, Transit Gateway, Direct Connect, Site-to-Site VPN, VPC Endpoints, VPC Flow Logs, Route 53 |

## Core building blocks

| Component | Key facts |
|---|---|
| VPC | Max **5** VPCs per region (soft limit); max **5** CIDR blocks per VPC; CIDR size min **/28** (**16** IPs), max **/16** (**65,536** IPs) |
| Subnet | Tied to **one** AZ; AWS reserves **5** IPs per subnet (network, VPC router, DNS, future use, broadcast) |
| Public subnet | Has a route to an Internet Gateway (**0.0.0.0/0** → igw) |
| Private subnet | No direct route to IGW; outbound internet via NAT Gateway/Instance only |
| Route Table | Controls subnet-level routing; must be edited to enable IGW, peering, endpoints, VPN |
| Internet Gateway (IGW) | Horizontally scaled, HA, redundant; **1 VPC : 1 IGW**; created separately and attached |
| Bastion Host | Public EC2 used to SSH into private-subnet instances; its SG must allow inbound 22 from a restricted CIDR |

## NAT Gateway vs. NAT Instance

| Attribute | NAT Gateway | NAT Instance |
|---|---|---|
| Availability | HA within its AZ only (deploy one per AZ, no cross-AZ failover) | Manual failover via ASG + script, not HA out of the box |
| Bandwidth | Up to **100 Gbps** (auto-scaling from **5 Gbps**) | Depends on EC2 instance type |
| Maintenance | Fully managed by AWS | Managed by you (OS patches, scaling) |
| Cost | Per hour + per GB data processed (**$0.045**/hr + **$0.045**/GB) | Per hour (EC2 instance cost) + data transfer |
| Security Groups | Not used/needed | You manage SG rules |
| Use as Bastion? | No | Yes (dual purpose possible) |
| Setup | Must disable EC2 Source/Destination Check = N/A (no EC2) | Must disable Source/Destination Check |

## Security Groups vs. NACLs

| Attribute | Security Group | NACL |
|---|---|---|
| Scope | Instance level (ENI) | Subnet level |
| Rule types | Allow rules only | Allow AND Deny rules |
| State | Stateful (return traffic auto-allowed) | Stateless (must explicitly allow return/ephemeral traffic) |
| Evaluation | All rules evaluated before deciding | Rules evaluated in order, lowest number first, first match wins |
| Applies to | Only instances explicitly associated | Automatically applies to all instances in the subnet |
| Rule numbering | N/A | **1–32766**, AWS recommends incrementing by **100**; default `*` rule denies |
| Default behavior | New SG denies all inbound, allows all outbound | Default NACL allows all in/out; a newly-created custom NACL denies everything |

## VPC Endpoints (Gateway vs. Interface / PrivateLink)

| Attribute | Gateway Endpoint | Interface Endpoint (PrivateLink) |
|---|---|---|
| Supported services | Only **S3** and **DynamoDB** | Most AWS services |
| Mechanism | Target entry in a route table | Provisions an ENI with a private IP; needs a Security Group |
| Cost | **Free** | $ per hour + $ per GB processed |
| Preferred at exam | Yes, for S3/DynamoDB — default answer | Needed when access is from on-premises (S2S VPN/DX), a different VPC, or a different region |
| Removes need for | NAT Gateway / IGW to reach S3/DynamoDB | NAT Gateway / IGW to reach the service |

## VPC Peering

| Field | Detail |
|---|---|
| What it does | Privately connects two VPCs to behave as one network |
| Constraint | CIDRs must **not overlap** |
| Transitivity | **Not transitive** — must create a separate peering connection for every VPC pair that needs to talk |
| Cross-account/region | Supported |
| Route tables | Must be manually updated in each VPC's subnets |
| Security Group reference | Can reference a SG in a peered VPC (cross-account, same region) |

## VPC Flow Logs

| Field | Detail |
|---|---|
| Levels | VPC, Subnet, or ENI level |
| Destinations | S3, CloudWatch Logs, Kinesis Data Firehose |
| Also captures | ELB, RDS, ElastiCache, Redshift, WorkSpaces, NAT Gateway, Transit Gateway managed interfaces |
| Key fields | srcaddr/dstaddr, srcport/dstport, action (ACCEPT/REJECT), log-status |
| Troubleshooting | Inbound REJECT → NACL or SG; Inbound ACCEPT + Outbound REJECT → NACL only |
| Query with | Athena (on S3) or CloudWatch Logs Insights |
| IAM requirement | Service role needs `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` to publish to CloudWatch |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "isolate resources in a private network" | VPC + private subnets with no IGW route |
| "block a specific IP address at subnet level" | NACL — stateless allow/deny rules |
| "instance-level stateful firewall" | Security Group |
| "private connectivity to S3/DynamoDB, no internet exposure, free" | Gateway VPC Endpoint |
| "private connectivity to most other AWS services from within VPC" | Interface Endpoint (PrivateLink) |
| "connect two VPCs privately, small number of VPCs" | VPC Peering |
| "troubleshoot dropped/rejected traffic between instances" | VPC Flow Logs |
| "SSH into private EC2 instances securely" | Bastion Host in public subnet |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| NAT Instance is "cheaper looking" | Not HA by default, bandwidth capped by instance type, requires patching | NAT Gateway for production HA workloads |
| VPC Peering seems to scale to many VPCs | Non-transitive — becomes an unmanageable mesh at scale | Transit Gateway |
| Interface Endpoint for S3 to "keep it consistent" | Costs $/hr + $/GB when Gateway Endpoint is free for S3/DynamoDB | Gateway Endpoint |
| NACL to allow a single instance access | NACL applies to the whole subnet, not one instance | Security Group |
| Security Group to explicitly DENY an IP | SGs support allow rules only | NACL |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Max VPCs per region | **5** | Soft limit |
| Max CIDR blocks per VPC | **5** | — |
| VPC CIDR size range | **/16** to **/28** | /16 = 65,536 IPs, /28 = 16 IPs |
| Reserved IPs per subnet | **5** | First 4 + last 1 |
| NAT Gateway baseline bandwidth | **5 Gbps** | Auto-scales to **100 Gbps** |
| Default VPC private range (AWS) | **172.16.0.0/12** | Default VPC uses this RFC1918 block |
| Private IPv4 ranges | **10.0.0.0/8**, **172.16.0.0/12**, **192.168.0.0/16** | RFC 1918 |
| NACL rule number range | **1–32766** | Lower number = higher precedence |

## Exam key points

- Security Groups = instance-level, stateful, allow-only; NACLs = subnet-level, stateless, allow AND deny — if the question needs to explicitly block a single IP/CIDR, it must be a NACL, since Security Groups can't deny
- Gateway Endpoints (S3/DynamoDB only) are free and the default exam answer for private S3/DynamoDB access; Interface Endpoints (PrivateLink) cost money and are needed for most other services or cross-region/on-prem access
- VPC Peering is non-transitive — a mesh of many peered VPCs doesn't scale; Transit Gateway is the answer once peering connections start multiplying
- A NAT Gateway is HA only within its own AZ — one per AZ is required for true multi-AZ fault tolerance; a NAT Instance needs a manual ASG-based failover and has EC2-instance-type-limited bandwidth
- Flow Logs troubleshooting shortcut: inbound REJECT means check both NACL and SG; inbound ACCEPT but outbound REJECT means the problem is the NACL only (SGs are stateful so they wouldn't reject the return leg)
- A subnet is tied to exactly one AZ; span multiple subnets across AZs for HA, and remember AWS reserves 5 IPs per subnet

## Real-world use case

A three-tier web application deploys its web servers in public subnets (with a route to the Internet Gateway), its application and database tiers in private subnets across two AZs, uses NAT Gateways (one per AZ) for outbound patching traffic, and a Gateway Endpoint for free private access from the app tier to an S3 bucket holding static assets — with Security Groups locking down which tier can talk to which, and NACLs providing a coarse subnet-level backstop.

## Architecture Diagrams

![Full VPC layout in one diagram: public/private subnets, IGW, NAT Gateway, route tables, NACLs, security groups, VPC endpoints, Transit Gateway, Site-to-Site VPN, and Direct Connect.](../../assets/domain-1-secure/vpc-components-diagram.png)
*Source: course slide 698*

![NAT Gateway deployed per-AZ (with its own route table) for high availability - a NAT Gateway itself is AZ-scoped, not automatically multi-AZ.](../../assets/domain-1-secure/vpc-nat-gateway-high-availability.png)
*Source: course slide 718*

![VPC Peering: a direct, non-transitive connection between two VPCs with per-subnet route table entries pointing at the peering connection.](../../assets/domain-1-secure/vpc-peering-layout.png)
*Source: course slide 731*

![Gateway Endpoint (S3/DynamoDB, via route table) vs. Interface Endpoint (PrivateLink ENI in a subnet) inside a VPC.](../../assets/domain-1-secure/vpc-endpoints-gateway-interface.png)
*Source: course slide 732*

![Three common Flow Logs consumption patterns: CloudWatch Logs Insights, CloudWatch Alarm to SNS, and S3 to Athena/QuickSight.](../../assets/domain-1-secure/vpc-flow-logs-architectures.png)
*Source: course slide 741*

![Egress-only Internet Gateway - the IPv6 equivalent of a NAT Gateway, allowing outbound-only traffic.](../../assets/domain-1-secure/vpc-egress-only-internet-gateway.png)
*Source: course slide 763*

![Bastion host in a public subnet used to SSH into private-subnet EC2 instances; its security group is the only one allowed inbound from the corporate CIDR.](../../assets/domain-1-secure/vpc-bastion-host-layout.png)
*Source: course slide 712*
