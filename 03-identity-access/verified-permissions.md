# Amazon Verified Permissions

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.13, 2.1.2, 2.5.2

## Key facts

- Application authorization service with Cedar policies, principal/action/resource/context model.
- Central policy store enables fine-grained policy decisions independent of app business logic.
- Authenticate separately (e.g. Cognito), call authorization with validated identity/context, enforce decision in app/API.
- Tenant-aware attributes and policy-store isolation help prevent cross-tenant leakage.
- Test deny-by-default, policy changes and explicit denial cases.

## Exam decision / common trap

> Authentication is not authorization; Verified Permissions does not host the login directory or replace AWS IAM.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/verifiedpermissions/)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
