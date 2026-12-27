# AWS Lambda

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.3, 1.1.9, 3.1.2, 5.2.5, 5.4.3

## Key facts

- Event-triggered compute; execution environment reused but local data not guaranteed durable.
- Synchronous, asynchronous and event source mapping invocation differ in retry, failures and scaling.
- Reserved concurrency reserves and caps concurrency; provisioned concurrency pre-initializes environments for startup latency.
- Event source mappings process SQS/Kinesis/etc. with batches; handle partial failures and idempotency.
- Use VPC configuration/endpoints/NAT when required; execution role governs service API calls.
- Tune memory, timeout and concurrency; protect databases with connection pooling, queues or RDS Proxy.

## Exam decision / common trap

> Short event work → Lambda. Long-lived/container host needs → ECS/EKS/EC2. Use durable workflows instead of sleeping normal execution.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
