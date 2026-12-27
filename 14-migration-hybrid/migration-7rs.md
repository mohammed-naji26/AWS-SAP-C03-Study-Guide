# Migration Strategy, 7 Rs and Modernization

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 4.1.1, 4.1.4, 4.1.5, 4.1.6

## Key facts

- Retire unnecessary; retain not ready; rehost minimal redesign; relocate supported platform; repurchase SaaS; replatform managed changes; refactor redesign.
- Assess application dependencies, business criticality, data volume, downtime, licensing and compliance.
- Build landing zone/network/identity/monitoring before migration; group dependent workloads into waves.
- Pilot/test, replication, final cutover, validation and rollback; measure service availability after move.
- Strangler fig gradually routes capabilities to new APIs/services; reconcile shared data and avoid distributed monolith.

## Exam decision / common trap

> Fast deadline with supported legacy workloads → rehost first if suitable; modernization after migration as justified.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
