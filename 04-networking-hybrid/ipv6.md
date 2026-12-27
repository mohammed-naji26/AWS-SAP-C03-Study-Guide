# IPv6, NAT and VPC Endpoints

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.4.4, 3.2.2

## Key facts

- IPv6 egress-only internet gateway permits outbound initiated IPv6 connections without unsolicited inbound flows.
- Dual stack: allocate IPv6 blocks, update subnets/DNS, routes, ACLs, SGs, service endpoints and application clients.
- DNS64/NAT64 can support IPv6-only clients to IPv4 destinations in supported configurations; validate dependencies.
- Zonal NAT gateway: typically one per AZ for resilient AZ-local egress; Regional NAT gateway: one NAT ID can automatically expand across AZs with workload ENIs, no public NAT-host subnet required. Compare availability, topology and processing costs; verify feature support.
- Gateway endpoints for S3/DynamoDB modify route tables and have scoped access; not generally transitive for hybrid.
- Interface endpoints create private ENIs with SGs and private DNS; deploy across AZs as required; charge endpoint hours/data processing.

## Exam decision / common trap

> Gateway endpoint for S3 in same VPC can avoid NAT cost; interface endpoint may support private hybrid access with DNS/routing.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
