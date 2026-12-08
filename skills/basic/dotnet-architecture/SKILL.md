---
name: dotnet-architecture
description: Structure .NET applications and make design decisions - vertical slices with a clean domain core, modular monolith boundaries, pragmatic EF Core without extra repositories, Result/union types for expected errors, sharing code without wrong abstractions, sync vs async communication, consistency, concurrency and system design trade-offs. Use when starting a service, adding a feature folder, splitting modules or reviewing a design.
---

# .NET architecture

Use this when you start a service, add a feature, split or merge modules, or review a design. Start simple; add a
layer, project or service only when a concrete problem needs it.

Reference: [references/system-design.md](references/system-design.md) for consistency, data, scaling, caching,
concurrency and distributed patterns.

## 1. Pick the shape

| Situation | Shape |
| --- | --- |
| Small CRUD app, little logic | plain vertical slices, DbContext in handlers |
| Real business rules, one team | vertical slices + a **Domain** project (+ Infrastructure) |
| Several teams or clearly separate domains | **modular monolith**: one deployable, modules with private data and public contracts |
| Independent scaling, release cadence or fault isolation proven necessary | extract a module into a service |

Microservices solve organisational problems at high operational cost. Without deployment independence they become
a distributed monolith.

## 2. Vertical slices

```text
src/<Module>/
  Domain/            entities, value objects, domain events, domain services: no EF Core, no HTTP
  Infrastructure/    DbContext, configurations, migrations, interceptors, external clients
  Features/
    CreateOrder/
      CreateOrderEndpoint.cs     HTTP: bind, validate, call handler, map result to response
      CreateOrderHandler.cs      the use case
      CreateOrderRequest.cs / CreateOrderResponse.cs
      CreateOrderValidator.cs
      CreateOrderMappings.cs     static extension methods
    Shared/                      errors, routes, response shapes used by this module's slices
  <Module>.Contracts/            public API other modules may call (interfaces + DTOs)
```

- Code is grouped **by feature**, not by technical layer: one use case changes in one folder.
- Endpoints are thin. Validation runs explicitly before the handler (or in one pipeline step for all slices; pick
  one and be consistent).
- Plain handler classes behind a marker interface, registered by assembly scan; a mediator library is optional,
  not required.
- Entities own their rules: private setters, factory methods, transition methods that return a result.
- Each slice has its own request/response models even when they look alike today.
- Cross-slice side effects go through domain events raised by entities and dispatched after `SaveChanges`.

## 3. Data access with EF Core

- Handlers use the DbContext directly; `DbSet` is already a repository and `SaveChanges` a unit of work.
- Reuse queries with `IQueryable<T>` extension methods; use specifications for complex, combinable queries.
- Add a repository only for a real reason: many callers of one complex query, Dapper or several data sources
  behind one interface, or a team convention.
- Domain stays free of EF Core; configuration, migrations and interceptors live in Infrastructure.
- Test data access against a real database (Testcontainers), not mocked repositories or the InMemory provider.
- Performance rules are in aspnetcore-api-production.

## 4. Errors as values

- Expected outcomes (validation failed, not found, conflict, forbidden) are returned as `Result<T>` with a typed
  error, or as a union of outcome types on C# 15+. Exhaustive matching makes a new outcome a compile-time change.
- One central mapper turns error types into `ProblemDetails` and status codes; endpoints don't invent status codes.
- Exceptions are for bugs and infrastructure failures, handled by one global exception handler that logs and
  returns a generic `ProblemDetails`.
- Adding a case to a public union or result type is a breaking change for consumers.

## 5. Sharing code without wrong abstractions

- Duplication across slices is fine until the **third** time; extract then, and only knowledge that changes for the
  same reason. Identical-looking code with different reasons to change stays duplicated.
- Share **capabilities** (email, blob storage, PDF, clock, ID generator, pagination) in Infrastructure; keep
  **workflows** in their slices.
- Shared business rules live in the domain model, not in helpers.
- Composition over base handlers: inject small services instead of inheriting behaviour.
- A slice owns its data access; it doesn't call another slice to read data.

## 6. Modules

- Each module owns its schema (or database) and DbContext; no foreign keys or joins across modules.
- Other modules call it only through `<Module>.Contracts`; internals are `internal`. Enforce with architecture tests
  and separate database users.
- Cross-module reads: a contract call for simple lookups (batch it, never per row), events to keep a local
  read copy of slow-changing reference data, a reporting module or view only if you won't extract soon.
- Default to eventual consistency between modules with an outbox; use a shared transaction only for invariants that
  can't be temporarily wrong (money, stock reservation, double booking).
- Extraction path: keep the same contract interface, swap the in-process implementation for an HTTP/gRPC client,
  move suitable flows to messaging, add a gateway and tracing.

## 7. Communication

- Synchronous (HTTP/gRPC) when the caller needs the answer to continue; asynchronous messaging when it only needs
  the work done. Keep the user-facing edge synchronous and coordinate behind it asynchronously.
- Synchronous calls get timeouts, retries for transient errors and a circuit breaker; long sync chains couple
  availability, so break them with messaging.
- Async flows need idempotent consumers, dead-letter handling, correlation ids and alerts.

## 8. Decisions

Write the decision and its trade-off down (an ADR in `docs/adr/`) when you choose a database, a consistency model,
a module boundary or a messaging library. Generate options with trade-offs, then decide yourself.
