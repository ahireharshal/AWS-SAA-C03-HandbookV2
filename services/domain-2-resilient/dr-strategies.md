# Disaster Recovery Strategies — Resilience Concept (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Four standard patterns for recovering a workload after a disaster, trading off cost against RTO/RPO |
| **Serverless?** | N/A — architectural pattern, not a single service |
| **Security** | Same security controls as the primary environment must be replicated to the DR target (IAM, encryption, network) *(gk)* |
| **Resiliency / HA** | Core subject of this file — see comparison table below |
| **Performance** | Faster RTO strategies cost more and require more standing infrastructure |
| **Cost model** | Backup & Restore cheapest → Multi-Site Active/Active most expensive |
| **Integrates with** | Route 53 (DNS failover), RDS/Aurora cross-region replication, S3 Cross-Region Replication, AWS Backup, AWS Elastic Disaster Recovery (DRS), CloudFormation/Elastic Beanstalk for environment re-creation |

## Disaster recovery types

| Type | Detail |
|---|---|
| On-premise → On-premise | Traditional DR, very expensive |
| On-premise → AWS Cloud | Hybrid recovery |
| AWS Region A → AWS Region B | Cloud-native multi-region DR |

## RPO vs. RTO

| Term | Meaning |
|---|---|
| RPO (Recovery Point Objective) | Maximum acceptable amount of **data loss**, measured as time before the disaster |
| RTO (Recovery Time Objective) | Maximum acceptable **downtime** before the workload is back up, measured as time after the disaster |

## The four DR strategies (ordered by increasing cost, decreasing RTO)

| Strategy | Description | RTO | RPO | Relative cost |
|---|---|---|---|---|
| Backup & Restore | Regular backups/snapshots pushed to S3/Glacier; nothing running in DR region until needed | Slowest (hours) | Highest (since last backup) | Lowest |
| Pilot Light | Small version of the critical core always running (e.g., DB replicating live, app servers stopped) | Faster than Backup & Restore | Low — DB kept in near-sync | Low-Medium |
| Warm Standby | Full system running at **minimum/reduced scale**; scales up to production load on failover | Fast (minutes) | Low | Medium-High |
| Multi-Site Active/Active (Hot Site) | Full production-scale system running simultaneously in both sites/regions | Very low (minutes or seconds) | Near zero | Highest |

## DR building blocks by category

| Category | Services / techniques |
|---|---|
| Backup | EBS Snapshots, RDS automated backups/snapshots, S3/S3-IA/Glacier + Lifecycle Policy, S3 Cross-Region Replication, Snowball or Storage Gateway from on-premises |
| High Availability | Route 53 for DNS migration region-to-region, RDS Multi-AZ, ElastiCache Multi-AZ, EFS, S3, Site-to-Site VPN as a Direct Connect backup |
| Replication | RDS Cross-Region Replication, Aurora Global Database, on-premises-to-RDS DB replication, Storage Gateway |
| Automation | CloudFormation / Elastic Beanstalk to re-create environments, CloudWatch alarms to recover/reboot EC2, Lambda for custom automation |
| Chaos engineering | Randomly terminating resources to test resilience (e.g., Netflix "Simian Army") |

## AWS Elastic Disaster Recovery (DRS)

| Field | Detail |
|---|---|
| Formerly | CloudEndure Disaster Recovery |
| Purpose | Quickly recover physical, virtual, and cloud-based servers into AWS |
| Mechanism | Continuous block-level replication (via AWS Replication Agent) to a low-cost staging area (small EC2 + EBS) |
| Failover | Minutes — launches full-size target EC2/EBS from the staging area |
| Failback | Supported — can replicate changes back to the source |
| Use cases | Protect critical DBs (Oracle, MySQL, SQL Server), enterprise apps (SAP), ransomware recovery |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "cheapest DR, can tolerate hours of downtime" | Backup & Restore |
| "critical core systems must recover faster than backup/restore, cost-sensitive" | Pilot Light |
| "full system always running at reduced capacity, scale up on disaster" | Warm Standby |
| "near-zero downtime, cost is not the primary concern" | Multi-Site Active/Active |
| "continuously replicate on-prem/cloud servers into AWS for fast recovery" | AWS Elastic Disaster Recovery (DRS) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Picking Multi-Site Active/Active for a low-budget workload | Most expensive strategy — full production scale running in two places | Pilot Light or Warm Standby |
| Picking Backup & Restore when RTO must be minutes | Backup & Restore has the **slowest** RTO of the four strategies | Warm Standby or Multi-Site Active/Active |
| Using Pilot Light but expecting near-zero RTO | Only the critical core is running; still needs to scale up compute on failover | Warm Standby (full system at min scale) or Multi-Site |
| Manual DR scripts/runbooks for repeatable recovery | Error-prone and slow to execute under pressure | CloudFormation / Elastic Beanstalk automation |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| RTO/RPO ordering (fastest to slowest) | Multi-Site Active/Active < Warm Standby < Pilot Light < Backup & Restore | Faster RTO = higher cost |
| DRS failover time | **Minutes** | From staging to production target instances |
| DRS replication lag | **Seconds** | Continuous block-level replication |

## Exam key points

- Memorize the cost/RTO ordering: Backup & Restore (cheapest, slowest) < Pilot Light < Warm Standby < Multi-Site Active/Active (most expensive, fastest) — most scenario questions are just "match the RTO/cost requirement to the strategy."
- Pilot Light keeps only the critical core (typically the database) running/replicating live; compute still has to be launched and scaled on failover, so it is NOT near-zero RTO — that's the #1 distractor trap.
- Warm Standby runs the FULL stack at reduced/minimum scale continuously, then scales up on failover — distinguishes it from Pilot Light (partial stack) and Multi-Site (already at full scale).
- AWS Elastic Disaster Recovery (DRS, formerly CloudEndure) is the answer for "continuously replicate physical/virtual/on-prem/other-cloud servers into AWS" with minutes-level failover — it's block-level replication into a low-cost staging area, not a snapshot-based strategy.
- RPO = how much data you can afford to lose (measured backward in time from the disaster); RTO = how long you can afford to be down (measured forward from the disaster) — a classic exam mix-up.

## Real-world use case

A mid-size retailer runs its e-commerce platform in one AWS region and wants disaster recovery without paying to run a full duplicate stack 24/7. It adopts a Warm Standby strategy: a scaled-down version of the full application (web, app, and a replicating database) runs continuously in a second region, and on failover Auto Scaling and Route 53 DNS failover scale it up to production capacity within minutes.

## Architecture Diagrams

![Backup & Restore (highest RTO, lowest cost): scheduled snapshots/Snowball to S3/Glacier, restored to EC2/RDS only after a disaster.](../../assets/domain-2-resilient/dr-backup-and-restore.png)
*Source: course slide 779*

![Pilot Light: a minimal core (e.g. a running but undersized RDS instance) stays live in the DR region; compute is launched from AMIs on failover.](../../assets/domain-2-resilient/dr-pilot-light.png)
*Source: course slide 780*

![Warm Standby: a full but minimally-sized stack runs continuously in the DR region and scales to production load on failover.](../../assets/domain-2-resilient/dr-warm-standby.png)
*Source: course slide 781*

![Multi-Site/Hot Site: full production scale running active-active in both the primary and DR regions (lowest RTO, highest cost).](../../assets/domain-2-resilient/dr-multi-site-hot-site.png)
*Source: course slide 782*

![All-AWS Multi-Region: active-active pattern using Aurora Global Database replication with Route 53 for regional failover.](../../assets/domain-2-resilient/dr-all-aws-multi-region.png)
*Source: course slide 783*

![AWS Elastic Disaster Recovery (DRS): continuous block-level replication from on-prem/other-cloud servers into a low-cost staging area, launching full target instances on failover.](../../assets/domain-2-resilient/dr-elastic-disaster-recovery.png)
*Source: course slide 785*
