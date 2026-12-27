# Compute, Storage, Network and AI Cost Patterns

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 3.1.2, 3.2.1, 3.2.2, 3.2.3, 3.2.4, 3.4.1, 3.4.5

## Key facts

- Stable baseline commitment; interruptible Spot; variable demand On-Demand/serverless; stop idle nonprod and rightsize.
- Gateway endpoint for S3/DynamoDB can avoid NAT processing; compare interface endpoint hours/GB, TGW fees and inter-AZ paths.
- Cache with CloudFront and correct keys/TTLs; use Origin Shield if measured benefit justifies cost.
- Choose S3/EFS tiers by access, retrieval/retention and availability; EBS gp3 performance vs capacity; remove orphaned resources safely.
- DynamoDB capacity mode, Aurora I/O pricing/ACUs, relational commitments, required backups/replication.
- AI model tier/token/cache/batch; telemetry retention, sampling and cardinality without removing required audit evidence.

## Exam decision / common trap

> Optimize complete TCO and unit business cost, not single unit prices; preserve security and RTO/RPO.

## AWS references

- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
