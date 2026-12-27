# Amazon MQ

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.3.3

## Key facts

- Managed traditional message brokers for supported engines (ActiveMQ/RabbitMQ); preserve compatible protocol/client semantics.
- Useful for migrating JMS/AMQP-oriented applications with minimal changes.
- Choose broker topology, multi-AZ HA, private connectivity, credentials/TLS; assess throughput/queue durability.
- Manage clients' reconnection and message acknowledgments; broker compatibility constraints differ from SQS API.

## Exam decision / common trap

> Existing broker protocols and little rewrite → MQ; new massively elastic AWS-native work queue → SQS.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
