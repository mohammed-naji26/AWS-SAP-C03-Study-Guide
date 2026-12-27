# AWS Certificate Manager (ACM)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.2.2, 2.4.1

## Key facts

- Request/import certificates for supported service integration, TLS listener termination and custom domains.
- Managed renewal for eligible ACM-issued/in-use certificates; imported certificates require lifecycle management.
- CloudFront uses certificate in us-east-1; Regional load balancer/API integrations use appropriate Region certificate.
- TLS frontend termination doesn't imply encrypted backend traffic; configure backend TLS when required.
- AWS Private CA supports private certificates/trust environments and mTLS; plan trust distribution/revocation.

## Exam decision / common trap

> ACM certificate lifecycle for AWS-integrated endpoint vs KMS envelope encryption for stored data.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
