# AWS CodeDeploy

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 5.2.1, 5.2.5

## Key facts

- Orchestrates supported EC2/on-prem, ECS and Lambda deployments; application and deployment group definitions vary.
- In-place/rolling and blue/green/canary/linear options depend on platform.
- Lifecycle hooks perform validations and pre/post actions; ensure permissions and idempotency.
- Alarm-based monitoring/rollback of bad releases; target groups/aliases manage traffic as applicable.
- Use backward-compatible schema changes; rolling back binary cannot undo arbitrary destructive database writes.

## Exam decision / common trap

> Canary reduces blast radius with monitored traffic; blue/green needs duplicate capacity but rapid traffic switch.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/codedeploy/)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
