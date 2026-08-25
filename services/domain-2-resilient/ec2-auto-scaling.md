# EC2 Auto Scaling — Compute (Domain(s): 2, 4)

| Field | Detail |
|---|---|
| **Purpose** | Automatically scale out/in the number of EC2 instances to match load, and re-create terminated/unhealthy instances |
| **Serverless?** | Managed — the Auto Scaling Group (ASG) itself is free, you only pay for underlying EC2 instances |
| **Security** | Launch Template carries Security Groups, SSH key pair, and IAM Role attached to each launched instance |
| **Resiliency / HA** | Multi-AZ ASG re-creates instances lost to failure; integrates with a Load Balancer for health checks and traffic registration; ensures min/max/desired instance counts are maintained |
| **Performance** | Scale out/in driven by CloudWatch alarms on metrics (CPUUtilization, RequestCountPerTarget, Network In/Out, custom metrics); Cooldown period (default **300 seconds**) prevents thrashing after a scaling action |
| **Cost model** | ASG has no additional charge; cost optimization comes from right-sizing min/max capacity and choosing cheaper purchasing options (Spot, Reserved) in the Launch Template |
| **Integrates with** | Launch Templates, Elastic Load Balancing, CloudWatch (alarms/metrics), AMI, EC2 purchasing options (On-Demand, Spot, Reserved) |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "handle variable/unpredictable load automatically", "scale out and in" | ASG dynamic scaling — adds/removes EC2 instances based on CloudWatch alarms |
| "keep average CPU around a target percentage" | Target Tracking Scaling policy — simplest to set up, e.g. keep average CPU ~**40%** |
| "when alarm fires add/remove a fixed number of instances" | Simple/Step Scaling policy — e.g. CPU > **70%** add **2** units, CPU < **30%** remove **1** |
| "known traffic pattern, e.g. every Friday at 5pm" | Scheduled Scaling — set min capacity ahead of a known event |
| "continuously forecast load and pre-scale" | Predictive Scaling — forecasts load and schedules scaling ahead of time |
| "distribute requests evenly per target instance" | Scale on RequestCountPerTarget metric via attached ALB |
| "re-create instance automatically when EC2 fails a health check" | ASG health check + Launch Template re-launches a replacement instance |
| "reduce configuration/boot time so instances serve traffic faster" | Use a pre-baked/ready-to-use AMI in the Launch Template to shorten cooldown impact |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need to scale a single database instance's compute/memory" | ASG performs horizontal scaling (more instances), not vertical scaling of one instance | Vertical scaling (change instance size) — e.g. RDS/ElastiCache instance class change |
| "Just launch more instances manually when traffic spikes" | Manual launches don't self-heal, aren't tied to alarms, and don't guarantee min/max bounds | ASG with dynamic scaling policies |
| "Use Launch Configuration for new ASGs" | Launch Configurations are the older, deprecated construct | Launch Template (current standard, supports versioning) |
| "Set cooldown to 0 to scale faster and just accept instability" | Cooldown exists to let metrics stabilize after a scaling action; removing it can cause thrashing | Tune cooldown appropriately (default **300s**), don't disable outright unless requests are short |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Default scaling cooldown period | **300 seconds** | ASG won't launch/terminate more instances during this window |
| Example Target Tracking value | **~40%** average CPU | Illustrative target-tracking example from course material |
| Example Step Scaling thresholds | CPU > **70%** → add **2**; CPU < **30%** → remove **1** | Illustrative example |
| Example Scheduled Scaling trigger | min capacity → **10** at **5 pm** on Fridays | Illustrative example |
| Example RequestCountPerTarget target | **3** | Illustrative example from slides |
| Lifecycle hooks (Pending/Terminating states to run custom actions before instance enters service or terminates) | N/A | *(gk)* — not explicit in slides, standard ASG feature |
| Warm pools (pre-initialized stopped/running instances to reduce launch latency) | N/A | *(gk)* — not explicit in slides, standard ASG feature |
| Vertical scaling range (EC2, for contrast) | t2.nano (**0.5 GB** RAM, **1** vCPU) to u-12tb1.metal (**12.3 TB** RAM, **448** vCPUs) | Shows limit of vertical vs horizontal scaling |

## Exam key points

- ASG performs horizontal scaling only (add/remove instances) — vertical scaling (bigger instance type) is a separate, manual/different concept and is NOT what ASG does.
- Target Tracking is the simplest policy (set-and-forget a metric target, e.g. ~40% CPU); Step/Simple Scaling reacts to specific alarm thresholds with defined add/remove amounts; Scheduled Scaling handles known future traffic patterns; Predictive Scaling forecasts and pre-scales ahead of anticipated load.
- Cooldown (default 300s) exists to let newly launched instances' metrics stabilize before another scaling action fires — don't set it to 0 just to "scale faster," it causes thrashing.
- Launch Templates (not the deprecated Launch Configurations) are the current standard — they support versioning and are the only option for some newer features.
- An ASG attached to an ELB uses the load balancer's health checks (not just EC2 status checks) to decide whether to replace an instance.

## Real-world use case

A ticket-sales website expects a huge traffic spike the moment a popular concert goes on sale. It configures an ASG with Target Tracking scaling on CPU utilization for normal day-to-day variance, plus a Scheduled Scaling action that raises the minimum capacity right before the on-sale time — combining reactive and proactive scaling so the site doesn't fall over during the initial rush.
