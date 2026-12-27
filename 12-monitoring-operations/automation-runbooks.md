# Operational Runbooks, Capacity and Safe Remediation

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 4.2.3, 4.3.3, 5.3.4, 5.4.1, 5.4.2, 5.4.5

## Key facts

- Detect → classify → authorize → act → verify → notify. Use CloudWatch/EventBridge/SSM/Step Functions/Lambda.
- Prefer deterministic idempotent remediation, target validated resources/tags, scope execution role.
- High-impact actions require approval, prechecks and explicit rollback; limit repeated actions and avoid remediation loops.
- Monitor Service Quotas and recovery capacity before scale/failover; quotas ≠ reservation.
- Circuit breaker prevents cascading failed dependency calls; retries capped and jittered; bulkhead isolates resource pools.
- Queue/backpressure/rate limits protect downstream; graceful degradation and auto replacement maintain critical path.

## Architecture

```mermaid
flowchart LR
 C[CloudWatch or Config finding] --> E[EventBridge]
 E --> V[Validate targets and policy]
 V --> A{Safe or approved?}
 A -->|Yes| R[Scoped SSM Automation]
 A -->|No| H[Human escalation]
 R --> Q[Verify and record outcome]
```

## Exam decision / common trap

> Automatically scaling retrying consumers can worsen DB overload; bound concurrency and use idempotent retries/circuit breakers.

## AWS references

- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
