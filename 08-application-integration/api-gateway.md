# Amazon API Gateway

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.10, 1.1.12, 1.3.3, 4.1.5

## Key facts

- Managed REST/HTTP/WebSocket API front end; features and cost differ by API type.
- Integrate supported Lambda/HTTP/AWS services; VPC links for supported private integrations.
- Auth: IAM, JWT/Cognito or Lambda authorizers depending on API type; throttle and quota where supported, protect backend.
- API Gateway WebSocket APIs maintain connections; persist connection IDs and use supported callbacks for push.
- REST API caching and deployment stages where supported; custom domains, TLS, logs, metrics.

## Exam decision / common trap

> API management/auth/throttle/real-time connections → API Gateway; ingress host/path load-balancing for web services → ALB.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
