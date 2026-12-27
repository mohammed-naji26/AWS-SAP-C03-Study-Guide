# IAM Access Analyzer and Data Perimeters

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 2.1.4, 2.3.4

## Key facts

- External access analyzer identifies resource policies allowing access outside configured trust zone.
- Unused access analysis helps identify unused access; policy validation checks policy grammar and recommendations.
- Policy generation can use recorded actions as input, not automatically prove least privilege.
- Perimeter pattern: trusted principals, trusted resources and expected networks; use applicable org/account/network condition keys.
- Endpoint policy limits access through endpoint; does not independently grant service permission.
- Consider service-to-service calls and exceptions before broad denies; evaluate resource policy, identity policy, SCP/RCP and key policy together.

## Exam decision / common trap

> A private endpoint alone does not restrict every possible path to a bucket; enforce resource-side policies where required.

## AWS references

- [Official SAP-C03 domain 2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
