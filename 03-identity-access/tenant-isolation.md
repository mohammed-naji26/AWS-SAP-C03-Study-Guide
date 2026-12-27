# SaaS Multi-tenant Isolation

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.1.13, 2.1.2

## Key facts

- Silo: separate resources/accounts per tenant; strongest operational separation, higher cost and fleet complexity.
- Pool: shared compute/data with validated tenant context, partition keys, row policies and resource access; efficient but strong application enforcement essential.
- Bridge: silo sensitive resources, pool others; align residency, contractual isolation and operational needs.
- Verify token claims at API, enforce tenant-scoped queries/caches/agent retrieval, avoid trusting arbitrary tenant IDs from request.
- Quotas, per-tenant concurrency and workload cells contain noisy neighbors; meter usage and allocate shared cost.

## Exam decision / common trap

> Authenticated user is not automatically allowed any tenant's data. Every data and action boundary must enforce isolation.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
