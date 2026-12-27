# Amazon Cognito

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.13, 2.1.2

## Key facts

- User pools authenticate app users, support federation and issue tokens; integrate application APIs with JWT checking/authorizers.
- Identity pools exchange supported identities for temporary AWS credentials using IAM roles.
- Use OAuth/OIDC-supported flows, least-privilege token scopes, secure callback URLs and short session lifetime.
- Tenant claims must be verified; enforce tenant context in API and data-store authorization.
- User pool tokens are not AWS access keys; identity pool roles govern direct service access.

## Exam decision / common trap

> App login: user pool. Direct access to approved S3/DynamoDB resources: identity pool plus scoped temporary roles where appropriate.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
