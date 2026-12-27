# AWS Elastic Disaster Recovery (DRS)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 4.2.2

## Key facts

- Continuous block-level replication of supported servers into staging; launch recovery instances during drills/incidents.
- Configure target recovery settings, staging network/storage, bandwidth and replication health.
- Test non-disruptively; plan dependencies, app consistency, DNS/traffic shift, permissions and failback.
- Server-level recovery; prefer native managed DB/S3 replication or backups if service-native meets target.

## Exam decision / common trap

> DRS protects recovery; MGN rehosts planned migration. Continuously replicated blocks don't replace immutable backups.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/drs/)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
