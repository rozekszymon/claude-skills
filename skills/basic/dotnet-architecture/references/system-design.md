# System design checklist

Answer these before building anything that scales beyond one instance or one team. Write the numbers down.

## Requirements first

- Baseline and peak load, latency targets (p95/p99), availability target and error budget, data volume growth,
  recovery time and recovery point objectives. Capacity choices depend on these.
- Decide what happens under overload: shed (429/503), throttle, or queue. Cap retries everywhere; uncapped retries
  turn a slowdown into an outage.

## Consistency and data

- Choose freshness per data type: payments and orders need strong consistency, catalogs and counters tolerate
  staleness. One system-wide choice overpays somewhere.
- Pick the database by data shape and query pattern, not by fashion. Restore time, debuggability and team skills
  matter more than benchmark peaks. Test restores; an untested backup isn't a backup.
- Scale stateless app tiers out; scale the write primary up first; read replicas help reads only and return stale
  data.
- Shard only when needed, by a key with high cardinality, even spread and query locality. Changing it later is a
  migration.
- Version event and API schemas from day one.

## Caching

- Fix the slow query first; a cache hides the cause.
- `HybridCache` (.NET 9+) for new code: in-memory L1 + optional Redis L2, stampede protection, tags. Keep the local
  expiration short when several instances run, because L1 copies aren't synchronized.
- Every entry has a TTL; memory caches have a size limit; cache keys carry a version when the cached shape changes.
- Don't cache "not found" for the full TTL; remove the entry when the factory returns null.
- Output caching for identical public GETs; vary by route/query; evict by tag from the write path.
- A cache outage falls back to the source; it never takes the API down.

## Concurrency

- A transaction alone doesn't prevent lost updates. Add a version column (row version / `xmin`) to editable rows and
  check it on update; send it to the client and back for stateless APIs.
- Handle the concurrency exception on every write path: reload and show (human edits), retry the whole
  read-modify-write with a fresh context (background jobs), or merge.
- Counters and flags: one conditional atomic `UPDATE` and check the affected rows.
- Hot rows and work queues: short pessimistic locks, `SKIP LOCKED` for workers, lock timeouts, never call external
  services while holding a lock, consistent lock order.
- Across instances, `lock`/`SemaphoreSlim` do nothing. Prefer unique constraints, optimistic concurrency or
  partitioned messages; use a distributed lock (library on Redis/Postgres/Blob lease) per resource with a timeout
  only when those don't fit, and re-check state after acquiring it.

## Distributed patterns (use when the problem appears, not before)

| Problem | Pattern | Cost |
| --- | --- | --- |
| Data saved but event lost | outbox | relay process, at-least-once |
| Duplicate deliveries | idempotent consumer / inbox | storage per processed id |
| Multi-service workflow | saga with compensations | every step needs an undo |
| Read and write needs differ a lot | separate read model (CQRS) | eventual consistency |
| Legacy replacement | strangler routing facade | two systems in parallel |
| Foreign models leaking in | anti-corruption layer | mapping code to maintain |
| Many entry points | API gateway / BFF | single point of failure, needs HA |

## Observability

OpenTelemetry for logs, traces and metrics from day one, exported to a persistent backend. Correlation ids across
HTTP and messaging. Health checks per dependency. Alerts on error rates, dead letters and queue age.
