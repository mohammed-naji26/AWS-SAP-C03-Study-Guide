# AWS Systems Manager (SSM)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.3.6, 5.1.3, 5.4.5

## Key facts

- Managed nodes use agent (where required), IAM role/credentials and service connectivity; private endpoints if appropriate.
- Session Manager allows supported audited shell access without inbound SSH/RDP; configure logging and least privilege.
- Run Command executes commands across selected nodes; Automation runbooks orchestrate remediation/approvals.
- Patch Manager applies approved baseline via maintenance windows and test rings; Inventory tracks supported node configuration.
- Parameter Store configuration and SecureString; separate rotation-rich Secrets Manager use cases.
- EventBridge/CloudWatch trigger scoped idempotent automation; safety approvals and rollback when risky.

## Exam decision / common trap

> Unmanaged private node needs internet-free operational access → SSM endpoints, role/agent and Session Manager.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
