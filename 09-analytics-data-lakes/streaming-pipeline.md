# Serverless Streaming and Batch Pipeline

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.1.3, 1.5.2

## Key facts

- Stream producer → Kinesis/MSK → validate/transform consumer → S3 raw/curated → Glue catalog → Athena/Redshift.
- Use Lambda for lightweight events, distributed processing for heavier/complex transformations.
- Partition keys distribute work; monitor lag, retries and DLQs; replay is intentional and needs idempotent sink.
- Data Firehose delivers buffered stream batches to supported destinations; don't confuse with explicit replay-first stream.
- Use data quality checks, schema evolution, encryption, role isolation and cost-aware data layout.

## Exam decision / common trap

> Select streaming for low latency, batch for bounded periodic workloads; neither guarantees correct event-time or duplicate handling.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
