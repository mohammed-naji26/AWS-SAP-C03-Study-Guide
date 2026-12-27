# Amazon EBS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.5.5, 3.4.2

## Key facts

- AZ-scoped block storage for EC2; EBS volume persists according to deletion policy; snapshots managed separately.
- gp3 independently tunes IOPS/throughput; io2 for demanding provisioned performance; st1/sc1 HDD throughput workloads.
- Size and performance based on observed IOPS, throughput, latency and queue; volume type constraints matter.
- Snapshots are incremental in storage mechanics; restore volumes in target AZ/Region after authorized snapshot copying.
- Encryption and cross-account copies depend on KMS permissions and key choice; snapshot lock where supported.

## Exam decision / common trap

> EBS is block device, not shared filesystem by default; EFS or FSx for shared file semantics.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
