# AWS Fargate

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.6

## Key facts

- Managed compute for supported ECS tasks and EKS pods; reduces provisioning/patching EC2 hosts.
- Billed for requested supported resources and runtime; rightsize task definitions and workloads.
- ECS Fargate Spot for appropriate interruptible tasks; handle termination and redundancy.
- Limited host access and certain specialized host/accelerator configurations; verify requirements.
- Network interfaces/security groups and task/pod identity still matter; data remains app responsibility.

## Exam decision / common trap

> Fargate removes server management, not container security, observability or state management.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
