# Amazon OpenSearch Service

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.2.4

## Key facts

- Managed search and analytics domains, plus supported serverless collection types.
- Full-text search, logs/analytics, and supported vector similarity workloads; do not treat index as sole authoritative store without durability design.
- Size shards/replicas, avoid oversized cardinality and hot shards; choose storage/compute based on workload.
- VPC/endpoint access, fine-grained authorization, node-to-node encryption and snapshot strategy as appropriate.
- In RAG, metadata authorization/filtering must occur before retrieved contexts reach model.

## Exam decision / common trap

> Full text/vector search → OpenSearch; relational OLTP → RDS; key-based access → DynamoDB.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
