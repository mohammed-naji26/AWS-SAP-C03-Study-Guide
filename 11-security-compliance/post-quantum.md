# Post-quantum Cryptography and KMS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.2.4

## Key facts

- ML-DSA = signature algorithm (integrity/authenticity), NOT encryption.
- ML-KEM = key encapsulation/establishment of shared secrets, NOT digital signatures or bulk data encryption.
- KMS supports PQ key types/operations according to current supported specifications and Regions.
- Inventory public-key dependencies; prioritize long-lived protected data, design cryptographic agility and test interoperability.
- PQ KMS key alone does not automatically upgrade TLS or every AWS encryption integration.

## Exam decision / common trap

> Post-quantum signing → ML-DSA; key establishment → ML-KEM; symmetric data encryption remains separate.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
