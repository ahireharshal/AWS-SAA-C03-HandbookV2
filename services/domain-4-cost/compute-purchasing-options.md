# EC2/Compute Purchasing Options — Cost Management (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Choose the right EC2 pricing model to match workload predictability and cost sensitivity |
| **Serverless?** | N/A — applies to EC2 (and Savings Plans extend to Fargate/Lambda) |
| **Security** | N/A — pricing model doesn't change the security posture |
| **Resiliency / HA** | Spot Instances can be reclaimed with **2-minute** warning — not suitable alone for stateful/HA-critical workloads *(gk)* |
| **Performance** | On-Demand/Reserved/Savings Plans give guaranteed capacity; Spot capacity is not guaranteed |
| **Cost model** | Core subject of this file — see comparison table |
| **Integrates with** | Auto Scaling Groups (mixed instance policies combining On-Demand + Spot), AWS Budgets, Cost Explorer (Savings Plan recommendations) |

## On-Demand vs. Reserved Instances vs. Savings Plans vs. Spot

| Attribute | On-Demand | Reserved Instances | Savings Plans | Spot Instances |
|---|---|---|---|---|
| Commitment | None | **1 or 3 years** *(gk)* | **1 or 3 years** *(gk)* | None |
| Discount vs. On-Demand | 0% (baseline) | Up to **~72%** *(gk)* | Up to **~72%** *(gk)* | Up to **~90%** *(gk)* |
| Flexibility | Full — any instance, any time | Locked to instance family/region (Standard) or flexible (Convertible) *(gk)* | Compute Savings Plans: any instance family/region/OS/tenancy, incl. Fargate/Lambda; EC2 Instance Savings Plans: locked to instance family in a region *(gk)* | None — can be interrupted with **2-minute** notice *(gk)* |
| Best for | Short-term, spiky, unpredictable workloads | Steady-state, predictable long-running workloads | Steady-state workloads needing pricing flexibility across compute types | Fault-tolerant, flexible, interruptible workloads (batch, CI/CD, big data) |
| Risk | Highest unit cost | Underutilization risk if workload changes | Lower lock-in risk than RIs due to flexibility | Interruption risk — not for critical always-on workloads |

## Reserved Instances subtypes *(gk)*

| Type | Detail |
|---|---|
| Standard RI | Highest discount, cannot change instance attributes |
| Convertible RI | Lower discount than Standard, can change instance family/OS/tenancy during the term |
| Scheduled RI | Reserved for specific recurring time windows (e.g., a few hours a day) |

## Savings Plans subtypes *(gk)*

| Type | Detail |
|---|---|
| Compute Savings Plans | Most flexible — applies to any EC2 instance family/region, plus Fargate and Lambda |
| EC2 Instance Savings Plans | Higher discount than Compute SP, but locked to a specific instance family in a specific region |

## EC2 Hibernation *(gk)*

| Field | Detail |
|---|---|
| Purpose | Preserves in-memory (RAM) state to EBS root volume on stop, so instance resumes from where it left off instead of a cold boot |
| Use case | Long-running processes/caches that are expensive to rebuild; workloads with predictable stop/start (e.g., overnight shutdown to save cost) |
| Requirement | Root volume must be EBS, encrypted, and large enough to hold RAM contents; instance RAM size limits apply |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "unpredictable, short-term workload, no commitment" | On-Demand |
| "steady-state workload running 24/7 for a year+, known instance type" | Reserved Instances (Standard) |
| "predictable spend commitment but want flexibility across instance families/regions/Fargate" | Compute Savings Plans |
| "fault-tolerant batch job, can tolerate interruption, minimize cost" | Spot Instances |
| "stop cost overnight but resume instantly without losing in-memory state" | EC2 Hibernation |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Spot Instances for a critical, always-available production database | Spot can be reclaimed with 2-minute notice — not resilient for stateful critical workloads | On-Demand or Reserved Instances (with HA design) |
| Standard RI when workload's instance family may change over the term | Standard RI is locked to instance attributes, causing waste if requirements shift | Convertible RI or Compute Savings Plans |
| On-Demand for a known, steady 3-year workload | Leaves a large discount (RI/Savings Plans) unclaimed | Reserved Instances or Savings Plans |
| EC2 Hibernation to "save cost by stopping unused instances" without regard to RAM/EBS requirements | Requires an encrypted EBS root volume sized for RAM; not universally applicable | Regular Stop/Start if hibernation isn't supported |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| RI / Savings Plans commitment terms | **1 year or 3 years** *(gk)* | — |
| RI discount (up to) | **~72%** *(gk)* | Vs. On-Demand, varies by term/payment option |
| Spot discount (up to) | **~90%** *(gk)* | Vs. On-Demand |
| Spot interruption notice | **2 minutes** *(gk)* | Time given before reclaim |

## Exam key points

- Spot vs. RI/Savings Plans is the #1 exam confusion: Spot gives the deepest discount but is interruptible with 2-minute notice; RI/Savings Plans discount a commitment while keeping capacity guaranteed
- Standard RI locks instance attributes; Convertible RI can change family/OS/tenancy mid-term (lower discount); Scheduled RI reserves recurring time windows only
- Compute Savings Plans = most flexible (any instance family/region/OS/tenancy, plus Fargate/Lambda); EC2 Instance Savings Plans = higher discount but locked to one instance family/region
- Savings Plans commit to a $/hour spend, not to a specific instance — that's the key difference from RIs, which reserve specific capacity/attributes
- EC2 Hibernation needs an encrypted EBS root volume large enough to hold RAM — it preserves in-memory state, it isn't just "stop and resume"
- On-Demand wins for short, unpredictable, non-interruptible workloads — no commitment beats a locked-in discount you can't actually use

## Real-world use case

A media company runs a steady fleet of streaming transcoding servers 24/7 and buys a 3-year Compute Savings Plan for a guaranteed discount while retaining flexibility to shift instance families as newer GPU types are released; meanwhile its nightly video-rendering batch jobs run on Spot Instances, since an occasional interruption just delays the job rather than breaking anything.
