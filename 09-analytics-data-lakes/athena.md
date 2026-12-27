# Amazon Athena

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service**

## Key facts

- Serverless SQL queries over supported data sources, especially S3 cataloged tables.
- Cost often related to scanned data: use compressed columnar formats, partition pruning, right-sized files and workgroups.
- Glue Data Catalog holds schema/locations, not data; Lake Formation governs supported access permissions.
- Store query results in governed location; control workgroup costs, encryption and identity.
- Use compatible Iceberg tables for transactional table operations and evolution; support varies by engine.

## Exam decision / common trap

> Ad hoc SQL directly on S3 → Athena. Repeated structured enterprise warehouse workloads → Redshift where justified.

## AWS references

- [Official in-scope service list](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
