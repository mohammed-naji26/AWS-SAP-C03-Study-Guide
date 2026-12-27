# Architecture Decision Patterns

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Foundation** · **SAP-C03 skills:** 1.1.2, 4.3.3

## Key facts

- Stateless tiers externalize session/data to durable stores; scale horizontally behind ingress.
- Idempotency prevents duplicate side effects; retries require timeouts, backoff and jitter.
- Queue buffers work; pub/sub fans events out; event bus routes matching events; stream retains ordered partitions.
- Cache improves latency but creates invalidation/consistency choices; do not make volatile caches system of record.
- Cell architecture isolates failures by independently deployable workload partitions; tenant isolation may be pooled, siloed or bridge.
- Define nonfunctional requirements: availability, RTO/RPO, latency, throughput, security, data residency, operational effort and TCO.

## Exam decision / common trap

> Exam trap: select the pattern satisfying ALL explicit constraints, not the newest service or most elaborate architecture.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
