# IAM Roles Anywhere

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.1.5

## Key facts

- External workloads use X.509 certificates from a configured trust anchor to obtain temporary AWS role credentials.
- Configure trust anchor, profile and role trust/policies; constrain principal attributes and role scope.
- Maintain certificate issuance, renewal and revocation; isolate workload identities.
- Appropriate for on-premises or other-cloud servers requiring AWS APIs without static access keys.

## Exam decision / common trap

> For third-party OIDC-capable CI platforms, web identity federation may be more suitable than issuing certificates.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/rolesanywhere/)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
