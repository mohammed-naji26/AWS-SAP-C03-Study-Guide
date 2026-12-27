# Amazon RDS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.5.3, 1.5.4, 3.4.3, 4.1.4

## Key facts

- Managed relational database engines; choose based on compatibility, licensing, performance and operational requirements.
- Traditional Multi-AZ instance standby supports failover, not reads; supported Multi-AZ clusters differ and have readable instances.
- Read replicas scale reads asynchronously; supported promotion can support recovery but lag matters.
- Automated backups/PITR and manual snapshots restore new resources; connection endpoints must be updated.
- RDS Proxy pools supported DB connections, especially bursty serverless; private subnets, SG, TLS, KMS, credentials.
- Reserved DB options/eligible commitments and rightsize CPU/storage/I/O; monitor connections, replication lag and load.

## Exam decision / common trap

> HA standby ≠ read scale. For minimal code changes choose compatible RDS; for distributed compatible clusters evaluate Aurora.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
