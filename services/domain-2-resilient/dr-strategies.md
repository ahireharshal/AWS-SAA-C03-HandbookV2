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
