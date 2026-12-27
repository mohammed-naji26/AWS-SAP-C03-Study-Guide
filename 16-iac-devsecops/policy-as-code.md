# Policy as Code, StackSets and Supply Chain

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.3.5, 5.1.2, 5.1.4, 5.2.2, 5.2.3

## Key facts

- CloudFormation Hooks/validation and CDK aspects inspect supported resources before deployment.
- SCP/RCP preventive guardrails; Config detective controls; narrowly scoped remediation after violation.
- StackSets deploy consistent baselines across accounts/Regions; staged OUs, failure tolerance and drift review.
- Secrets Manager/SSM dynamic retrieval; don't print secrets in build logs or templates.
- ECR/Inspector scan, signed artifact digest, dependency checks and approval gates; continuous vulnerability review.
- DevSecOps pipeline promotes one validated artifact; model/prompt/guardrail evaluations gate AI change.

## Exam decision / common trap

> Scan proves findings at a point in time; signature proves trusted origin/integrity, not that software is vulnerability-free.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/what-is-cloudformation-hooks.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
