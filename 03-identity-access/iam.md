# AWS IAM

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.1.3, 2.5.2

## Key facts

- Users are long-lived identities; prefer federation for humans and IAM roles for workloads.
- Identity-based policies attach to user/group/role; resource-based policies attach to supported resources and may specify Principal.
- Role trust policy = who may assume; permissions policy = allowed actions after assumption.
- Explicit deny overrides allow; permissions boundaries/session policies cap permissions; SCP/RCP add organization-level constraints.
- Least privilege uses action, resource and conditions; avoid wildcard resources where supported.
- ABAC matches trusted principal/session/resource tags; restrict tag mutation.
- Cross-account access generally requires appropriate permissions/trust on both sides; KMS and bucket policies may add separate checks.

## Quick comparison

| Policy mechanism | Role |
|---|---|
| Identity policy | Grants permissions to identity |
| Trust policy | Who may assume role |
| Resource policy | Direct resource-side permissions/restrictions |
| Boundary or session policy | Maximum identity/session permissions |
| SCP | Organization principal guardrail |
| RCP | Organization resource guardrail |

## Architecture

```mermaid
flowchart LR
 U[Caller] --> I[Identity permission]
 I --> B[Applicable boundaries and session policy]
 B --> O[SCP and RCP restrictions]
 O --> R[Resource authorization]
 R --> A{Allowed?}
 A -->|Explicit deny or no valid allow| D[Deny]
 A -->|Required authorization satisfied| P[Permit]
```

## Exam decision / common trap

> Trap: permission boundary/SCP does not grant a permission; resource-policy semantics vary by principal type; validate effective access.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
