# AWS STS and Role Assumption

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.1.1, 2.1.3, 2.1.5

## Key facts

- AssumeRole provides temporary access key, secret key and session token; honor expiration.
- AssumeRoleWithSAML and AssumeRoleWithWebIdentity support federated identities; trust policy checks trusted IdP/claims.
- External ID mitigates confused deputy for third-party role assumptions; not a password.
- Session policies restrict scope; session tags support ABAC; source identity can improve audit attribution.
- Role chaining has shorter session constraints than some direct-assumption paths; design renewal.

## Exam decision / common trap

> External SaaS provider needs restricted access → role with trusted provider, external ID, narrow permission policy, audit trail; no shared IAM keys.

## AWS references

- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
