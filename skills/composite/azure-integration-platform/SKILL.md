---
name: azure-integration-platform
description: Build a complete Azure integration platform end to end, starting with a discovery interview (business problem, subscribers, traffic, growth, deployment, cost per environment, monitoring, business reporting) - layered Terraform or Bicep infrastructure, secretless pipelines, .NET publisher and subscriber Function Apps on Service Bus with outbox and inbox, tests per environment and production triage. Composite skill that sequences the basic skills azure-iac-modules, azure-oidc-pipelines, azure-functions-messaging, csharp-clean-code, dotnet-testing and prod-error-triage.
---

# Azure integration platform (composite)

Use this when the job is bigger than one module or one function: connecting systems through Azure from an empty
subscription to a monitored production flow. This skill only orders the work and fixes the decisions between the
parts; the details live in the basic skills it names. Load each basic skill when its phase starts.

| Phase | Basic skill |
| --- | --- |
| 0. Discovery interview | this skill (references/discovery-interview.md) |
| 1. Decisions | this skill |
| 2. Infrastructure | `azure-iac-modules` |
| 3. Pipelines | `azure-oidc-pipelines` |
| 4. Function Apps and messages | `azure-functions-messaging`, `csharp-clean-code` |
| 5. Tests | `dotnet-testing` |
| 6. Go-live and operations | `prod-error-triage`, `aspnetcore-api-production` (for any HTTP API) |

## 0. Discovery interview (before anything is built)

Ask the questions in `references/discovery-interview.md` in one round: business problem, number of systems,
users and subscribers, growth and new flows, production traffic and peaks, reliability and data, deployment
approach, cost per environment, monitoring and alerting, business reporting. Offer a default for each so the person
can answer fast. Record the answers as ADR 0001 and show the sizing table per environment (small SKUs and a shared
subscription for dev/test, production-grade for acc/prd) before writing any module. The answers decide:

- which flows exist and their volumes (input for phase 1),
- SKUs and settings per environment (Service Bus tier, plan type, SQL tier, retention) in the environment files,
- the alert list and who receives it, and whether the business gets its own workbook (phases 2 and 6),
- which parts of the basic skills apply (Terraform or Bicep, GitHub Actions or Azure DevOps, outbox or inbox).

## 1. Decisions (write them down first, as ADRs)

- **Flows:** list every source -> target flow with entity, direction, trigger (change event, polling, schedule),
  volume per day and peak, ordering needs (per which key), latency target.
- **Contracts:** one canonical model per entity, versioned, in a shared package. Topic per entity:
  `<domain>.<entity>`; one subscription per consuming app.
- **Per flow:** outbox (own DB), high-water mark (polling a source you don't own), or event from the source system.
  On the target side: process in the trigger, or stored inbox with timer retries (slow, throttled, batch, ordered).
- **Environments:** `dev -> tst -> acc -> prd` with the sizing table from phase 0: dev/test small and cheap in a
  shared subscription, production SKUs only in `acc`/`prd`.
- **Identity:** managed identity per app, deployment identity per environment, no secrets except third-party
  credentials in Key Vault.

## 2. Infrastructure (azure-iac-modules)

Build in this order, each layer a composite module with a mocked plan test:

1. **Shared layer** (once per environment): Log Analytics + Application Insights, Service Bus namespace (Standard+)
   with all topics, shared Key Vault, deployment identity, optionally API Management.
2. **Workload layer:** resource group and App Service plan per workload.
3. **Application layer** (per Function App): its resource group, the app on the workload plan, storage with the
   inbox/retry and state tables, own Key Vault if needed, its **own subscriptions** (sessions and duplicate
   detection decided here, they can't change later), least-privilege roles: Data Receiver on its subscriptions,
   Data Sender on the topics it publishes to, Table Data Contributor on its tables, Secrets User on its vault.
4. App settings by identity: `ServiceBus__fullyQualifiedNamespace`, `TableStorage__ServiceUri`, Key Vault references.

## 3. Pipelines (azure-oidc-pipelines)

- One infra pipeline (plan -> approval -> apply the saved plan) and one app pipeline per Function App (build once,
  test, deploy the same zip to every environment), all OIDC.
- App deploy reads resource names from infra outputs; nothing hard-coded.
- E2E test stage runs after each environment's deploy (step 5).

## 4. Function Apps (azure-functions-messaging + csharp-clean-code)

- One shared bootstrap for all apps (configuration, logging/OpenTelemetry, health checks, Azure clients), then
  `AddXxxFeature()` per entity.
- **Publisher app** per source system: timer + high-water mark or outbox relay -> canonical model -> sender service
  (envelope, MessageId, SessionId = business key, tracking id).
- **Subscriber app** per target system: subscription trigger -> inbox table -> process now or postpone -> timer for
  retries with backoff, supersede older events, batch where the target wants it -> typed client to the target (or a
  System API in front of it).
- Health endpoint per app covering every topic subscription, table, Key Vault secret and downstream API.

## 5. Tests (dotnet-testing)

- Unit: mappers (every field, every enum value), services (success, retryable failure, non-retryable failure,
  partial batch), inbox state transitions.
- Infrastructure: mocked `terraform test` for every environment; assert role scopes exist on topic/subscription IDs.
- Integration: Service Bus emulator or a dev namespace, Azurite for tables.
- E2E per environment after deploy: send a real message per flow, assert it arrives in the target (or the inbox row
  reaches Completed) within a timeout; API baseline scenarios for any HTTP API.
- Load: push a realistic peak (for example 10,000 messages) and measure drain rate per instance before go-live.

## 6. Go-live and operations (prod-error-triage)

- Alerts: dead-letter count > 0, inbox rows with exhausted retries, oldest unprocessed inbox row age, Function
  failures, health check Unhealthy.
- A dashboard per flow from the structured logs: received, processed, retried, skipped, failed, by tracking id.
- Runbook: how to replay a dead-lettered message, re-enable a failed inbox row, and trace one event end to end.

## Done when

Every flow from the decision list runs in `acc` with E2E tests green, load measured, alerts firing in a test, and
the runbook tried once by someone who didn't build it.
