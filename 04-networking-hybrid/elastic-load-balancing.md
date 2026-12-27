# Elastic Load Balancing (ALB, NLB, GWLB)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.10, 1.1.12, 1.4.3, 5.2.5

## Key facts

- ALB HTTP/HTTPS application routing including host/path rules, supported target groups and WAF.
- NLB Layer 4 TCP/UDP/TLS, static zonal IPs and supported PrivateLink endpoints; choose for latency-sensitive non-HTTP transport.
- GWLB transparent network appliance insertion using supported tunneling/routing; not a web content load balancer.
- Use target health checks, multi-AZ capacity and deregistration/connection draining during replacement.
- TLS termination and backend TLS are separate design choices; evaluate cross-zone configuration and charges.

## Quick comparison

| Type | Layer / selection cue |
|---|---|
| ALB | HTTP/HTTPS, host/path, WAF, app targeting |
| NLB | TCP/UDP/TLS, static IPs, PrivateLink |
| GWLB | Transparent network appliance insertion |

## Exam decision / common trap

> HTTP routing or WebSocket app → ALB or API Gateway according to API needs. Static IP or non-HTTP → NLB. Transparent appliance → GWLB.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
