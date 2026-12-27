# AWS Transit Gateway

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.3.1, 1.4.1, 2.3.3, 3.2.4

## Key facts

- Regional hub-and-spoke routing for VPC, VPN, Direct Connect via gateway and supported connections.
- Attachments associate to one TGW route table; may propagate routes to multiple tables.
- Route tables segment prod/dev/shared/inspection; no automatic need to enable full mesh.
- TGW peering interconnects regions; design explicit routing and avoid assuming propagation across peers.
- Appliance mode supports AZ affinity for supported stateful inspection paths; ensure symmetry.
- Data processing and attachment charges; compare per-VPC or centralized egress and traffic volumes.

## Architecture

```mermaid
flowchart LR
 A[Prod VPC] --> T[Transit Gateway]
 B[Dev VPC] --> T
 C[Shared services VPC] --> T
 T --> N[Inspection VPC]
 T --> O[Hybrid attachment]
 R[Segmented route tables] -.-> T
```

## Exam decision / common trap

> Shared network account + RAM + segmented TGW route tables → scalable multi-account routed network.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
