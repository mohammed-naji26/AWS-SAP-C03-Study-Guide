# Bedrock Knowledge Bases and RAG

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Architecture feature/pattern** · **SAP-C03 skills:** 1.2.4

## Key facts

- RAG = retrieve grounded data at request time, augment prompt and generate; not the same as fine-tuning.
- Ingestion: approved sources → parse/chunk + metadata → embeddings → compatible vector store/index.
- Retrieval: embed query → similarity/metadata filters → authorized context → model → validated answer and citations.
- Synchronize updates/deletions; stale index may expose withdrawn records; test chunking/retrieval relevance.
- Restrict data permissions BEFORE retrieval/context injection and isolate tenant data; retrieved text is untrusted.
- Managed Knowledge Bases integrates supported sources, embedding models/vector stores; custom pipelines for special constraints.

## Architecture

```mermaid
flowchart LR
 D[Approved documents] --> C[Parse and chunk]
 C --> E[Embeddings]
 E --> V[Vector index]
 Q[User question] --> R[Authorized retrieval]
 V --> R
 R --> M[Bedrock model]
 M --> A[Validated answer]
```

## Exam decision / common trap

> Sensitive data: authenticated identity and authorization at retrieval layer, not prompt instruction telling model to ignore data.

## AWS references

- [Service or feature documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
