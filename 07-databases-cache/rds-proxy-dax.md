# RDS Proxy and DynamoDB Accelerator (DAX)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.5.6

## Key facts

- RDS Proxy pools/reuses DB connections, manages failover/reconnection behaviors for supported relational engines.
- Useful for Lambda/container connection bursts; app permissions and Secrets Manager/IAM authentication configuration matter.
- DAX is DynamoDB-compatible in-memory acceleration for supported eventually consistent reads; deploy with resilience and app integration.
- DAX is not a general relational cache or a way to make strongly consistent reads cached.

## Exam decision / common trap

> Bursty relational connections → RDS Proxy; repeated key-based DynamoDB reads needing low latency → DAX.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
