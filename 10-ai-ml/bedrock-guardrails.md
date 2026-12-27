# Amazon Bedrock Guardrails

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.2.2, 2.5.1, 2.5.3, 5.2.4

## Key facts

- Apply supported content controls, sensitive information filters, denied topics and grounding checks where applicable.
- Evaluate policies using representative allowed/disallowed cases; balance false positive/negative and useful output.
- Guardrails are layered defense; not identity, retrieval authorization, guaranteed factuality or tool permissions.
- Test prompt injection (direct and retrieved), cross-tenant context, output validation, and versioned policy rollout.
- For high-impact actions, invoke a deterministic approval workflow; restrict actual execution to approved operation and exact parameters.

## Exam decision / common trap

> Guardrails != IAM and do not make unrestricted RAG safe. Authenticate, authorize, filter, validate, monitor, approve.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
