# Amazon CloudWatch

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 3.4.5, 5.3.1, 5.3.2, 5.3.3, 5.3.4, 5.3.7, 5.4.1

## Key facts

- Metrics (namespace/dimensions/stats), logs (groups/streams), alarms, dashboards; application and resource visibility.
- Basic/detailed EC2 metrics differ; memory/disks typically require agent or custom metrics.
- Use p95/p99 latency, error rate, queue age, saturation and business metrics; average CPU may hide degradation.
- Alarm evaluation periods/datapoints and missing-data treatment; SNS/EventBridge/SSM actions; composite alarms reduce noise.
- Logs Insights queries, metric filters and subscriptions; intentional retention and centralized destinations; archive to S3 where appropriate.
- Container Insights, Synthetics, RUM and Application Signals support container/customer/SLO monitoring.

## Exam decision / common trap

> CloudWatch = operations signals. CloudTrail = API audit. Config = resource state/compliance.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
