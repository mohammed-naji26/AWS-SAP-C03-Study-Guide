# AWS Direct Connect

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.3.1

## Key facts

- Dedicated/hosted private connectivity via DX location; private VIF for private VPC connectivity, transit VIF via DX gateway to TGW, public VIF to public AWS endpoints.
- DX gateway supports authorized multi-VPC/multi-Region association patterns; route prefixes via BGP.
- Select redundant customer devices, DX locations and connections based on resilience target; VPN can supplement as backup.
- Private path is not inherently encrypted end-to-end; evaluate supported MACsec/IPsec and TLS.
- Monitor BGP, circuit health and routing failover; verify backup path throughput and MTU.

## Architecture

```mermaid
flowchart LR
 O[Customer networks] --> D1[DX location A]
 O --> D2[DX location B]
 D1 --> G[DX gateway]
 D2 --> G
 G --> T[Transit Gateway]
 O -. backup VPN .-> T
 T --> V[Workload VPCs]
```

## Exam decision / common trap

> Hybrid high-throughput stable connection → DX, but if encrypted required add appropriate encryption; redundancy across independent locations for critical systems.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
