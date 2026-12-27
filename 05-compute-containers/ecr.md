# Amazon ECR

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.6, 1.1.8, 2.3.6, 4.2.6, 5.2.2

## Key facts

- Managed container registry; repository policy and role credentials control image pull/push.
- Pin digest/immutable tags for reproducible releases; lifecycle rules clean unused images.
- Enable appropriate scanning and Inspector enhanced scanning; enforce severity thresholds in pipeline.
- Replicate approved images across Regions/accounts where needed; check permissions and encryption.
- Sign artifacts with supported signing workflows and verify before deployment; signing doesn't eliminate vulnerabilities.

## Exam decision / common trap

> Scan and sign immutable image once, promote digest across environments; rebuilding every environment introduces drift.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
