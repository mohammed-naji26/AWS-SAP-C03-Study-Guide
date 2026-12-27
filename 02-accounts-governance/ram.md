# AWS Resource Access Manager (RAM)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.3.3

## Key facts

- Share supported resources with accounts, OUs or organizations, such as TGW, subnets and Resolver rules.
- Owner manages underlying resource configuration; participant manages its workload and uses permissions appropriate to shared resource.
- Organization sharing can reduce invitation handling when configured; outside-organization shares may require acceptance.
- In shared VPC subnets, VPC owner controls network configuration; participating accounts provision supported resources.
- Sharing is not a substitute for IAM authorization, route setup, endpoint policies or KMS permission.

## Exam decision / common trap

> Use RAM when central networking owns a transit gateway/subnets and independent workload accounts consume them.

## AWS references

- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
