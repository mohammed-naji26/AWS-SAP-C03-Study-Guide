# Amazon Application Recovery Controller (ARC)

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 4.2.4

## Key facts

- Routing control enables deliberate traffic changes with safety rules for supported regional recovery architectures.
- Zonal shift/zonal autoshift supports redirecting traffic away from impaired AZs on supported resources.
- Use appropriate feature for AZ vs Region incident; prepare alternate capacity and traffic control before failure.
- Pair with application health checks, replicated data and recovery runbooks; verify user traffic and failback.

## Exam decision / common trap

> ARC manages recovery/traffic controls, not database replication or backup.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/r53recovery/)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
