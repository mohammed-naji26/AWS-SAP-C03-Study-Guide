# AWS CloudFormation

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 5.1.1, 5.1.3, 5.1.4

## Key facts

- YAML/JSON declarative template; stack = deployed resource collection; review resource dependency graph.
- Parameters, mappings, conditions, outputs, intrinsic functions; references imply dependencies.
- Change sets preview updates/replacements, not guarantee successful deployment; use policies/backup for stateful resources.
- DeletionPolicy/UpdateReplacePolicy can retain supported resources; drift detection supports selected properties.
- Nested stacks organize templates; cross-stack exports/imports introduce dependencies.
- StackSets deploy standard template to accounts/Regions using approved permissions and rollout failure controls.

## Exam decision / common trap

> CloudFormation drift detection detects supported configuration differences, doesn't necessarily fix them. Never embed secrets in template/output.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
