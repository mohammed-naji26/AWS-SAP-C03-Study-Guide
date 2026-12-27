# AWS VPN

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.3.1

## Key facts

- Site-to-Site VPN uses IPsec tunnels between customer gateway and AWS gateway/TGW; configure redundant tunnels and customer devices.
- Dynamic routing uses BGP where supported; static routing available for suitable cases.
- Client VPN gives remote users managed VPN access; distinct from site-to-site.
- Internet transport may vary in latency/throughput; monitor tunnels and routing.
- VPN can be DX backup; plan failover timing, route preference and sufficient backup capacity.

## Exam decision / common trap

> Fast encrypted hybrid link → Site-to-Site VPN. Predictable dedicated capacity → DX plus encryption if mandated.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
