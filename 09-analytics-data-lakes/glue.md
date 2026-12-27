# AWS Glue

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.3, 1.5.1, 1.5.7

## Key facts

- Glue Data Catalog stores schemas, tables, partitions, metadata and locations; actual data remains at source.
- Crawlers discover metadata; manage schema evolution and partition layout.
- Managed ETL jobs transform data, including supported Spark workloads; job bookmarks as appropriate to incremental processing.
- Catalog shared by Athena, EMR, Lake Formation and supported analytics services.
- Apply least-privilege execution jobs, private connectivity and encrypted S3; monitor failures, job duration and data quality.

## Exam decision / common trap

> Glue catalog ≠ data store. Glue ETL for managed transforms; EMR for broader distributed processing control.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
