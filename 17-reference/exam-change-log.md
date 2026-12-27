# SAP-C02 to SAP-C03: Revision and Exam Change Log

**Cheat-sheet edition:** 2.0 • December 27, 2026  
**Source of exam scope:** official AWS SAP-C03 exam guide and comparison.

## Why this edition is different

The supplied 2025 notes were titled SAP-C02 and followed a service/topic-based structure. This edition retains the legacy service-by-service Markdown teaching format while mapping the material to the five SAP-C03 domains and 21 tasks. Use the [skill map](skill-coverage-map.md) to open the relevant cheat sheets. It has been independently written rather than reproducing the supplied third-party course text or images.

| SAP-C02 | Weight | SAP-C03 | Weight |
|---|---:|---|---:|
| Organizational complexity | 26% | Cloud-built architecture and implementation | 25% |
| New solution design | 29% | Security, compliance and governance | 25% |
| Existing solution improvement | 25% | Cost-optimized design | 15% |
| Migration and modernization | 20% | Resilience, migration and continuity | 15% |
| — | — | Operational excellence and automation | 20% |

The new exam is not simply the previous exam with an extra Bedrock chapter. Major concepts have moved between domains, and AWS has consolidated multiple older skills into broader architecture tasks.

## New or expanded areas

| Exam change | Study location |
|---|---|
| AI and ML service integration, Bedrock, AgentCore, RAG and SageMaker AI inference | 1.2 |
| Serverless data pipelines and durable workflows | 1.1 |
| Cross-service microservice networking (VPC Lattice, ECS Service Connect), ECR image scanning, ingress and real-time WebSockets | 1.1 |
| Tenant isolation and workload identity | 1.1, 2.1 |
| Hybrid compute including Outposts and ECS/EKS Anywhere | 1.3 |
| IPv6 dual-stack design and migration | 1.4 |
| Lakehouse, Iceberg, streaming/batch analytics, Lake Formation and Clean Rooms | 1.5 |
| EKS Pod Identity, Cognito application identity and IAM Roles Anywhere | 2.1 |
| ML-DSA / ML-KEM and post-quantum cryptographic migration | 2.2 |
| RCP and central security governance, including AI logging | 2.3 |
| Residency, risk modeling and compliance evidence | 2.4 |
| Guardrails, agent access and human approval | 2.5 |
| AI model tiering, batching, caching, inference routing and token cost allocation | 3.1–3.3 |
| Cost-aware observability | 3.4 |
| Container multi-cluster DR | 4.2 |
| Resilience Hub, ARC, FIS, ransomware-resistant backups, controlled DR tests | 4.2–4.3 |
| CDK/Hooks, DevSecOps scans/signing, cross-account deployments and AI evaluation | 5.1–5.2 |
| Container and AI monitoring, Synthetics, RUM, SLOs | 5.3 |
| Automated runbooks, controlled remediation and failure containment | 5.4 |

## Topics retained from the attached notes

| Legacy chapter grouping | Updated notes |
|---|---|
| 01 Accounts; 02 Identity | 2.1, 2.3, 3.3 |
| 03 Networking and hybrid | 1.3, 1.4, 3.2 |
| 04 Storage | 1.5, 3.4, 4.3 |
| 05 Compute/scaling/load balancing | 1.1, 1.4, 3.1, 5.4 |
| 06 Monitoring/logging/cost | 2.3, 3.1–3.4, 5.3 |
| 07 Databases; 08 Data analytics | 1.5, 3.4, 4.1 |
| 09 App services/containers/serverless | 1.1, 1.2, 5.2 |
| 10 Caching/delivery/edge | 1.1, 1.4, 1.5, 3.2 |
| 11 Migrations and extensions | 1.3, 4.1 |
| 12 Security and configuration | 2.1–2.5, 1.4 |
| 13 Disaster recovery | 4.2–4.3 |
| 14 IaC; 15 deployment/management | 5.1–5.4 |
| 16 Miscellaneous AI/media/device products | 1.2 and 2.5 for current architecture-focused AI scope; non-blueprint material de-emphasized |

## Removed/deprioritized content

AWS's comparison identifies a small number of older explicit concepts omitted from the new task text, including application upgrade path, delegating to AWS and migration-tool security. These can still be implicit in architecture skills. Do not infer that every item no longer named is prohibited by the exam. AWS describes the service lists as non-exhaustive and subject to change.

The supplied repo contains several older or peripheral topics such as Mechanical Turk, Device Farm, media transcoding, OpsWorks, QLDB, individual pre-genAI AI services, and older Snow-family coverage. This edition does not allocate separate chapters to them. Device Farm and Elemental MediaConvert are explicitly out of scope in the published SAP-C03 list. Legacy services not explicitly listed should not be described as definitively out of scope solely because absent; use official scope and current service availability. Prioritize architecture decisions rather than memorizing an ever-expanding catalog.

## Official references

- AWS (2026, September), [Certification updates from AWS Training and Certification: September 2026](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/).
- AWS (2026, October 27), [Register now: Updated Developer Associate and Solutions Architect Professional exams](https://aws.amazon.com/blogs/training-and-certification/register-now-updated-developer-associate-and-solutions-architect-professional-exams/).
- AWS (2026), [Comparison of SAP-C02 and SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html).
- AWS (2026), [In-scope and out-of-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html).
