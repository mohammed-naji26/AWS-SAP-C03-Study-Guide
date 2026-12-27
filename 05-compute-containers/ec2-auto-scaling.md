# EC2 Auto Scaling

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 3.1.3, 4.3.3, 5.4.3, 5.4.4

## Key facts

- ASG reconciles desired capacity from launch template and eligible AZs; min/max bounds limit capacity.
- Target tracking maintains target metric; step scaling responds to breach magnitude; scheduled scaling anticipates known peaks; predictive planning uses forecasts for supported patterns.
- Health checks and grace periods replace unhealthy capacity; connect ELB health where appropriate.
- Warmup, lifecycle hooks, instance refresh and connection draining reduce rollout disruption.
- Mix instance types and purchase options where suitable; balance AZs and ensure downstream limits.

## Exam decision / common trap

> ASG scales instance count; ECS/EKS task/pod scaling does not by itself create node capacity.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
