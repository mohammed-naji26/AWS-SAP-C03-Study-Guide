# Amazon SQS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.1

## Key facts

- Standard queue offers at-least-once delivery and best-effort ordering; duplicate processing possible.
- FIFO preserves order within message group and deduplicates within supported window; durable idempotency still needed.
- Visibility timeout hides inflight messages; delete after success; extend for longer tasks.
- DLQ/redrive handles repeated failures; alarm on queue age/backlog and DLQ depth.
- Long polling reduces empty receives; autoscale workers with backlog per capacity; batch consumers carefully.

## Exam decision / common trap

> SQS distributes work among consumers; to deliver same event to every independent subscriber use fan-out (SNS/EventBridge → queues).

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
