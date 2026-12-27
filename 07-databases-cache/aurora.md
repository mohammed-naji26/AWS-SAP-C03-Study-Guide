# Amazon Aurora

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.5.3, 1.5.4, 3.2.3, 3.4.3, 4.2.4

## Key facts

- MySQL/PostgreSQL-compatible relational cluster; distributed storage replicated across AZs, separate compute.
- Writer/cluster endpoint for writes; reader endpoint distributes connections among readers; custom/instance endpoints where applicable.
- Aurora replicas provide read capacity and eligible failover targets; promotion tier and capacity affect recovery.
- Aurora Global Database supports cross-Region secondary/replication; plan failover, version support and traffic.
- Serverless v2 scales ACUs within supported configured limits; compare minimum capacity/auto-pause availability and stable compute.
- I/O-Optimized may reduce total cost with high I/O charges; compare actual billing and storage/compute.

## Exam decision / common trap

> Reader endpoint balances connections, not individual queries. Regional replication for disaster recovery; use backups for logical recovery.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
