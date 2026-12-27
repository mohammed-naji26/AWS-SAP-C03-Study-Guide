# Apache Iceberg and Lakehouse

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.5.1

## Key facts

- Lake = object storage raw/curated datasets; warehouse = managed structured analytics; lakehouse adds table semantics on object storage.
- Iceberg supplies table metadata, snapshots, transactional changes and schema/partition evolution for compatible engines.
- Use S3 + Glue Catalog; authorize access using Lake Formation where supported.
- Compact small files and expire snapshots under approved retention; coordinate concurrent writers and compatible engine versions.
- Use compressed Parquet/ORC and partition pruning; avoid uncontrolled raw access and excessive scans.

## Architecture

```mermaid
flowchart LR
 S[Streams and batch] --> R[S3 raw]
 R --> G[Glue or EMR]
 G --> C[Curated Iceberg on S3]
 C --> A[Athena]
 C --> W[Redshift]
 K[Catalog and Lake Formation] -. governs .-> C
```

## Exam decision / common trap

> Need multi-engine analytics over governed ACID tables in S3 → Iceberg lakehouse; verify feature support per engine.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
