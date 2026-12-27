# AWS Organizations

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.5, 2.1.4, 2.3.1, 2.3.4, 3.3.3, 4.3.1, 5.1.2

## Key facts

- Management account establishes organization; member accounts grouped into organizational units (OUs).
- Policies inherit from root and OUs; use functional separation for security, log archive, infrastructure, workloads and sandbox.
- Consolidated billing aggregates eligible accounts; management account is payer, member-level costs remain attributable.
- SCP = maximum permissions of principals in member accounts; does not grant privileges. Management account principals and service-linked roles have documented exceptions.
- RCP limits access to supported resources in member accounts, including access by relevant external principals. It is not a permission grant.
- Delegate supported service administration to member accounts; minimize routine operations in management account.

## Architecture

```mermaid
flowchart TB
 M[Management account] --> S[Security OU]
 M --> I[Infrastructure OU]
 M --> W[Workload OU]
 S --> A[Audit]
 S --> L[Log archive]
 I --> N[Network]
 W --> P[Prod]
 W --> D[Dev]
```

## Exam decision / common trap

> Exam trap: an SCP Allow cannot overcome identity-policy denial; explicit deny wins. Separate principal-side SCP and resource-side RCP.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
