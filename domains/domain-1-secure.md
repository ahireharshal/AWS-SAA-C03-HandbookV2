# Domain 1: Design Secure Architectures (30%)

Highest-weighted domain. Covers identity/access, data protection, network security, monitoring/audit, and edge/app security. See [scenario-index.md](../scenario-index.md) for the full scenario→service lookup and [numbers-masterlist.md](../numbers-masterlist.md) for every hard number.

## Services in this domain

| Service | Purpose | When to use | Full details |
|---|---|---|---|
| **AWS IAM** | Global identity and access management: users, groups, roles, policies | Managing who/what can access AWS resources; least-privilege access; MFA; roles for services; cross-account access | [link](../services/domain-1-secure/iam.md) |
| **Amazon API Gateway** | Managed REST/HTTP/WebSocket API front door | Expose Lambda/HTTP/AWS services as APIs with auth, throttling, caching | [link](../services/domain-2-resilient/api-gateway.md) |
| **AWS Lake Formation** | Data lake governance | Centralized fine-grained (row/column) permissions across a data lake | [link](../services/domain-1-secure/lake-formation.md) |
| **AWS CloudTrail** | API call history/audit | Who did what, when, across the account | [link](../services/domain-1-secure/cloudtrail.md) |
| **AWS Config** | Resource config + compliance history | Is this resource compliant, how did it change | [link](../services/domain-1-secure/aws-config.md) |
| **AWS Organizations** | Multi-account management, SCPs, Control Tower | Consolidated billing, org-wide guardrails | [link](../services/domain-1-secure/organizations.md) |
| **AWS IAM Identity Center** | Workforce SSO | One login across accounts + SaaS apps | [link](../services/domain-1-secure/iam-identity-center.md) |
| **AWS STS** | Temporary credentials | Cross-account roles, federation | [link](../services/domain-1-secure/sts.md) |
| **Amazon Cognito** | Customer identity | App user sign-in + temp AWS creds | [link](../services/domain-1-secure/cognito.md) |
| **AWS Directory Service** | Managed AD options | Integrate/host Active Directory in AWS | [link](../services/domain-1-secure/directory-service.md) |
| **AWS KMS** | Managed encryption keys | Default encryption for AWS services | [link](../services/domain-1-secure/kms.md) |
| **AWS CloudHSM** | Dedicated HSM | Single-tenant, customer-controlled keys | [link](../services/domain-1-secure/cloudhsm.md) |
| **AWS Certificate Manager** | TLS certificates | Free auto-renewing HTTPS certs | [link](../services/domain-1-secure/acm.md) |
| **AWS Secrets Manager** | Secret storage + rotation | DB credentials with auto-rotation | [link](../services/domain-1-secure/secrets-manager.md) |
| **AWS Systems Manager** | Ops management suite | Parameter Store, Session Manager, patching | [link](../services/domain-1-secure/systems-manager.md) |
| **AWS WAF** | L7 web firewall | Block SQLi/XSS, rate-limit on ALB/CloudFront/API GW | [link](../services/domain-1-secure/waf.md) |
| **AWS Shield** | DDoS protection | L3/4 (Standard) and L7-assisted (Advanced) | [link](../services/domain-1-secure/shield.md) |
| **Amazon GuardDuty** | Threat detection | ML-based anomaly detection across logs | [link](../services/domain-1-secure/guardduty.md) |
| **Amazon Macie** | Sensitive data discovery | Find PII in S3 | [link](../services/domain-1-secure/macie.md) |
| **Amazon Inspector** | Vulnerability scanning | CVEs on EC2/ECR/Lambda | [link](../services/domain-1-secure/inspector.md) |
| **AWS Security Hub** | Findings aggregation | Central security/compliance dashboard | [link](../services/domain-1-secure/security-hub.md) |
| **AWS Firewall Manager** | Central firewall policy | Org-wide WAF/Shield/SG/Network Firewall rules | [link](../services/domain-1-secure/firewall-manager.md) |
| **AWS Network Firewall** | VPC-level stateful firewall | All-protocol filtering at VPC level | [link](../services/domain-1-secure/network-firewall.md) |
| **AWS Artifact / Audit Manager / Detective** | Compliance reports, audit evidence, incident investigation | Get AWS reports, build audit evidence, investigate findings | [link](../services/domain-1-secure/governance-extras.md) |
| **AWS RAM** | Cross-account resource sharing | Share subnets/TGW/rules without duplication | [link](../services/domain-1-secure/ram.md) |
| **Amazon VPC** | Isolated virtual network: subnets, routing, gateways, SG/NACL, endpoints | Any workload needing network isolation, private/public subnet separation | [link](../services/domain-1-secure/vpc.md) |

## Commonly Confused Services

### Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Instance/ENI level | Subnet level |
| State | Stateful (return traffic auto-allowed) | Stateless (must allow both directions) |
| Rules | Allow only | Allow **and** Deny |
| Evaluation | All rules evaluated together | Rules evaluated in order (lowest number first) |
| Full details | [vpc.md](../services/domain-1-secure/vpc.md) | [vpc.md](../services/domain-1-secure/vpc.md) |

> **Decision Rule:** If the question needs to explicitly *deny* a specific IP/CIDR, prefer NACL because Security Groups only support allow rules.

### KMS vs CloudHSM

| Service | Best for | Cost driver | Key limitation |
|---|---|---|---|
| [AWS KMS](../services/domain-1-secure/kms.md) | Default encryption for any AWS-integrated service | $1/mo per CMK + per-API-call | Multi-tenant, AWS manages the software layer |
| [AWS CloudHSM](../services/domain-1-secure/cloudhsm.md) | Dedicated, single-tenant, FIPS 140-2 Level 3 hardware | Per-HSM-hour, more expensive | You manage the appliance; no free tier |

> **Decision Rule:** If the question says "encryption" with no further qualifier, default to KMS. Only pick CloudHSM when the scenario explicitly demands dedicated/single-tenant hardware or a compliance mandate KMS can't satisfy.

### Secrets Manager vs Systems Manager Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---|---|---|
| Auto-rotation | Yes (native Lambda rotation, built-in RDS support) | No |
| Cost | Per secret/month | Standard tier free; Advanced tier $0.05/parameter/month |
| Cross-region replication | Yes (Multi-Region Secrets) | No |
| Full details | [secrets-manager.md](../services/domain-1-secure/secrets-manager.md) | [systems-manager.md](../services/domain-1-secure/systems-manager.md) |

> **Decision Rule:** If the scenario needs automatic rotation (esp. of database credentials), use Secrets Manager. If it's cheap hierarchical config/plaintext storage with no rotation need, use Parameter Store.

### WAF vs Shield vs Network Firewall vs Firewall Manager

| Service | Layer | Protects against | Scope |
|---|---|---|---|
| [AWS WAF](../services/domain-1-secure/waf.md) | L7 (HTTP/S) | SQLi, XSS, bad bots, rate-based rules | ALB, CloudFront, API Gateway, AppSync |
| [AWS Shield](../services/domain-1-secure/shield.md) | L3/L4 (Standard), L3-L7 assisted (Advanced) | Volumetric/protocol DDoS (SYN floods, UDP reflection) | Automatic on all AWS customers (Standard) |
| [AWS Network Firewall](../services/domain-1-secure/network-firewall.md) | L3-L7, all protocols | General stateful traffic filtering, domain filtering | VPC-wide |
| [AWS Firewall Manager](../services/domain-1-secure/firewall-manager.md) | Management layer over the above | Consistent policy across many accounts | Organization-wide |

> **Decision Rule:** HTTP-specific application exploit → WAF. Volumetric network-layer flood → Shield. Non-HTTP/general protocol filtering at the VPC level → Network Firewall. Centrally managing all three across many accounts → Firewall Manager.

### GuardDuty vs Macie vs Inspector vs Security Hub

| Service | Signal type | Full details |
|---|---|---|
| [Amazon GuardDuty](../services/domain-1-secure/guardduty.md) | Behavioral threat detection (CloudTrail, VPC Flow Logs, DNS logs) | [link](../services/domain-1-secure/guardduty.md) |
| [Amazon Macie](../services/domain-1-secure/macie.md) | Sensitive data (PII) discovery in S3 | [link](../services/domain-1-secure/macie.md) |
| [Amazon Inspector](../services/domain-1-secure/inspector.md) | Vulnerability/CVE scanning for EC2, ECR, Lambda | [link](../services/domain-1-secure/inspector.md) |
| [AWS Security Hub](../services/domain-1-secure/security-hub.md) | Aggregates findings from all of the above + compliance standards | [link](../services/domain-1-secure/security-hub.md) |

> **Decision Rule:** Match the signal type in the question to the purpose-built service — don't pick GuardDuty for vulnerability scanning or Inspector for PII discovery. If the question wants one dashboard for everything, that's Security Hub.

### IAM Identity Center vs Cognito vs STS

| Service | Audience | Full details |
|---|---|---|
| [AWS IAM Identity Center](../services/domain-1-secure/iam-identity-center.md) | Workforce SSO to AWS accounts + SaaS apps | [link](../services/domain-1-secure/iam-identity-center.md) |
| [Amazon Cognito](../services/domain-1-secure/cognito.md) | Customer-facing app users (mobile/web sign-up/sign-in) | [link](../services/domain-1-secure/cognito.md) |
| [AWS STS](../services/domain-1-secure/sts.md) | The underlying temporary-credential mechanism both rely on | [link](../services/domain-1-secure/sts.md) |

> **Decision Rule:** Employees logging into AWS consoles/SaaS → Identity Center. External app end-users → Cognito. Either way, the actual temporary credentials are issued via STS under the hood.

## Coverage gaps

See [../README.md](../README.md#coverage-gap-analysis) for the full cross-check against the SAA-C03 service checklist.
