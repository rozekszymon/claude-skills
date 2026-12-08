---
name: dotnet-api-service
description: Build a new production .NET API service on Azure from an empty repository to a monitored deployment, starting with a discovery interview that sizes environments and monitoring - repository guardrails, vertical-slice architecture, clean C#, security and performance, tests, infrastructure and secretless pipelines. Composite skill that sequences csharp-clean-code, dotnet-architecture, aspnetcore-api-production, dotnet-testing, azure-iac-modules and azure-oidc-pipelines.
---

# .NET API service on Azure (composite)

Use this when starting a new API service, or when bringing an existing one up to production standard. Each phase
names the basic skill that holds the details; load it when the phase starts.

| Phase | Basic skill |
| --- | --- |
| 0. Discovery interview | this skill (references/discovery-interview.md) |
| 1. Repository | `csharp-clean-code` (references/guardrails.md) |
| 2. Shape and first feature | `dotnet-architecture` |
| 3. Features | `csharp-clean-code`, `dotnet-architecture` |
| 4. Production readiness | `aspnetcore-api-production` |
| 5. Tests | `dotnet-testing` |
| 6. Infrastructure and delivery | `azure-iac-modules`, `azure-oidc-pipelines` |

## 0. Discovery interview (before the first commit)

Ask the questions in `references/discovery-interview.md` in one round: business problem, users and tenants,
growth and future features, production traffic and latency target, reliability and data class, deployment
approach, cost per environment, monitoring and alerting, business reporting. Offer defaults. Record the answers as
ADR 0001 and show the sizing table per environment before building. The answers decide:

- the shape (single service, modular monolith) and multi-tenancy (phase 2),
- rate limits, caching and the load test target (phases 4 and 5),
- hosting and SKUs per environment (App Service, Container Apps or Functions; SQL tier) in the environment files,
- alerts, the business dashboard and the custom events the code must emit (phases 4 and 6).

## 1. Repository (day one, before any feature)

- Solution with `Directory.Build.props` (analyzers as errors, nullable), `Directory.Packages.props`,
  `.editorconfig`, `CLAUDE.md` under 100 lines, `.gitignore`, README with run/test commands.
- CI on pull requests from the first commit: build Release with zero warnings, test, publish results.
- Local dependencies with containers (Aspire AppHost or docker compose): database, cache, emulators.

## 2. Shape and the first feature

- Pick the shape with the table in `dotnet-architecture` (usually vertical slices + Domain + Infrastructure; modular
  monolith if several domains).
- Build **one** complete slice end to end (endpoint, validation, handler, domain rule, EF Core mapping, migration,
  result-to-ProblemDetails mapping, unit + integration test). It becomes the template every later slice copies.

## 3. Features

- One folder per use case, its own request/response, explicit validation, errors as values.
- Register each module or feature with `AddXxxFeature`; options validated on start; typed HTTP clients with resilience.
- Domain events + outbox when another module or service must react.

## 4. Production readiness

Run the `aspnetcore-api-production` checklist: security, rate limits, caching only after the queries are fast,
health checks (liveness and readiness), OpenTelemetry to Application Insights, Azure SQL passwordless with retries,
migrations from the pipeline.

## 5. Tests

- Unit tests for domain rules and mappings; integration tests against real dependencies for every endpoint and
  every status code it can return; architecture tests for the boundaries.
- E2E API scenarios per environment after deploy (401, 403, 200 list with paging bounds, 404 with correlation id,
  validation 400, happy-path create/update).
- A load test of the hottest endpoints with the latency target from the decisions.

## 6. Infrastructure and delivery

- Infrastructure as layered modules: shared (monitoring, Key Vault, SQL server or Postgres), workload (plan or
  Container Apps environment), application (the API, its identity, its database and roles).
- Pipelines with OIDC: build once, test, deploy the same artifact to `dev -> tst -> acc -> prd` with approvals,
  migrations before the app, E2E after.

## Done when

The template slice and the first real features run in `acc` behind the production checklist, every test layer is
in CI, and a fresh clone builds and tests with one command.
