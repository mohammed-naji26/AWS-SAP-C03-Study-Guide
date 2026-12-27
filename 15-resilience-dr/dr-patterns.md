# Disaster Recovery Patterns and RTO/RPO

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 4.2.1, 4.2.5, 4.2.6, 4.3.2

## Key facts

- RTO = tolerable outage time; RPO = tolerable data loss interval. Measured recovery includes data restore, networking, startup and validation.
- Backup/restore: rebuild from copies/IaC; low steady cost, longer recovery.
- Pilot light: core data/critical services live; scale/rebuild rest during disaster.
- Warm standby: smaller working secondary; scale and redirect traffic.
- Active/active: multiple live sites; higher complexity/data consistency/cost, potentially lower disruption.
- Multi-AZ not Region DR; replication isn't protection from corrupt/deleted state; retain immutable backups.
- Test multi-Region traffic, data promotion, quota/capacity, secrets and app health; record actual RTO/RPO.

## Quick comparison

| Pattern | Secondary resources | Relative cost |
|---|---|---|
| Backup/restore | Backups + IaC | Lower |
| Pilot light | Core data/minimal essentials | Low–moderate |
| Warm standby | Smaller functional environment | Higher |
| Active/active | Multiple serving environments | Highest complexity |

## Architecture

```mermaid
flowchart LR
 U[Users] --> R[Global ingress]
 R --> A[Primary Region]
 R -. controlled failover .-> B[Recovery Region]
 A --> D1[Primary data]
 D1 -. replication .-> D2[Recovery data]
 B --> D2
 P[Recovery runbook and ARC] -. controls .-> R
```

## Exam decision / common trap

> No strategy guarantees fixed RTO/RPO; choose based on business constraints and verify with exercises.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-options-in-the-cloud.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
