# AWS IAM Identity Center

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.1.1

## Key facts

- Workforce access across AWS accounts and supported applications; assigns users/groups to permission sets and accounts.
- Supports built-in identity store and external identity sources; SAML federation and SCIM provisioning where applicable.
- Permission set defines account access and session properties; corresponding roles provisioned in target account.
- MFA and lifecycle handled by identity source/configuration; use group-based assignments.
- Separate administrator permission sets and routine least-privilege roles; retain break-glass access.

## Exam decision / common trap

> Workforce SSO = Identity Center; public application customer authentication = Cognito.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/singlesignon/)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
