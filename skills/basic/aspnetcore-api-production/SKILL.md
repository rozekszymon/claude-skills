---
name: aspnetcore-api-production
description: Make an ASP.NET Core API production-ready - security (HTTPS, JWT validation, policies, ownership checks, DTO binding, limits, CORS, ProblemDetails), rate limiting, caching, EF Core and SQL performance, health checks, OpenTelemetry, and Azure SQL and Blob Storage specifics. Use before shipping an API or when reviewing one.
---

# Production-ready ASP.NET Core APIs

Use this before an API goes to production, or when reviewing one. Each section is a checklist; skip what doesn't
apply and say so.

## 1. Security

- HTTPS redirection and HSTS (HSTS off only in development).
- JWT bearer: validate signature, issuer, audience and lifetime explicitly; clock skew of a minute or less.
- `[Authorize]` only proves a login: use **named policies** for permissions, and check **resource ownership** on
  every request (the user may access *this* order).
- Least privilege for tokens, scopes, API keys and database users.
- Validate all input at the boundary (FluentValidation or data annotations); bind to dedicated request DTOs, never to
  entities (mass assignment of `IsAdmin`, `OwnerId`, balances).
- Limit request body size, accepted content types and page size (server-side maximum).
- Parameterized SQL only; `FromSql` with interpolation is safe, `FromSqlRaw` with interpolation is not.
- CORS: named origins only, never `AllowAnyOrigin` with credentials.
- Errors: generic `ProblemDetails` in production, details only in logs; no developer exception page.
- Secrets in Key Vault / user secrets, never in `appsettings.json`; patch runtime and packages; scan for
  vulnerable transitive packages in CI (`dotnet list package --vulnerable --include-transitive`).
- Health and admin endpoints are not public.

## 2. Rate limiting

| Algorithm | Use for |
| --- | --- |
| Fixed window | login, password reset (cheap; allows a burst at the boundary) |
| Sliding window | default for public read APIs |
| Token bucket | bursty traffic, plan tiers (burst size separate from sustained rate) |
| Concurrency | heavy endpoints, downstreams with connection caps |

- Partition per caller (user id, API key, IP for anonymous), never one global counter.
- Reject with **429** plus `Retry-After` and `ProblemDetails`, not the default 503.
- Behind a proxy configure forwarded headers and trusted proxies, or every client shares one IP.
- In-process limits are per instance; use a shared store for global limits. Partition lookups must hit memory, not
  the database.

## 3. Caching

`HybridCache` for data caching, output cache for identical public responses; full rules in dotnet-architecture
references/system-design.md.

## 4. EF Core and SQL performance

1. Measure first: log the generated SQL in development, read the execution plan.
2. Filter, count and aggregate in the query, before `ToList()`.
3. Project to DTOs (`Select`) for reads; `AsNoTracking` for read-only queries.
4. Load related data deliberately; no lazy loading (N+1). `AsSplitQuery` when including several collections.
5. Keyset pagination for large or growing tables; OFFSET only for small ones.
6. Index the columns you filter and sort on (equality first, then range/sort); covering indexes for hot lookups.
   No functions on indexed columns, no leading `%` in `LIKE`, matching data types.
7. Batch large `Contains` lists; `SaveChanges` once, outside loops; `ExecuteUpdate`/`ExecuteDelete` for set-based
   changes (they bypass the change tracker and interceptors, so audit logic won't run).
8. Compiled queries only for hot fixed-shape lookups; bulk libraries for tens of thousands of rows.
9. Keep transactions short; no external calls inside them.
10. Query only what changed (high-water mark) instead of full scans for sync jobs.

## 5. Health checks and observability

- Separate **liveness** (process is up, no dependencies) from **readiness** (dependencies reachable) when the host
  supports both.
- One check per dependency (database connectivity *and* a cheap EF query, cache, broker, consumers, downstream APIs,
  disk), each with a timeout and failure status Unhealthy. Tag checks to select subsets.
- Detailed JSON output only behind auth; publish results to telemetry and log on status change, not every interval.
- OpenTelemetry for ASP.NET Core, HttpClient, EF Core/Npgsql/SqlClient, Redis and Azure SDK sources; export to a
  persistent backend (Application Insights / Azure Monitor).

## 6. Azure specifics

**Azure SQL**

- Passwordless: managed identity + Microsoft Entra authentication, database user created from the identity with
  only the roles it needs. Encrypted connections are required.
- `EnableRetryOnFailure` for transient faults; wrap manual transactions in the execution strategy, or retries throw.
- Migrations run from the pipeline (migration bundle or idempotent script), never from a laptop against production.
- Serverless tier for dev/test (pauses when idle), provisioned for steady production load.
- Test against a real Azure SQL before release; a local container hides firewall, latency and throttling.

**Blob Storage**

- Large uploads: stage blocks of 4-8 MB, then commit the block list (the blob appears only when complete); rent
  buffers from `ArrayPool`; upload blocks in parallel with a bounded degree.
- Downloads: stream the response with range processing on; never buffer whole files in memory.
- Raise request size limits only on the upload endpoint, to a real maximum.
- Prefer handing clients a short-lived **user delegation SAS** scoped to one blob over proxying bytes; never public
  container access for private data; managed identity instead of account keys.

## 7. Done when

Security checklist passes, rate limits and health checks are in place, the slowest queries have been measured, and
an integration test suite runs against real dependencies (see dotnet-testing).
