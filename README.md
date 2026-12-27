# AWS Certified Solutions Architect – Professional (SAP-C03) Cheat Sheets

A service-by-service study repository for the updated AWS Solutions Architect Professional examination. **Cheat-sheet edition 2.0 — updated December 27, 2026.**

Concise Markdown notes, architecture decisions, comparison tables, original Mermaid diagrams and exam traps. Designed for rapid review and architectural reasoning, not as a substitute for hands-on labs or the full AWS documentation.

## Exam overview

SAP-C03 is the successor to SAP-C02. The official exam guide defines five scored domains:

| Domain | Weight |
|---|---:|
| Architecture design and implementation built for the cloud | 25% |
| Security, compliance and governance | 25% |
| Cost-optimized architecture design | 15% |
| Resilience, migration and business continuity | 15% |
| Operational excellence and automation | 20% |

## Contents

**138 cheat sheets · 105 official listed services/features · 115 mapped skills · 21 examination tasks**

| Section | Cheat sheets |
|---|---:|
| [01 · AWS Foundations and Architecture](01-foundations/README.md) | 3 |
| [02 · Accounts, Organizations and Governance](02-accounts-governance/README.md) | 4 |
| [03 · Identity, Federation and Authorization](03-identity-access/README.md) | 10 |
| [04 · Advanced Networking and Hybrid Cloud](04-networking-hybrid/README.md) | 17 |
| [05 · Compute, Containers and Serverless](05-compute-containers/README.md) | 11 |
| [06 · Storage and Backup](06-storage/README.md) | 6 |
| [07 · Databases and Caching](07-databases-cache/README.md) | 10 |
| [08 · Application Integration and Messaging](08-application-integration/README.md) | 7 |
| [09 · Data Analytics and Lakehouses](09-analytics-data-lakes/README.md) | 13 |
| [10 · AI, ML, Generative AI and Agents](10-ai-ml/README.md) | 6 |
| [11 · Security, Encryption and Compliance](11-security-compliance/README.md) | 13 |
| [12 · Monitoring, Operations and Automation](12-monitoring-operations/README.md) | 8 |
| [13 · FinOps and Cost Optimization](13-finops/README.md) | 8 |
| [14 · Migration and Hybrid Integration](14-migration-hybrid/README.md) | 9 |
| [15 · Disaster Recovery and Resilience](15-resilience-dr/README.md) | 6 |
| [16 · Infrastructure as Code and DevSecOps](16-iac-devsecops/README.md) | 7 |

## Exam reference

- [SAP-C03 scope — official service index](17-reference/service-index.md)
- [Full task/skill coverage map](17-reference/skill-coverage-map.md)
- [What changed from SAP-C02?](17-reference/exam-change-log.md)
- [Architecture decision review](17-reference/architecture-decision-review.md)
- [Integrated practice scenarios](17-reference/practice-scenarios.md)
- [Manual GitHub upload instructions](17-reference/github-upload.md)

## SAP-C03 additions emphasized

- [Bedrock and GenAI](10-ai-ml/bedrock.md), [AgentCore](10-ai-ml/bedrock-agentcore.md), [RAG](10-ai-ml/bedrock-knowledge-bases.md), [responsible AI](10-ai-ml/bedrock-guardrails.md)
- [Durable Lambda functions](05-compute-containers/lambda-durable-functions.md), [VPC Lattice](04-networking-hybrid/vpc-lattice.md), [EKS workload identity](05-compute-containers/eks.md), [SaaS tenant isolation](03-identity-access/tenant-isolation.md)
- [Post-quantum cryptography](11-security-compliance/post-quantum.md), [RCP/SCP governance](02-accounts-governance/organizations.md), [Lakehouse and Apache Iceberg](09-analytics-data-lakes/iceberg-lakehouse.md)
- [Application Recovery Controller](15-resilience-dr/application-recovery-controller.md), [FIS](15-resilience-dr/fault-injection-service.md), [Resilience Hub](15-resilience-dr/resilience-hub.md), [immutable backups](15-resilience-dr/immutable-backups.md)
- [AI evaluation/cost](10-ai-ml/ai-evaluation-cost.md), [DevSecOps](16-iac-devsecops/policy-as-code.md), [SLOs and user monitoring](12-monitoring-operations/user-experience-slos.md)

## Study method

Read one service sheet at a time; distinguish how services work, when to select them, and what they do not do. Use the skill map to identify gaps. For implementation limits, prices, availability, and security configuration, consult the official documentation linked in the individual sheets before deploying resources.

## Official sources and provenance

- [SAP-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [Official SAP-C02 and SAP-C03 comparison](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html)
- [AWS in-scope and out-of-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Documentation](https://docs.aws.amazon.com/)

These are independent, original study notes, inspired by the navigable service-based layout of a legacy SAP-C02 notes repository; no third-party screenshots or diagrams are copied. AWS service names and marks belong to their respective owners. Not affiliated with or endorsed by AWS. The official exam guide is non-exhaustive and may change.
