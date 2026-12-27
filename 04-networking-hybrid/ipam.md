# Amazon VPC IP Address Manager (IPAM)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.4.2

## Key facts

- Central IP address planning using pools, scopes and allocations across supported accounts/Regions.
- Allocate standard nonoverlapping CIDRs to VPCs/subnets; reserve for growth/hybrid addresses/mergers.
- Track utilization and noncompliant/overlap resources; centralize allocation policy and share pools where supported.
- Plan IPv6 dual stack independently; account for route tables, security and managed support.

## Exam decision / common trap

> Overlap prevents ordinary routed peering/TGW connectivity; redesign addressing or use service-level PrivateLink for appropriate overlap case.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
