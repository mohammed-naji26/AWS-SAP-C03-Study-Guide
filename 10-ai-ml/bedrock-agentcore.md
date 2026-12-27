# Amazon Bedrock AgentCore

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.2.2, 2.5.2, 2.5.3, 5.3.5

## Key facts

- Runtime hosts supported agents; sessions and lifecycle controls protect execution boundary.
- Memory manages supported context retention; isolate by user/tenant, define expiration, avoid unnecessary sensitive persistence.
- Gateway exposes defined tools/APIs to agents; scope each tool's allowed actions and validate arguments.
- Identity manages supported agent authentication/authorization to resources/tools; prevent broad agent role bypassing user permissions.
- Observability tracks agent execution/tool calls; monitor latency, errors, token usage, loops and quality.
- Set step/token/time budgets, human approval for high-impact tools, durable idempotency and audit trails.

## Architecture

```mermaid
flowchart LR
 U[Authenticated user] --> R[Agent runtime]
 R --> M[Model]
 R --> G[Scoped tool gateway]
 G --> T[Read-only tools]
 G --> H[Human approval]
 H --> W[Restricted writes]
 R --> L[Observability]
```

## Exam decision / common trap

> Agent proposes action; deterministic API/tool boundary authorizes it. A text prompt is not access control.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
