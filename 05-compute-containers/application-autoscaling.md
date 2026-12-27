# AWS Application Auto Scaling

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.9, 3.1.3, 5.4.3

## Key facts

- Scale supported non-EC2 resource capacities, such as ECS service desired tasks and DynamoDB provisioned capacity.
- Configure scalable target, min/max capacity and policy; metrics should correlate with useful capacity.
- Target tracking or scheduled scaling suit appropriate supported workloads; avoid chasing averages that conceal backlog.
- Provisioned capacity and scaling actions may lag abrupt spikes; plan throttling and buffering.

## Exam decision / common trap

> Application Auto Scaling not synonymous with EC2 Auto Scaling; know which capacity object is being adjusted.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
