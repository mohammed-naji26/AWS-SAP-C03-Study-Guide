# AWS Backup

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 3.4.4, 4.2.1, 4.3.1, 4.3.4

## Key facts

- Backup plans select eligible resources by identifiers/tags; define schedule, retention, cold tier when supported, copy actions.
- Backup vaults protect recovery points; separate backup/admin identities and account where needed.
- Organization backup policies centralize coverage; cross-account/Region copy support depends on resource/key/settings.
- Vault Lock enforces retention under supported modes; test before irreversible compliance lock.
- Perform restore exercises and monitor coverage, jobs, measured RTO/RPO; preserve KMS keys and restore permissions.

## Exam decision / common trap

> Immutable backup requires independent recovery points and recoverable keys; replication can replicate corruption.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
