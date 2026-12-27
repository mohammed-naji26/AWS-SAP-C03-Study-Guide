# Amazon Route 53 and Resolver

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.3.4, 1.4.5, 4.2.4

## Key facts

- Public hosted zones resolve Internet DNS; private hosted zones associate with VPCs for private resolution.
- Alias records integrate with supported AWS targets and zone apex; CNAME generally not at apex.
- Routing: simple, weighted, latency, failover, geolocation, geoproximity, multivalue, IP-based per requirements.
- Health-aware policies exclude unhealthy resources when configured; TTL/resolver caches mean traffic shift is not instantaneous.
- Inbound Resolver endpoint lets on-prem query AWS private names; outbound endpoint + rules forwards AWS queries to external DNS.
- Split-horizon uses public/private zones; missing record in matching private zone may return NXDOMAIN instead of public fallback.

## Quick comparison

| Policy | Selection |
|---|---|
| Weighted | DNS percentage-style relative weights, affected by caching |
| Latency | Select eligible Region based on latency mapping |
| Failover | Primary/secondary health-based DNS |
| Geolocation | IP-derived geography |
| Multivalue | Multiple healthy eligible records |

## Exam decision / common trap

> DNS-level traffic selection ≠ direct per-request load balancing; use ALB/NLB or Accelerator when network/app needs differ.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
