# Lambda Durable Functions

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.1.4

## Key facts

- Durable execution SDK records checkpoints for steps and supports suspending execution at durable waits.
- On resume or interruption replay skips completed checkpointed work; write deterministic control flow and guard external side effects.
- Suitable for code-centric multi-step processes requiring durable waits/resumability; evaluate language support and limits.
- Retries/compensation and idempotency still required for external side effects.
- Compare Step Functions visual/service orchestration, explicit states and integrations versus code-oriented durable execution.

## Exam decision / common trap

> Not simply increasing standard Lambda timeout. Durable wait persists progress rather than holding active execution open.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
