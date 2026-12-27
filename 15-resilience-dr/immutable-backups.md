# Ransomware-resistant Backup and Recovery

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 3.4.4, 4.3.1, 4.3.4

## Key facts

- Copy eligible backups into separately governed vault/account and approved Regions; keep key recovery access protected.
- S3 Object Lock protects retained object versions (governance bypass for authorized identities; compliance mode stricter).
- AWS Backup Vault Lock retention, EBS snapshot lock where supported; test controls before irreversible settings.
- Replication can propagate malicious updates/deletes; maintain retained versions and separate recovery points.
- Restore drills verify data, KMS key permissions, infrastructure, access and dependency startup.

## Exam decision / common trap

> Backup job success is not restore success; immutable data with unavailable encryption key is not recoverable.

## AWS references

- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
