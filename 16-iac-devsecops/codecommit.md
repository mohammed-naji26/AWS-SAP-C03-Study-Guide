# AWS CodeCommit

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 5.2.1

## Key facts

- Managed Git source control with IAM-controlled repository access. AWS announced CodeCommit returned to general availability on November 24, 2025, reversing the prior 2024 de-emphasis.
- Protect production branch/review workflow; commit code/templates, not passwords or secret keys.
- Source events trigger approved pipeline; use separate build/deploy roles and audit changes.
- Compare approved external Git provider integrations; CodeCommit can use supported private VPC endpoints and CloudTrail logging.

## Exam decision / common trap

> Source control ≠ artifact registry. ECR for versioned container images, S3 versioned pipeline artifacts as appropriate.

## AWS references

- [Service or feature documentation](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)
- [Official SAP-C03 domain 5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
