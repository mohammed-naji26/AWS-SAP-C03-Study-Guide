# Amazon SageMaker AI

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.2.3, 3.1.4, 5.3.5

## Key facts

- Managed model deployment and inference; custom serving/model ownership, managed endpoints and supported model artifacts.
- Real-time endpoint for responsive sustained inference; asynchronous for longer/bursty work; batch transform offline; serverless for suitable irregular traffic.
- Choose instance/accelerator/capacity, autoscaling, data path and cold-start tolerance.
- Monitor inference latency, errors, resource use, prediction quality and data/model drift where supported.
- Encrypt model/artifacts, least privilege, private network, controlled deployment and rollback.

## Quick comparison

| Inference | Typical workload |
|---|---|
| Real time | Responsive sustained online |
| Serverless | Irregular supported requests |
| Asynchronous | Larger/longer queued requests |
| Batch transform | Offline prediction jobs |

## Exam decision / common trap

> Use SageMaker AI when custom model hosting/control required; use Bedrock for supported managed foundation models with less operational overhead.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
