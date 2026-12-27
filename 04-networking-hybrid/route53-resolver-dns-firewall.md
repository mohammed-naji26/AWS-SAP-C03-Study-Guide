# Resolver and DNS Firewall

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.3.4

## Key facts

- Inbound endpoint accepts DNS queries from connected external networks; outbound endpoint forwards matching private domains to target DNS.
- Deploy endpoint addresses in distinct AZs, route/SG for DNS TCP/UDP, share outbound rules via RAM where supported.
- Conditional forwarding for corporate zones; associate private hosted zones with relevant VPCs. Prevent forwarding loops.
- Resolver DNS Firewall filters DNS queries using domain lists/rule groups and actions; use logs and governance.
- A VPC's default resolver is not the supported direct hybrid interface; use Resolver endpoints.

## Architecture

```mermaid
flowchart LR
 O[On-prem DNS] -->|AWS names| I[Inbound endpoint]
 I --> Z[Private hosted zone]
 V[VPC workload] --> R[Resolver]
 R -->|Corporate names| E[Outbound endpoint]
 E --> O
 F[DNS firewall rules] -.-> R
```

## Exam decision / common trap

> DNS Firewall controls name resolution, not arbitrary IP traffic. Use Network Firewall/security controls too.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
