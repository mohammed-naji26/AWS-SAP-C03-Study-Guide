# Amazon ECS

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.6, 1.1.7, 1.1.9, 4.1.4, 4.2.6, 5.3.2, 5.4.4

## Key facts

- Task definition specifies containers, image, CPU/memory, ports and roles; service maintains desired task count.
- Task role grants app AWS access; execution role allows agent actions such as image pull/log startup; EC2 instance role is distinct.
- Choose EC2 capacity provider for host control or Fargate for managed task compute; consider capacity/architecture restrictions.
- Services integrate ELB, Service Auto Scaling and deployment strategies, including supported blue/green.
- Service Connect provides ECS service naming/proxy communications and observability for supported tasks.
- Store state outside ephemeral tasks; spread services across AZs; image digests, ECR scanning and secrets.

## Architecture

```mermaid
flowchart LR
 R[ECR image] --> A[Task definition]
 A --> S[ECS service]
 L[ALB or NLB] --> T1[Task AZ A]
 L --> T2[Task AZ B]
 S --> T1
 S --> T2
 I[Task role] -.-> T1
```

## Exam decision / common trap

> Service Connect for ECS service-to-service; Lattice for broader supported service-network architecture.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
