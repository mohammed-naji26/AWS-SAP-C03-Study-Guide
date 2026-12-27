# AWS Elastic Beanstalk

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 4.1.4

## Key facts

- Deploy supported web application platforms without manually assembling every underlying AWS resource.
- Environment configures compute, LB, scaling, health and platform updates; underlying resources are visible/billed.
- Web server and worker environments suit synchronous HTTP versus queue-driven jobs respectively.
- Deployment strategies include rolling and immutable/traffic-shifting options per platform; choose downtime and extra capacity tradeoff.
- Use environment configuration/secrets carefully, persistent DB independent of app environment for production.

## Exam decision / common trap

> Application developer wants managed traditional runtime, limited ops, without complete serverless rewrite → Beanstalk.

## AWS references

- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
