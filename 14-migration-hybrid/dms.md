# AWS Database Migration Service (DMS)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 4.1.3

## Key facts

- Supported homogeneous/heterogeneous database migrations; full load, full load + CDC or CDC-only.
- Set endpoints/replication resources, source transaction logging/retention, network and scoped database privileges.
- Monitor replication latency, task errors; validate rows and data types; ensure indexes/constraints/sequences/procedures on target.
- Cutover with controlled writes and catch-up; validate application and rollback.
- DMS transfers data; schema/code conversion may require SCT/supported schema conversion and manual assessment.

## Exam decision / common trap

> Low downtime DB migration → full load + CDC; does not automatically mean zero downtime or perfect schema compatibility.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
