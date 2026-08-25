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

## Exam key points

- QuickSight visualizes; it does not run the underlying SQL analytics itself — a scenario needing the actual heavy querying/joins points to Athena or Redshift feeding QuickSight, not QuickSight alone.
- QuickSight Users/Groups live entirely inside QuickSight's own permission model, separate from IAM — don't expect IAM policies to control per-user dashboard access directly.
- SPICE is the in-memory engine that accelerates queries only for data that has been imported into QuickSight (vs. live/direct-query connections, which hit the source each time).
- Column-Level Security (CLS) requires the Enterprise edition; Standard edition only has Users, not Groups or CLS — a distractor on "restrict which columns a group can see" questions.
- A dashboard is a published, read-only snapshot of an analysis — anyone who can see a dashboard can also see its underlying data, which matters for a security/compliance scenario.

## Real-world use case

A SaaS company wants to give each of its enterprise customers an embedded analytics dashboard inside its own product, restricting some customers from seeing certain financial columns; QuickSight Enterprise edition with embedded dashboards and Column-Level Security lets them do this without building a custom BI tool.
