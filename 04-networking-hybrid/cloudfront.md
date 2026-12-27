# Amazon CloudFront

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.11, 1.4.5, 3.2.1

## Key facts

- HTTP/HTTPS CDN with cache behaviors/origins, TTL and cache keys; optimize latency and reduce origin traffic.
- Origin Access Control for supported private S3 origins; signed URLs/cookies restrict viewer access.
- Include only response-varying headers/cookies/query in cache key; avoid caching tenant-specific data incorrectly.
- CloudFront Functions lightweight viewer transformations; Lambda@Edge broader supported origin/viewer event processing.
- Origin Shield centralizes cache tier where justified; origin failover for supported request/response conditions.

## Exam decision / common trap

> Static/HTTP content delivery → CloudFront. Static anycast IP and TCP/UDP routing without cache → Global Accelerator.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
