# AWS Fault Injection Service (FIS)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 4.2.5, 4.3.2, 4.3.5

## Key facts

- Controlled fault experiments with template, actions, eligible targets, IAM role and stop conditions.
- Start with steady-state hypothesis and SLOs; smallest blast radius/test environment first.
- CloudWatch-alarm stop conditions and approval; ensure recovery procedures are known.
- Measure app impact and actual recovery duration; remediate and repeat.
- Stopping experiment doesn't necessarily undo every disruption automatically; document cleanup and rollback.

## Exam decision / common trap

> Chaos engineering means measured hypothesis and constrained failures, not arbitrary production breakage.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
