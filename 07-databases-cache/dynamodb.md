# Amazon DynamoDB

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.2, 1.5.3, 1.5.4, 3.2.3, 3.4.3, 4.2.4

## Key facts

- Key-value/document database: partition key + optional sort key; design around access patterns and spread load.
- GetItem/Query for targeted reads; Scan reads broad data; use projection and filters appropriately.
- GSI provides alternate access patterns with eventual consistency; LSI shares partition key, defined at creation, supports qualified consistent reads.
- On-demand vs provisioned capacity with autoscaling; hot keys can throttle; monitor consumed capacity and latency.
- Conditional writes/idempotency, transactions, TTL asynchronous cleanup, Streams for changes.
- Global tables support multi-Region replicated access; evaluate supported consistency modes, conflict/transaction scope and residency.
- DAX accelerates supported read-heavy DynamoDB patterns; PITR/backup for independent recovery.

## Exam decision / common trap

> If key-based, elastic high scale and predictable access → DynamoDB. Complex relational joins → RDS/Aurora.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [Official SAP-C03 domain 3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html)
- [Official SAP-C03 domain 4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
