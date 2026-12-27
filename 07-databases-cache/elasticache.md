# Amazon ElastiCache

[Home](../README.md) · [Section contents](README.md) · [Exam skill map](../17-reference/skill-coverage-map.md)

**Official in-scope service** · **SAP-C03 skills:** 1.1.2, 1.5.6

## Key facts

- Managed Valkey/Redis OSS or Memcached options depending on configuration.
- Cache-aside: app reads cache first, on miss fetches data store and populates cache; TTL/eviction and invalidation matter.
- Replication/failover for supported Valkey/Redis configurations; Memcached simple distributed ephemeral caching.
- Use SGs, encryption and auth supported by engine; avoid sensitive cross-tenant cache keys.
- Stampede control via jittered TTL, locks or request coalescing; monitor hit rate, eviction and memory.

## Exam decision / common trap

> Cache is not authoritative unless chosen architecture supplies required durability. MemoryDB is a durable in-memory database.

## AWS references

- [Official SAP-C03 domain 1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html)
- [AWS documentation directory](https://docs.aws.amazon.com/)
