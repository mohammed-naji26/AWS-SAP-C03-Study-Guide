# AWS Step Functions

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.4, 2.5.3, 3.1.2, 5.4.5

## Key facts

- State machines orchestrate Task, Choice, Wait, Map/Parallel, retries, catch and compensation across integrations.
- Standard: durable auditable longer workflows. Express: high-volume/short duration with different execution guarantees and pricing.
- Use callback/task token for supported human approvals/external completion; protect callback paths and expiration.
- Retry/backoff and failure handling do not guarantee idempotent downstream writes; define business operation IDs.
- Orchestrator coordinates work, doesn't replace SQS backlog or EventBridge fan-out.

## Exam decision / common trap

> Multi-step process with retries and approvals → Step Functions; route independent event consumers → EventBridge/SNS.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/step-functions/)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
