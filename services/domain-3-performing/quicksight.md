# Amazon QuickSight — Analytics (Domain(s): 3)

| Field | Detail |
|---|---|
| **Purpose** | Serverless, machine learning-powered BI service to create interactive dashboards |
| **Serverless?** | Fully serverless |
| **Security** | QuickSight Users/Groups exist only within QuickSight, not IAM; Enterprise edition adds Column-Level Security (CLS) |
| **Resiliency / HA** | Fully managed, automatically scalable |
| **Performance** | SPICE in-memory engine for imported data — fast queries |
| **Cost model** | Per-session pricing |
| **Integrates with** | RDS, Aurora, Athena, Redshift, S3, Timestream, on-prem DBs (JDBC), SaaS sources |

## Key concepts

| Concept | Detail |
|---|---|
| **SPICE** | In-memory computation engine used when data is imported into QuickSight |
| **Dashboard** | Read-only snapshot of an analysis that can be shared; preserves filtering/parameters/controls/sort config |
| **Publishing** | Must publish an analysis before sharing it as a dashboard |
| **Data visibility** | Users who see a dashboard can also see the underlying data |
| **Editions** | Standard = Users only; Enterprise = Groups + Column-Level Security |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "business intelligence dashboards", "ad-hoc analysis" | Purpose-built serverless BI/visualization tool |
| "embed dashboards in an app" | Embeddable dashboards |
| "column-level security on BI data" | Enterprise edition CLS |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need to run the underlying SQL analytics, not just visualize" | QuickSight visualizes; querying is done upstream | Athena / Redshift |
| "Need IAM-based user management for dashboard access" | QuickSight users/groups are separate from IAM | N/A — QuickSight has its own user model |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| N/A | N/A | Slides don't give hard numeric limits for QuickSight (pricing is per-session, not a fixed number) |
