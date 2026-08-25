# AWS SAA-C03 Cheatsheet Handbook

Table-only, exam-focused revision handbook generated from the Stéphane Maarek *AWS Certified Solutions Architect Associate* course slides (v48) and the official AWS SAA-C03 Exam Guide. Built for someone who already knows the material but wants to stop losing points on **"which service"** scenario questions and **numeric/limit** questions.

## Start here

| If you're drilling... | Go to |
|---|---|
| "Which service fits this scenario?" | **[scenario-index.md](scenario-index.md)** — 269 scenario→service rows with the tempting wrong answers explained |
| "What's the exact number/limit?" | **[numbers-masterlist.md](numbers-masterlist.md)** — 223 hard numbers, grouped by category, all in one contrastable table |
| "What does every in-scope AWS service do, by category?" | **[service-quick-reference.md](service-quick-reference.md)** — one table per official exam-guide category (Analytics, Compute, Database, Networking, Security, ...), every in-scope service, with Purpose / When & Why / Key Points / Question Hints in one scannable row |
| A specific domain's weight/services/comparisons | The four domain files below |
| A specific service in depth | The service files, linked from every domain file and from every row of the files above |

## The four domains

| # | Domain | Weight | File |
|---|---|---|---|
| 1 | Design Secure Architectures | 30% | [domains/domain-1-secure.md](domains/domain-1-secure.md) |
| 2 | Design Resilient Architectures | 26% | [domains/domain-2-resilient.md](domains/domain-2-resilient.md) |
| 3 | Design High-Performing Architectures | 24% | [domains/domain-3-performing.md](domains/domain-3-performing.md) |
| 4 | Design Cost-Optimized Architectures | 20% | [domains/domain-4-cost.md](domains/domain-4-cost.md) |

## Service deep-dives, by domain folder

Each service lives under its **primary** domain folder but may be relevant to more than one domain (see the "Domain(s)" tag at the top of each file).

### [services/domain-1-secure/](services/domain-1-secure/) — Security, Identity & Networking core

[iam.md](services/domain-1-secure/iam.md) · [sts.md](services/domain-1-secure/sts.md) · [iam-identity-center.md](services/domain-1-secure/iam-identity-center.md) · [organizations.md](services/domain-1-secure/organizations.md) (incl. SCPs + Control Tower) · [cognito.md](services/domain-1-secure/cognito.md) · [directory-service.md](services/domain-1-secure/directory-service.md) · [kms.md](services/domain-1-secure/kms.md) · [cloudhsm.md](services/domain-1-secure/cloudhsm.md) · [acm.md](services/domain-1-secure/acm.md) · [secrets-manager.md](services/domain-1-secure/secrets-manager.md) · [systems-manager.md](services/domain-1-secure/systems-manager.md) · [waf.md](services/domain-1-secure/waf.md) · [shield.md](services/domain-1-secure/shield.md) · [network-firewall.md](services/domain-1-secure/network-firewall.md) · [firewall-manager.md](services/domain-1-secure/firewall-manager.md) · [guardduty.md](services/domain-1-secure/guardduty.md) · [macie.md](services/domain-1-secure/macie.md) · [inspector.md](services/domain-1-secure/inspector.md) · [security-hub.md](services/domain-1-secure/security-hub.md) · [cloudtrail.md](services/domain-1-secure/cloudtrail.md) · [aws-config.md](services/domain-1-secure/aws-config.md) · [governance-extras.md](services/domain-1-secure/governance-extras.md) (Artifact, Audit Manager, Detective) · [vpc.md](services/domain-1-secure/vpc.md) · [ram.md](services/domain-1-secure/ram.md) · [lake-formation.md](services/domain-1-secure/lake-formation.md)

### [services/domain-2-resilient/](services/domain-2-resilient/) — Resilience, decoupling & orchestration

[ec2-auto-scaling.md](services/domain-2-resilient/ec2-auto-scaling.md) · [elb.md](services/domain-2-resilient/elb.md) · [rds.md](services/domain-2-resilient/rds.md) · [aurora.md](services/domain-2-resilient/aurora.md) · [route53.md](services/domain-2-resilient/route53.md) · [sqs.md](services/domain-2-resilient/sqs.md) · [sns.md](services/domain-2-resilient/sns.md) · [eventbridge.md](services/domain-2-resilient/eventbridge.md) · [amazon-mq.md](services/domain-2-resilient/amazon-mq.md) · [step-functions.md](services/domain-2-resilient/step-functions.md) · [api-gateway.md](services/domain-2-resilient/api-gateway.md) · [aws-backup.md](services/domain-2-resilient/aws-backup.md) · [dr-strategies.md](services/domain-2-resilient/dr-strategies.md) · [x-ray.md](services/domain-2-resilient/x-ray.md) · [cloudformation.md](services/domain-2-resilient/cloudformation.md) · [machine-learning-services.md](services/domain-2-resilient/machine-learning-services.md) (SageMaker, Comprehend, Rekognition, Textract, Polly, Transcribe, Translate, Lex, Kendra, Forecast, Fraud Detector)

### [services/domain-3-performing/](services/domain-3-performing/) — Compute, storage, database & analytics performance

**Compute/Containers:** [ec2.md](services/domain-3-performing/ec2.md) · [ebs.md](services/domain-3-performing/ebs.md) · [ecs.md](services/domain-3-performing/ecs.md) · [eks.md](services/domain-3-performing/eks.md) · [fargate.md](services/domain-3-performing/fargate.md) · [ecr.md](services/domain-3-performing/ecr.md) · [lambda.md](services/domain-3-performing/lambda.md) · [elastic-beanstalk.md](services/domain-3-performing/elastic-beanstalk.md)

**Storage/Edge:** [s3.md](services/domain-3-performing/s3.md) · [efs.md](services/domain-3-performing/efs.md) · [fsx.md](services/domain-3-performing/fsx.md) · [cloudfront.md](services/domain-3-performing/cloudfront.md) · [global-accelerator.md](services/domain-3-performing/global-accelerator.md)

**Database:** [dynamodb.md](services/domain-3-performing/dynamodb.md) · [elasticache.md](services/domain-3-performing/elasticache.md) · [documentdb.md](services/domain-3-performing/documentdb.md) · [neptune.md](services/domain-3-performing/neptune.md) · [keyspaces.md](services/domain-3-performing/keyspaces.md) · [qldb.md](services/domain-3-performing/qldb.md)

**Analytics:** [redshift.md](services/domain-3-performing/redshift.md) · [athena.md](services/domain-3-performing/athena.md) · [emr.md](services/domain-3-performing/emr.md) · [glue.md](services/domain-3-performing/glue.md) · [quicksight.md](services/domain-3-performing/quicksight.md) · [msk.md](services/domain-3-performing/msk.md) · [opensearch.md](services/domain-3-performing/opensearch.md) · [kinesis.md](services/domain-3-performing/kinesis.md)

**Networking:** [transit-gateway.md](services/domain-3-performing/transit-gateway.md) · [direct-connect.md](services/domain-3-performing/direct-connect.md) · [site-to-site-vpn.md](services/domain-3-performing/site-to-site-vpn.md) (incl. Client VPN)

**Monitoring:** [cloudwatch.md](services/domain-3-performing/cloudwatch.md)

### [services/domain-4-cost/](services/domain-4-cost/) — Cost optimization & migration

[compute-purchasing-options.md](services/domain-4-cost/compute-purchasing-options.md) · [cost-management-tools.md](services/domain-4-cost/cost-management-tools.md) · [trusted-advisor.md](services/domain-4-cost/trusted-advisor.md) · [compute-optimizer.md](services/domain-4-cost/compute-optimizer.md) · [license-manager.md](services/domain-4-cost/license-manager.md) · [storage-gateway.md](services/domain-4-cost/storage-gateway.md) · [dms.md](services/domain-4-cost/dms.md) · [datasync.md](services/domain-4-cost/datasync.md) · [transfer-family.md](services/domain-4-cost/transfer-family.md) · [snow-family.md](services/domain-4-cost/snow-family.md) · [migration-services-overview.md](services/domain-4-cost/migration-services-overview.md) (App Discovery Service, Application Migration Service, Migration Hub) · [hybrid-edge-compute.md](services/domain-4-cost/hybrid-edge-compute.md) (Outposts, Wavelength, Local Zones) · [data-pipeline.md](services/domain-4-cost/data-pipeline.md) (+ Data Exchange)

**84 service files total** across the four domain folders.

## How this handbook was built

Generated from `AWS Certified Solutions Architect Slides v48.pdf` (Stéphane Maarek) and `AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf`, following the [SKILL.md](../SKILL.md) template. Facts pulled directly from the slides are untagged; anything added from general AWS knowledge is tagged `*(gk)*`; anything pulled from current AWS documentation to fill a gap the slides didn't cover is tagged `*(web)*` — search a service file for these tags before trusting a number you haven't independently verified, especially ones marked adjustable/quota rather than fixed behavior.

### Architecture diagrams

50 architecture diagrams (VPC layouts, request/data flows, DR patterns, service-interaction diagrams) were extracted from the course slides into [assets/](assets/) (one subfolder per domain) and embedded under an **"Architecture Diagrams"** section at the bottom of the relevant service file(s), and in [domains/domain-2-resilient.md](domains/domain-2-resilient.md) / [domains/domain-3-performing.md](domains/domain-3-performing.md) for patterns spanning multiple services. Each image is captioned with its source slide number. These come from paid course material — kept here only because this repo is private; do not make this repo public without stripping `assets/` first.

## Coverage Gap Analysis

Cross-checked against [`references/service-domain-checklist.md`](../references/service-domain-checklist.md), the commonly-tested-service checklist for SAA-C03.

### Well covered

**Every service and concept named in the checklist has a corresponding file in this handbook** — Identity & Access, Data protection, Network security, Monitoring/audit (Domain 1); Compute/storage/decoupling resilience, DR strategies, networking resilience (Domain 2); Compute/storage/database/networking/monitoring performance (Domain 3); and all four Domain 4 cost categories. Nothing on the checklist was skipped.

### Partially covered / thin in the source slides

These files exist and are complete per the template, but the *assigned slide range* for that service was thin or silent, so more of the file leans on `*(gk)*`/`*(web)*` than slide text. Worth a second look against the video/whitepapers if you want the deepest slide-sourced version:

- **AWS Backup** — not mentioned at all in the "S3/Storage Extras" slide range; entire file built from general knowledge.
- **X-Ray, STS, Cognito, Security Hub, Network Firewall, RAM, AWS Artifact/Audit Manager/Detective** — thin or absent in the "Monitoring/Advanced Identity/Security" slide range; built mostly from exam-guide task wording + general knowledge.
- **QLDB, AWS Data Pipeline, AWS Data Exchange** — only named as database/analytics types, no depth in the slides.
- **AWS Client VPN, AWS Transfer Family, current Snow Family capacities, AWS Compute Optimizer, AWS License Manager, AWS Budgets/CUR/tagging, RI/Savings Plans/Spot specifics, AWS Outposts (1 slide)/Wavelength/Local Zones (0 slides)** — this course edition has no dedicated section for these; filled from general knowledge, with a few numbers (Snow Family capacities, DataSync limits, Transfer Family protocols) verified against current AWS docs and tagged `*(web)*`.

### Not covered — deliberately excluded as low-yield

Not in the checklist and not in the slides, so no file was created (per the skill's instruction not to pad with rarely-tested services). These *are* in-scope per the official exam guide's appendix but are low-frequency on the actual exam — flag any of these if you want them added:

Amazon AppFlow, AWS AppSync, AWS Amplify, Amazon Pinpoint, AWS Device Farm, Amazon Managed Grafana, Amazon Managed Service for Prometheus, AWS Proton, AWS Service Catalog, AWS Well-Architected Tool (the Well-Architected Framework's 6 pillars are noted in passing in [dr-strategies.md](services/domain-2-resilient/dr-strategies.md)'s neighborhood but have no dedicated file), AWS Health Dashboard, Amazon Elastic Transcoder, Amazon Kinesis Video Streams, AWS License Manager cross-checks beyond the basics.

**Recommendation:** none of these are worth a full deep-dive file unless you've specifically missed a practice question on one — they're long-tail exam content. If you do hit one in practice questions, tell me the scenario and I'll add a targeted file plus scenario-index/numbers-masterlist rows the same way the rest of this handbook was built.

## Numbers to re-verify before exam day

Every number tagged `*(web)*` was correct as of when this handbook was generated, but AWS revises quotas/limits/pricing over time. Before your exam, skim [numbers-masterlist.md](numbers-masterlist.md) for `*(web)*` tags and spot-check the ones in your weak areas against the current AWS documentation.
