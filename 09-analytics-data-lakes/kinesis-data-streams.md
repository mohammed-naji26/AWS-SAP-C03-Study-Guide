# Amazon Kinesis Data Streams

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.1, 1.1.3, 1.5.2

## Key facts

- Ingest partitioned event streams with replayable retention; ordering within shard according to partition key.
- Choose on-demand/provisioned mode based on throughput; hot keys concentrate load.
- Multiple consumer applications can process stream; monitor iterator age/lag, throughput and retries.
- Lambda or other supported stream processing consumers; checkpoint progress and idempotent sinks.
- Distinguish delivery service (Firehose) with buffered destination delivery from stream with explicit consumers/retention.

## Exam decision / common trap

> Replay and partitioned event stream → Kinesis. Task queue where a worker removes message after completion → SQS.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
