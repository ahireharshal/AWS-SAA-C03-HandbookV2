# AWS Snow Family — Migration (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Physical, ruggedized devices to move very large amounts of data (GB to PB scale) into/out of AWS when network transfer is too slow or impractical |
| **Serverless?** | Physical hardware shipped by AWS |
| **Security** | Data encrypted at rest on the device (256-bit encryption) *(gk)*; tamper-resistant enclosure |
| **Resiliency / HA** | N/A — one-time or scheduled physical shipment |
| **Performance** | Bypasses network bandwidth limits entirely — the classic "never underestimate the bandwidth of a truck full of hard drives" exam angle |
| **Cost model** | Pay per device/job + shipping, versus per-GB internet transfer costs; becomes cheaper than internet transfer once data volume is large enough that transfer time is measured in weeks/months (per slide: 200 TB over 100 Mbps = ~185 days) |
| **Integrates with** | Can be combined with AWS DMS for database migration workloads (per slide) |

## Devices, capacity, and use case (exam-relevant, historical figures) *(web)*

| Device | Approx. capacity | Typical use case |
|---|---|---|
| Snowcone | **8 TB** (HDD) / **14 TB** (SSD) | Small, edge/portable data transfer or edge compute in space-constrained environments |
| Snowball Edge (Storage Optimized) | **~80 TB** usable (older gen) up to **210 TB** (latest gen) | Large-scale data migration, can also run limited compute/Lambda at the edge |
| Snowball Edge (Compute Optimized) | Storage + significant vCPU/GPU for edge compute | Edge processing before/during transfer (ML inference, data preprocessing) |
| Snowmobile | Up to **100 PB** per vehicle | Exabyte-scale, entire data center migrations, shipped in a 45-foot ruggedized shipping container |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "migrate petabytes of data with limited/slow internet bandwidth" | Snowball / Snowmobile — physical transfer bypasses network limits |
| "one-time large bulk migration, weeks over the internet vs. days by mail" | Snow Family device, chosen by comparing transfer-time math |
| "edge location with no reliable connectivity needs local compute + storage" | Snowball Edge (Compute Optimized) |
| "small, portable, rugged device for edge data collection" | Snowcone |
| "migrate an entire data center (exabyte scale)" | Snowmobile |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Snowball for small (GB-scale) or recurring transfers | Physical shipping overhead isn't worth it for small/frequent transfers | AWS DataSync or S3 Transfer Acceleration |
| Snowmobile for a mid-size (TB-scale) migration | Overkill — designed for exabyte-scale, whole-datacenter moves | Snowball Edge |
| Snow Family for ongoing continuous replication | It's a one-time (or periodic manual) physical transfer, not continuous | AWS DataSync or Direct Connect + DMS |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Snowcone capacity | **8 TB** HDD / **14 TB** SSD *(web)* | Smallest, portable device |
| Snowball Edge Storage Optimized capacity | up to **210 TB** (latest generation) *(web)* | Larger prior generations existed at ~80 TB |
| Snowmobile capacity | up to **100 PB** per vehicle *(web)* | Exabyte-scale migrations |
| Break-even example (200 TB) | **~185 days** over 100 Mbps internet vs. **~1 week** via Snowball | From slide worked example, illustrates when to choose physical transfer |
