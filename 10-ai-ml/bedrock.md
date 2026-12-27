# Amazon Bedrock

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.2.1, 2.4.4, 2.5.1, 3.1.4, 3.2.5

## Key facts

- Managed foundation-model inference APIs; select model by quality, modality, latency, context, regional availability, policy and cost.
- App authenticates caller, builds controlled request, invokes model with scoped role, validates and filters output.
- Central AI account/API may govern models/logging/cost; distributed accounts can invoke with approved IAM/SCP guardrails.
- Model invocation logs and CloudTrail activity have different roles; restrict prompts/responses and retention.
- Optimize input/output tokens, caching, batch and supported on-demand/provisioned options.
- Cross-Region inference routing may improve capacity; check allowed destinations, policy and data residency.

## Exam decision / common trap

> Bedrock managed FM inference vs SageMaker AI custom model serving. RAG provides context without changing model weights.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
