# Amazon EventBridge

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.5

## Key facts

- Event bus matches structured events to rules and routes to targets across supported services/accounts/Regions.
- Default AWS service events, custom events and partner events; choose bus policies, roles and event schemas.
- Cross-account buses require receiving resource policy and appropriate forwarding permissions.
- Retries/DLQs, archives/replay where supported, prevent event loops; replay doesn't guarantee business idempotency.
- Scheduler supports time-based invocation; distinguish matching/routing from durable queue work.

## Exam decision / common trap

> Many independent domain events across accounts → EventBridge. Strict per-key processing order → FIFO/stream depending on retention needs.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
