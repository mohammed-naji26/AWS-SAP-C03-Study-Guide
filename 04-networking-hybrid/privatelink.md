# AWS PrivateLink

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.4.1, 3.2.2, 3.2.4

## Key facts

- Private service consumption over interface endpoints; provider exposes an endpoint service (often NLB-backed).
- Consumer connects through private ENIs, SGs and DNS; provider does not need routes to all consumer networks.
- Supports service exposure when provider/consumer CIDRs overlap, unlike direct peering.
- Provider restricts allowed principals; consumer policies/SGs and app authorization remain necessary.
- Deploy endpoints across AZs as needed, evaluate endpoint-hour and data costs; configure private hosted zones/hybrid DNS where needed.

## Architecture

```mermaid
flowchart LR
 A[Consumer application] --> E[Interface endpoint ENI]
 E --> S[Endpoint service]
 S --> N[Provider NLB]
 N --> T[Provider service]
```

## Exam decision / common trap

> PrivateLink = service endpoint, not broad bidirectional/transitive connectivity.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
