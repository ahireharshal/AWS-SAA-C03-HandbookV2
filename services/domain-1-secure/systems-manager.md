# AWS Systems Manager — Management/Security (Domain(s): 1)

| Field | Detail |
|---|---|
| **Purpose** | Suite of tools for operational management: config/secrets storage (Parameter Store), remote command execution, patching, and shell access without SSH |
| **Serverless?** | Fully serverless / Managed (relies on SSM Agent on managed instances) |
| **Security** | Security through IAM; Parameter Store supports seamless KMS encryption; Session Manager removes need for open SSH ports/bastion hosts |
| **Resiliency / HA** | Regional service |
| **Performance** | Parameter Store: serverless, scalable, durable; supports version tracking |
| **Cost model** | Parameter Store Standard free; Advanced tier **$0.05** per advanced parameter per month; Run Command/Patch Manager free (pay for underlying resources) *(gk)* |
| **Integrates with** | KMS (encryption), EventBridge (notifications), CloudFormation, AWS Config (remediation via Automation Documents) |

## SSM Parameter Store

| Field | Detail |
|---|---|
| **Purpose** | Secure, hierarchical storage for configuration and secrets |
| **Encryption** | Optional seamless encryption using KMS (SecureString type) |
| **Hierarchy** | Path-based, e.g. `/my-department/my-app/prod/db-password`, fetched via `GetParameters`/`GetParametersByPath` |
| **Versioning** | Built-in version tracking of configuration/secrets |
| **Notifications** | EventBridge on parameter change/expiration |

### Standard vs Advanced tiers

| Feature | Standard | Advanced |
|---|---|---|
| Max parameters per account/region | **10,000** | **100,000** |
| Max parameter value size | **4 KB** | **8 KB** |
| Parameter policies (TTL/expiration) | No | Yes |
| Cost | Free | **$0.05** per advanced parameter per month |

## When to use

| Scenario keyword in question | Why this service fits |
|---|---|
| "store config/secrets in a hierarchy, cheap, no rotation needed" | SSM Parameter Store — free Standard tier, hierarchical paths |
| "assign a TTL/expiration to a parameter to force credential rotation reminders" | Parameter Policies (Advanced tier): Expiration, ExpirationNotification, NoChangeNotification |
| "SSH-free remote shell access to EC2/on-prem instances" | Session Manager — no bastion host, no open inbound ports, IAM-controlled |
| "run a command across a fleet of EC2 instances without SSH" | Run Command |
| "patch EC2 instances at scale on a schedule" | Patch Manager |
| "centralized config for CloudWatch Unified Agent across a fleet" | Unified Agent uses SSM Parameter Store for centralized configuration |
| "auto-remediate a non-compliant Config finding" | Config Rules -> SSM Automation Documents |

## When NOT to use (distractor table)

| Looks tempting because... | Why it's actually wrong | Correct service instead |
|---|---|---|
| "Need automatic secret rotation for RDS credentials" | Parameter Store has no built-in rotation workflow | AWS Secrets Manager |
| "Need a bastion host architecture for SSH access" | Session Manager eliminates the need entirely, so keeping a bastion is the wrong (older) pattern | Systems Manager Session Manager |
| "Need >100,000 parameters in one account/region" | Exceeds even the Advanced tier limit | Redesign hierarchy, split across accounts/regions, or use Secrets Manager for a subset |

## Key numbers

| Metric | Value | Notes |
|---|---|---|
| Standard tier max parameters | **10,000** | per account/region |
| Advanced tier max parameters | **100,000** | per account/region |
| Standard tier max value size | **4 KB** | |
| Advanced tier max value size | **8 KB** | |
| Advanced tier cost | **$0.05** per parameter per month | |

## Exam key points

- Parameter Store has no built-in rotation — if the question needs automatic rotation (especially DB credentials), that's Secrets Manager, not Parameter Store
- Session Manager replaces the bastion-host pattern entirely: no open inbound SSH/RDP ports, no bastion to patch, access controlled purely via IAM
- Advanced tier is what unlocks parameter policies (TTL/expiration/notifications) and larger capacity (100,000 parameters, 8 KB values) — Standard tier is free but capped at 10,000 parameters / 4 KB
- Config Rules trigger auto-remediation through SSM Automation Documents, not through Config itself — remember this hand-off when a question chains Config + remediation
- Parameter Store SecureString encryption via KMS is optional, unlike Secrets Manager where encryption is always on

## Real-world use case

An operations team eliminates their EC2 bastion host fleet entirely by switching to Systems Manager Session Manager, giving engineers shell access to instances in private subnets through IAM permissions alone — no open port 22, no SSH key management, and every session automatically logged for audit.
