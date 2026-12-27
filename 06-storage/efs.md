# Amazon EFS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.2, 1.5.5, 3.4.1

## Key facts

- Managed NFS shared filesystem for supported Linux clients; elastic capacity and mount targets.
- Regional vs One Zone designs: choose resilience requirement; SGs and mount-target placement matter.
- Access points enforce application directory/identity context; IAM authorization/TLS where appropriate.
- Select throughput/performance mode based on client workload; lifecycle to IA/archive for eligible infrequent access.
- Backup and restore test; watch data transfer and access-to-infrequent-storage economics.

## Exam decision / common trap

> Shared POSIX file access from multiple Linux instances/tasks → EFS; SMB Windows requires FSx Windows.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
