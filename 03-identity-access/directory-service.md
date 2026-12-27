# AWS Directory Service

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.1.1

## Key facts

- AWS Managed Microsoft AD: managed AD domain for Windows/workforce workloads, trust integration where supported.
- AD Connector: proxy directory requests to existing AD without maintaining a separate managed directory of users.
- Simple AD: compatible option for basic requirements where supported; check application features.
- Design resilient DNS and network connectivity to directory controllers; integrate managed Windows file shares/RDS where supported.
- For multi-account workforce portal use Identity Center; for web customer login use Cognito.

## Exam decision / common trap

> Requirement to preserve existing corporate AD identities: evaluate AD Connector or trusted Managed Microsoft AD, not independent app user directory.

## AWS references

- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
