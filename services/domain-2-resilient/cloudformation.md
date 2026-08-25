# AWS CloudFormation — Management/IaC (Domain(s): 2)

| Field | Detail |
|---|---|
| **Purpose** | Declarative way of outlining AWS infrastructure as code; CloudFormation creates resources in the right order with the exact configuration specified |
| **Serverless?** | Fully managed |
| **Security** | Service Role (IAM role) lets CloudFormation create/update/delete stack resources on a user's behalf, enabling least-privilege — users don't need direct permissions on the underlying resources; requires `iam:PassRole` |
| **Resiliency / HA** | Enables immutable infrastructure — destroy and re-create environments on the fly instead of patching in place; supports re-creating a full DR environment from templates |
| **Performance** | Declarative programming — no need to figure out ordering/orchestration yourself |
| **Cost model** | Each resource in a stack can be tagged with an identifier to see stack cost; can estimate costs from a template before deploying; savings strategy: auto-delete/recreate Dev stacks outside business hours |
| **Integrates with** | Infrastructure Composer (visualize resources/relationships), almost all AWS resources (custom resources for anything unsupported), CodePipeline/CodeBuild for CI/CD *(gk)* |

## Core concepts

| Concept | Detail |
|---|---|
| Stack | A collection of resources created/managed together as one unit from a template |
| Change Set | Preview of what CloudFormation will change (create/update/delete) before actually applying an update *(gk)* |
| Drift Detection | Detects when actual resource configuration has diverged from what the template/stack defines *(gk)* |
| StackSets | Deploy the same stack across **multiple accounts and multiple regions** from one operation *(gk)* |
| Immutable infrastructure | Instead of patching servers in place, replace them by deploying a new stack/resources and tearing down the old — reduces config drift |

## Benefits

| Benefit | Detail |
|---|---|
| Infrastructure as Code | No manual resource creation; changes to infra reviewed through code (version control, review, repeatability) |
| Cost visibility | Per-resource cost tagging; cost estimation before deployment |
| Productivity | Destroy/re-create environments on the fly; auto-generates a diagram of the template resources |
| Reuse | Leverage existing templates from the community; don't reinvent the wheel |
| Coverage | Supports almost all AWS resources; custom resources cover the rest |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "reproducibly deploy the same infrastructure across environments/regions/accounts" | CloudFormation (+ StackSets for multi-account/region) |
| "let users create resources without giving them direct IAM permissions on those resources" | CloudFormation Service Role (least privilege) |
| "preview changes before applying an infrastructure update" | Change Sets |
| "detect if someone manually changed a resource outside of CloudFormation" | Drift Detection |
| "quickly re-create a whole DR environment" | CloudFormation template re-deploy (DR automation) |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| CloudFormation for app-level configuration management (not infra) | It provisions/manages AWS resources, not application config/state | Systems Manager Parameter Store / application-level config tools |
| Manually recreating resources for "control" | Manual creation loses the review/repeatability benefits and is error-prone | CloudFormation IaC |
| Updating a stack directly without previewing impact | Risk of unintended resource replacement/deletion | Use a Change Set first |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Required IAM permission for Service Roles | **iam:PassRole** | Needed by the user creating/updating the stack |

## Exam key points

- CloudFormation Service Roles let you grant users the ability to run a stack (e.g. create a VPC + EC2 + RDS) without granting them direct IAM permission on VPC/EC2/RDS themselves — this is the classic least-privilege exam scenario for CFN.
- Always run a Change Set before updating a stack in production — it previews create/update/delete/replace impact so you don't get surprised by an unintended resource replacement.
- StackSets deploy one template across multiple accounts AND multiple regions from a single operation — the answer whenever a question needs consistent infra across an AWS Organization.
- Drift Detection catches manual/out-of-band changes made outside CloudFormation — it flags divergence, it does not auto-remediate it.
- CloudFormation manages AWS resource provisioning, not application-level configuration — that's Systems Manager Parameter Store or similar.

## Real-world use case

An enterprise with dozens of AWS accounts across an AWS Organization uses CloudFormation StackSets to roll out a standard security baseline (CloudTrail, GuardDuty, a mandatory VPC layout) to every account and region in one operation, and uses Change Sets in each account's CI/CD pipeline so engineers can review exactly what a template update will create, modify, or delete before it goes live.
