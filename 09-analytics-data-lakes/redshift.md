# Amazon Redshift

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.5.3

## Key facts

- Columnar analytical warehouse for heavy SQL/aggregation; provisioned and Serverless deployment models.
- Distribution/sort strategy, data layout, workload management and query tuning affect performance.
- Redshift Spectrum queries supported external S3 datasets using catalog; data sharing exposes governed data without unmanaged copies.
- Use snapshots/recovery plans, encryption and scoped access; assess cross-account/Region sharing costs.
- Keep OLTP in appropriate operational DB, move analytical workloads to warehouse.

## Exam decision / common trap

> Large repeated BI warehouse queries → Redshift. Ad hoc serverless S3 analysis with limited administration → Athena.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
