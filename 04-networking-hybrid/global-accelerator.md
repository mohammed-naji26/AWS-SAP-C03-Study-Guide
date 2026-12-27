# AWS Global Accelerator

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.11, 1.4.5, 3.2.1, 4.2.4

## Key facts

- Anycast static IP addresses route supported TCP/UDP traffic over AWS global network to healthy endpoint groups.
- Regional endpoint groups and traffic dials allow directional control; endpoint weights balance among eligible endpoints.
- Useful for non-cacheable/global latency-sensitive traffic or fixed allowlisting addresses.
- Configure health, endpoint support, DNS/client behavior and application regional state.
- No CDN content cache. Accelerator does not replicate data or replace disaster recovery orchestration.

## Exam decision / common trap

> CloudFront for cached HTTP; Route 53 for DNS policies; Accelerator for static-IP transport/healthy endpoints.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
