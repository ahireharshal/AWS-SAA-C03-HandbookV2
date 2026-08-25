# AWS Cost Management Tools — Cost Management (Domain(s): 4)

| Field | Detail |
|---|---|
| **Purpose** | Visualize, forecast, budget for, and detect anomalies in AWS spend |
| **Serverless?** | Fully managed console tools |
| **Security** | IAM-controlled access to billing data; Cost and Usage Report stored in customer-owned S3 bucket |
| **Resiliency / HA** | N/A |
| **Performance** | Cost Explorer: hourly, monthly, or resource-level granularity |
| **Cost model** | Cost Explorer / Budgets / Cost Anomaly Detection: free; Cost and Usage Report: storage cost of the S3 bucket it writes to |
| **Integrates with** | SNS (Budgets alerts, Cost Anomaly Detection alerts), S3 (Cost and Usage Report), Savings Plans recommendations, tagging (cost allocation) |

## AWS Cost Explorer

| Field | Detail |
|---|---|
| Purpose | Visualize, understand, and manage AWS costs/usage over time |
| Granularity | Total costs across all accounts, or monthly/hourly/resource-level |
| Custom reports | Analyze cost and usage data with custom reports |
| Savings Plan advice | Recommends an optimal Savings Plan to lower your bill |
| Forecasting | Forecasts usage up to **18 months** based on historical usage |

## AWS Cost Anomaly Detection

| Field | Detail |
|---|---|
| Purpose | Continuously monitors cost/usage with ML to detect unusual spend, no manual thresholds needed |
| Learns | Your historic spend patterns to detect one-time spikes and/or continuous cost increases |
| Monitors | AWS services, member accounts, cost allocation tags, or cost categories |
| Output | Anomaly report with root-cause analysis; alerts via individual notification or daily/weekly SNS summary |

## AWS Budgets *(gk)*

| Field | Detail |
|---|---|
| Purpose | Set custom cost, usage, RI/Savings Plan utilization or coverage thresholds and get alerted when exceeded/forecast to exceed |
| Alerting | Via SNS or email |

## Cost and Usage Report (CUR) *(gk)*

| Field | Detail |
|---|---|
| Purpose | Most comprehensive, granular breakdown of AWS costs and usage, delivered to an S3 bucket you own |
| Consumption | Queried with Athena, loaded into Redshift/QuickSight for BI |

## Tagging for cost allocation *(gk)*

| Field | Detail |
|---|---|
| Purpose | Tag resources (e.g., `cost-center`, `project`) and activate them as **cost allocation tags** in Billing console to break down spend by tag in Cost Explorer/CUR |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "visualize/forecast AWS spend, choose Savings Plan" | Cost Explorer |
| "get notified automatically of unusual/unexpected spend spikes" | AWS Cost Anomaly Detection (ML-based, no manual thresholds) |
| "set a spending threshold and alert when close to/over budget" | AWS Budgets |
| "granular, queryable, resource-level billing data for BI/Athena" | Cost and Usage Report |
| "break down cost by team/project/environment" | Cost allocation tags |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| Budgets for detecting *unusual* one-off spend spikes | Budgets needs manually defined thresholds, doesn't learn patterns | AWS Cost Anomaly Detection |
| Cost Explorer for the most granular per-resource-hour raw data export | Cost Explorer is for visualization, not the rawest exportable dataset | Cost and Usage Report |
| Trying to break down cost by team without tagging resources first | Cost allocation requires tags to be applied and activated first | Apply tags + activate as cost allocation tags |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Cost Explorer forecast horizon | **18 months** | Based on historical usage |

## Exam key points

- Cost Anomaly Detection uses ML with no manual thresholds; Budgets requires you to define the threshold yourself — this is the key distinguishing exam angle
- Cost Explorer forecasts up to 18 months and recommends Savings Plans, but doesn't proactively alert you — pair it with Budgets or Anomaly Detection for notifications
- Cost and Usage Report (CUR) is the most granular, resource-level billing export, landing in your own S3 bucket for Athena/Redshift/QuickSight querying
- Cost allocation tags must be activated in the Billing console before they show up as a cost breakdown dimension in Cost Explorer/CUR — tagging resources alone isn't enough
- Budgets can alert on cost, usage, or RI/Savings Plan coverage/utilization thresholds, not just raw spend

## Real-world use case

A FinOps team wants a monthly alert if spend tagged "prod" exceeds $50k, and also an early warning if any team's spend suddenly spikes overnight with no pre-set threshold. They configure AWS Budgets for the fixed threshold and AWS Cost Anomaly Detection for the unexpected spike, since Budgets can't catch an anomaly it was never told to look for.
