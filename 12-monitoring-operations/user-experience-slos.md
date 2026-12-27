# Synthetics, RUM, Application Signals and SLOs

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 5.3.2, 5.3.6, 5.3.7

## Key facts

- Synthetics runs scheduled scripted canaries (test transactions) even when no real users present.
- RUM samples supported actual end-user browser experiences (latency, page errors) subject to privacy settings.
- Application Signals supports application mapping and service-level objectives with appropriate instrumentation.
- SLI = measurement, SLO = internal target/window, SLA = agreement; error budget = allowed failure proportion for target.
- 99.9% successful eligible requests means 0.1% failure budget (1,000 of 1,000,000 requests).
- Set alerting by error-rate/latency burn and critical path, not CPU alone; Container Insights observes cluster/task/pod/node.

## Exam decision / common trap

> Backend metrics healthy but checkout browser broken → RUM + Synthetics + traces. Synthetics is not actual users.

## AWS references

- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
