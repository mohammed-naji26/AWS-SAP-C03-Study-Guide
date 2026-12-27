# AWS CloudTrail

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 2.3.2, 2.4.3, 5.3.3

## Key facts

- Records supported API and account activity: actor, request action, source/context; management vs data events have different coverage.
- Organization multi-Region trail centralizes activity where configured; include required data events and protect destination.
- Log file integrity validation and scoped S3/KMS policies aid audit assurance; monitor unauthorized changes.
- CloudTrail Lake supported event analytics; compare queries and cost with S3 archives.
- CloudTrail doesn't record every application log or model input/output by default; configure separate telemetry.

## Exam decision / common trap

> Need who called a resource API → CloudTrail, not CloudWatch performance metrics or Config config history.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
