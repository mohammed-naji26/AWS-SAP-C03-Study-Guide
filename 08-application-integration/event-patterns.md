# Messaging, Workflows and Idempotency

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.1.1, 4.1.5, 5.4.2

## Key facts

- Queue buffers independent jobs; topic broadcasts; event bus routes on content; stream retains/replays partitioned events.
- SQS visibility timeout and DLQ; FIFO ordering per message group. Kinesis/MSK order per shard/partition.
- Idempotency: conditional persistent operation ID, transaction or deduplication at business-effect boundary.
- Saga coordinates compensating operations across independent services; transactional outbox coordinates state change and event publishing.
- Bound retries, exponential backoff and jitter; poison messages should not block unrelated work.

## Quick comparison

| Pattern | AWS option |
|---|---|
| Competing workers | SQS |
| Fan-out notifications | SNS |
| Rule-based event routing | EventBridge |
| Replayable partitioned stream | Kinesis/MSK |
| Durable process orchestration | Step Functions / durable Lambda |

## Architecture

```mermaid
flowchart LR
 P[Producer] --> E[EventBridge or SNS]
 E --> Q1[SQS fulfilment]
 E --> Q2[SQS billing]
 Q1 --> W1[Workers]
 Q2 --> W2[Workers]
 Q2 -. failed processing .-> D[DLQ]
```

## Exam decision / common trap

> Exactly-once broker delivery claims don't imply exactly-once external side effects. Validate business correctness under retries.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
