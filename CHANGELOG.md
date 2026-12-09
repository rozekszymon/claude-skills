# Changelog

All notable changes to this repository. Versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

- `azure-iac-modules`: role catalogue as the allow-list for role assignments (Microsoft's *Constrain roles and
  principal types* condition, `Group` and `ServicePrincipal` only, plan-time precondition, never roles that grant roles).

## 0.1.0 (2026-12-08)

First public release: 9 basic and 3 composite skills for .NET and Azure work.

Composite skills (`skills/composite/`), each starting with a discovery interview that sizes environments (small SKUs
for dev/test, production-grade for acc/prd), alerts and business reporting:

- `azure-integration-platform`: discovery, decisions, layered infrastructure, pipelines, Function Apps, tests,
  go-live.
- `dotnet-api-service`: discovery, repository guardrails, first slice, features, production readiness, tests,
  infrastructure and delivery.
- `dotnet-code-review`: context questions, then eight review passes and a findings report.

Basic skills (`skills/basic/`):

- `csharp-clean-code`: guardrails first (analyzers as errors, nullable, Central Package Management,
  `.editorconfig`), 26 writing rules, and references for dependency registration per feature, keyed services,
  options, OAuth HTTP clients with resilience, Azure SDK clients, and a review with `rg` checks.
- `dotnet-architecture`: vertical slices with a domain core, modular monolith boundaries, pragmatic EF Core, errors
  as values, sharing code, communication styles; reference on consistency, caching, concurrency and distributed
  patterns.
- `azure-functions-messaging`: publisher/subscriber Function Apps, a CloudEvents-style envelope, Service Bus
  sessions, settlement, duplicate detection, idempotency, outbox, high-water mark, and an inbox with stored retries
  and ordering per key; Service Bus vs Event Grid vs Event Hubs.
- `aspnetcore-api-production`: security, rate limiting, caching, EF Core and SQL performance, health checks,
  OpenTelemetry, Azure SQL and Blob Storage.
- `dotnet-testing`: xUnit conventions, builders, mocks, architecture tests, integration tests with real
  dependencies (Testcontainers, Aspire, Respawn), Reqnroll end-to-end API tests per environment.
- `azure-iac-modules`: Terraform (azurerm 5.x) and Bicep modules in shared, workload and application layers, with
  service settings that can only be chosen at creation.
- `azure-oidc-pipelines`: secretless deployments from GitHub Actions and Azure DevOps, build once, deploy by SHA.
- `prod-error-triage`: Application Insights / Log Analytics queries, outage vs our bug, one test case per shape.
- `work-like-a-colleague`: how an AI agent works with a person like a senior colleague: intent, ownership, decisions,
  memory of standing rules, clean public output, honest reporting.
