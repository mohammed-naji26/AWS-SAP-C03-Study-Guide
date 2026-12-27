# Integrated Practice Scenarios

Original practice exercises; not real AWS exam questions. Try the design before comparing the explanation.

## 1. Retail events and order consistency

Retail applications receive order requests, and fulfilment, inventory and customer notifications must each respond independently. Inventory operations must not decrement stock twice even when workers retry.

**Design:** EventBridge or SNS fan-out with independent SQS queues; choose FIFO where ordering by order key matters; idempotency keys and conditional writes/transactions ensure business correctness. Configure visibility timeout, DLQs and alarms. A saga can compensate if a downstream reservation fails. Avoid one shared queue for all subscribers. **Alignment:** 1.1, 5.4.

## 2. AI knowledge platform with regulated information

A company has multiple departments and wants a central generative assistant that reads only approved department policy documents. Some requests can trigger financial actions but require approval.

**Design:** Authenticate via enterprise workforce identity; authorize tenant/department at retrieval; ingest curated sources in encrypted S3, Bedrock Knowledge Bases and compatible vector index; invoke approved Bedrock model; apply Guardrails and output validation. AgentCore exposes scoped tools with distinct execution identities. Step Functions records and waits for explicit approval before permitting a restricted write API. Monitor token cost, quality, safety and invocation logs according to privacy and residency policy. **Alignment:** 1.2, 2.1, 2.5, 3.1, 5.3.

## 3. Hybrid engineering network

Engineering sites require private access to dozens of workload VPCs, resilient connectivity, bidirectional DNS and centralized traffic inspection.

**Design:** redundant DX paths plus backup VPN; DX gateway and Transit Gateway route segmentation; dedicated network account; Route 53 Resolver inbound/outbound endpoint rules; inspection VPC using Network Firewall or GWLB appliances with symmetric routing; RAM for shared networking resources; use PrivateLink for service-only exposure. **Alignment:** 1.3, 1.4, 2.3, 3.2.

## 4. Governed healthcare data platform

A data producer ingests streaming events and shares curated analytics with approved internal accounts and external partners without exposing unapproved raw rows.

**Design:** Kinesis/MSK ingestion, S3 raw/curated zones, Glue/EMR and Iceberg tables, Glue Data Catalog and Lake Formation permissions. Use Athena/Redshift for authorized analytics; Clean Rooms for constrained partner collaboration. Secure KMS keys, access logs and residency, track query costs, minimize shared raw copies. **Alignment:** 1.5, 2.4, 3.3.

## 5. Ransomware-resistant business continuity

Critical EC2 and database workloads need tested recovery within business objectives, independent backup administration and no easy destructive access from the workload account.

**Design:** AWS Backup organization policies and isolated vaults with eligible Vault Lock, appropriate cross-account/Region copies and restrictive KMS access. Use service-native database replication where needed, tested DR runbooks for promotion and ARC/Route 53/Accelerator traffic shift. Assess using Resilience Hub and conduct bounded FIS experiments; record observed RTO/RPO. **Alignment:** 4.2, 4.3, 2.2.

## 6. Safe container delivery

A team must build once, promote to multiple accounts, prove image integrity, detect vulnerabilities and roll back when the customer experience degrades.

**Design:** CodePipeline and CodeBuild in tooling account; scan using ECR/Inspector, sign and pin digest; artifact policies/KMS and per-account deployment roles; staging/approval gates; ECS blue/green or appropriate deployment strategies with CloudWatch alarms. Monitor traces, real users and synthetic journeys. Use FIS carefully for resilience testing. **Alignment:** 5.1, 5.2, 5.3, 4.3.

## 7. Cost-focused storage redesign

A service writes millions of logs and serves recent content frequently but only needs months of older logs for audits.

**Design:** structured log categories, justified retention and filtered operational metrics; archive permitted log records to S3 with lifecycle and required retention protection; avoid excessive high-cardinality metrics; select intelligent tiering/Glacier classes according to access and restore requirements. Use cost allocation tags, detailed billing and anomaly alerts. **Alignment:** 3.3, 3.4, 5.3.
