# AWS Global Infrastructure

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Foundation**

## Key facts

- Region = geographic boundary with multiple AZs; AZ = isolated failure domain; a subnet is AZ-scoped, VPC Region-scoped.
- Edge locations serve CloudFront, Route 53 and Global Accelerator; Regional edge caches can reduce origin requests.
- Multi-AZ is primarily availability; multi-Region adds protection from Regional disruption, regulatory and latency choices, with extra complexity/cost.
- Account isolation is a control boundary, not a substitute for network controls or Regional recovery.
- Select Regions by residency, required services, latency, price and recovery dependency; AZ IDs (not AZ names) align physical AZs across accounts.
- Shared responsibility changes by service abstraction: AWS protects cloud infrastructure; customer manages data, identity and configured controls.

## Exam decision / common trap

> Design cue: business requires Regional disaster tolerance → distinct Region, replicated state, recovery capacity, and tested failover; adding a second AZ alone is insufficient.

## AWS references

- [Service or feature documentation](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Official in-scope service list](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
