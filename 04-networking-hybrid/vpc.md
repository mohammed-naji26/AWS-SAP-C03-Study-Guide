# Amazon VPC

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.4.1, 1.4.2, 1.4.4

## Key facts

- VPC is Regional; subnet belongs to an AZ. Public subnet has routes to IGW; instance also needs public IPv4 or suitable IPv6 and security rules to reach internet directly.
- Private subnet can use NAT gateway for outbound IPv4; isolated subnet has no external route unless configured.
- Route table longest-prefix match selects path; verify origin and return routes across TGW/firewalls.
- Security groups: stateful allow rules at supported ENIs; NACL: ordered stateless allow/deny subnet rules (return ephemeral ports matter).
- ENI = network interface with security groups/IPs; VPC Flow Logs show flow metadata, not packet payload.
- VPC IPAM governs CIDR allocation across accounts/Regions; plan nonoverlap, subnet growth and AZ separation.
- VPC peering is non-transitive; DNS and routes must be configured; no overlapping CIDRs.

## Quick comparison

| Control | Scope | Stateful? |
|---|---|---|
| Security group | Network interface/resource | Yes |
| Network ACL | Subnet | No |
| Route table | Destination forwarding | Not a firewall |
| Flow Logs | Network metadata | Observation only |

## Architecture

```mermaid
flowchart TB
 U[Internet] --> G[Internet Gateway]
 G --> A[Public ALB]
 A --> B[Private app AZ A]
 A --> C[Private app AZ B]
 B --> D[Private database]
 C --> D
 B --> E[NAT or private endpoint]
 C --> F[NAT or private endpoint]
```

## Exam decision / common trap

> For many VPCs prefer hub routing (TGW/Cloud WAN), for provider-only service use PrivateLink, and for application-specific connectivity evaluate Lattice.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
