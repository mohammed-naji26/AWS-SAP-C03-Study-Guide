# Amazon SNS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.1, 1.1.5, 5.3.4

## Key facts

- Publish/subscribe: topic fans notifications out to subscriptions with supported protocols/destinations.
- Topic filters route messages based on attributes/body where supported; use SNS-to-SQS fan-out for independent durable consumer queues.
- Standard/FIFO behavior and supported subscriber types differ; FIFO order depends on message group.
- Topic policies and IAM authorize publishers/subscribers; configure encryption and delivery failure handling.

## Exam decision / common trap

> SNS notification and fan-out; SQS backlog/processing; EventBridge content-driven event routing.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
