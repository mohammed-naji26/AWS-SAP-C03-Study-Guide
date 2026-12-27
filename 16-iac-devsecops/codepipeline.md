# AWS CodePipeline

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 5.2.1, 5.2.3

## Key facts

- Orchestrates source, build, test, approval and deployment stages/actions.
- Build artifact once, pin digest/signature, promote across environments; don't rebuild environment-specific binaries.
- Cross-account deploy with target action roles, trusted pipeline/action role, artifact S3/KMS access.
- Cross-Region actions need appropriate artifact stores/Regional encryption and permissions.
- Manual approvals and deployment metrics/alarms; segregate tooling and production responsibilities.

## Architecture

```mermaid
flowchart LR
 G[Git commit] --> B[Build and test]
 B --> S[Scan and sign]
 S --> A[Immutable artifact]
 A --> T[Staging]
 T --> H[Approval]
 H --> P[Canary or blue-green]
 P --> M[Monitor and rollback]
```

## Exam decision / common trap

> Artifact bucket access isn't permission to deploy; configure both target role trust/permissions and key/resource sharing.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
