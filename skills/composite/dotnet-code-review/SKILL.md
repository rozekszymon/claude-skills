---
name: dotnet-code-review
description: Review a .NET pull request completely in one pass order - scope, guardrails, clean code, architecture, messaging, API security and performance, tests, infrastructure and pipelines - with a findings table. Composite skill that combines the review parts of csharp-clean-code, dotnet-architecture, azure-functions-messaging, aspnetcore-api-production, dotnet-testing, azure-iac-modules and azure-oidc-pipelines.
---

# .NET code review (composite)

Use this to review a pull request or a branch in a .NET + Azure codebase. Run it in a **fresh session**, not the
one that wrote the code. Go through the passes in order, one aspect at a time, and only the passes the diff touches.

## Before the passes: context questions

A review needs the same context a build does, in short. If the PR, issue or ADRs don't answer it, ask in one
round before reviewing (and accept "use defaults"):

1. What business problem does this change solve, and what breaks for users if it is wrong?
2. Production traffic on the touched paths (requests or messages per second at peak) and the latency target.
3. Data touched: personal or regulated? Can this change lose or duplicate data?
4. How it ships: feature flag, migration, which environments, rollback plan.
5. Cost: does it add resources or move to a bigger SKU, and in which environments?
6. Monitoring: which alert or dashboard will show if this change misbehaves in production?

The answers set the severity: a missing idempotency check on a 10-message-a-day admin flow is a should-fix; on a
peak-hour order flow it is a must-fix.

## Pass 0: scope

```bash
git diff --stat origin/main...HEAD
git diff --name-only origin/main...HEAD
```

Note which areas changed: C#, Function triggers or messages, HTTP endpoints, EF Core/migrations, tests, Terraform or
Bicep, pipelines. Read the PR description and linked issue: what should this change do?

## Pass 1: build and guardrails (csharp-clean-code references/guardrails.md)

- Builds with zero warnings; no new `#pragma warning disable`, `NoWarn` or lowered analyzer severity.
- No package versions in `.csproj`; new packages justified and current.

## Pass 2: clean code (csharp-clean-code references/review.md)

Run the grep checks, then the writing rules grep can't see. One row per rule in the report.

## Pass 3: architecture (dotnet-architecture)

- Code in the right slice or module; no reach into another module's internals or tables.
- Entities protect their rules; handlers don't duplicate them.
- Errors as values for expected outcomes; one mapping to HTTP.
- New abstraction earns its place (third use, hides real complexity); no new base handler hierarchies.

## Pass 4: messaging, if triggers or messages changed (azure-functions-messaging)

- Handler idempotent; deliberate complete / retry / dead-letter per failure type.
- `MessageId` unique per event, `SessionId` = ordering key, tracking id propagated.
- Contract change is backward compatible or versioned.
- Outbox / inbox used where the flow needs it; new subscription settings (sessions, duplicate detection) also in
  the infrastructure code.

## Pass 5: API security and performance, if endpoints or queries changed (aspnetcore-api-production)

- Authorization policy and ownership check on every new endpoint; DTO binding; validation; limits.
- Queries: projection, `AsNoTracking`, no N+1, pagination, indexes for new filters; migrations reversible and
  safe for existing data.

## Pass 6: tests (dotnet-testing)

- New behaviour and the fixed bug have tests that would fail without the change; names
  `Method_Scenario_ExpectedResult`; one behaviour per test; integration test for new queries and endpoints;
  E2E scenario for a new API.

## Pass 7: infrastructure and pipelines, if changed (azure-iac-modules, azure-oidc-pipelines)

- Plan-time-safe `count`/`for_each`, least-privilege roles on resource IDs, no secrets or IDs in code, docs
  regenerated, mocked tests extended.
- Pipelines: OIDC, apply of the reviewed plan, same artifact promoted.

## Report

| Pass | Result | Findings (file:line) |
| --- | --- | --- |
| 1 Guardrails | PASS | |
| 2 Clean code | 3 | `Orders/Create.cs:41` token not passed on ... |

Then: **must fix** (correctness, security, data loss), **should fix** (maintainability), **nits** (optional). End
with a one-line verdict: approve, approve with fixes, or request changes.
