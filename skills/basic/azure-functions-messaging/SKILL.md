---
name: azure-functions-messaging
description: Build .NET integrations on Azure Functions (isolated worker) and Azure Service Bus - project and function structure, publisher and subscriber apps, a CloudEvents-style message envelope, topics, subscriptions and sessions, settlement and dead-lettering, idempotency, the outbox and inbox (stored retry) patterns, batching, health checks and end-to-end tracking. Also when to pick Event Grid or Event Hubs instead.
---

# Azure Functions and Service Bus integrations

Use this when building or changing an integration between systems on Azure: a Function App that publishes events
from a source system, one that subscribes and writes to a target system, or the messages between them.

References:

- [references/outbox-inbox.md](references/outbox-inbox.md): getting events out reliably (outbox, high-water mark)
  and processing them reliably (inbox / stored retry with ordering per group).
- [references/service-bus.md](references/service-bus.md): entity design, sessions, settlement, duplicate
  detection, host.json, and Event Grid / Event Hubs / Service Bus choice.

## 1. Shape of an integration

```text
source system --> [Publisher Function App] --> topic <system>.<entity>  --> subscription per consumer
                                                                         --> [Subscriber Function App] --> target system
                                                                              (or a System API in front of it)
```

- **Publisher** app: reads changes from the source (timer + high-water mark, webhook, or change feed), maps them to
  the canonical model and publishes one event per entity change.
- **Subscriber** app: one subscription per topic it needs, stores and processes events, calls the target system
  through a typed client (often a "System API" that hides the target's quirks and auth).
- A **canonical model** package holds the shared message contracts, versioned (`V1`, `V2`); breaking changes get a
  new version and a new topic or type, never an in-place change.
- Synchronous calls only where the caller needs an answer now; everything else goes through messaging.

## 2. Project layout (isolated worker, .NET 8+)

```text
src/<App>/
  Program.cs                      bootstrap + list of AddXxxFeature() calls
  host.json                       telemetry mode, Service Bus and logging settings
  Features/<Entity>/
    <Entity>Function.cs           triggers only: thin, no business logic
    <Entity>Service.cs            the work: map, call target, return results
    <Entity>Mapper.cs             canonical model -> target model, pure and unit tested
    Models/                       feature-local models
    Extensions/ServiceCollectionExtensions.cs   AddXxxFeature()
  Configuration/                  options classes and constants (topic, subscription, table names)
```

- **One function per task**: a trigger method receives, stores or dispatches; the service does the work. Functions
  take dependencies through the primary constructor and the `CancellationToken` from the trigger.
- Names of topics, subscriptions, tables and CRON settings are constants or `%AppSetting%` bindings, never inline.
- Timers use `%XxxTimerCronExpression%` from settings; `RunOnStartup = true` only under `#if DEBUG`.
- `Program.cs` uses one shared bootstrap for configuration (Key Vault, App Configuration), logging and OpenTelemetry,
  health checks and Azure clients, then registers features. See csharp-clean-code references/dependency-injection.md.
- `host.json`: `"telemetryMode": "OpenTelemetry"`, log level `Warning` by default and `Information` for `Host` and
  `Function`, sampling that never drops requests or exceptions you alert on.

## 3. The message envelope

Every event uses one envelope (CloudEvents-like) with the payload in `Data`:

| Field | Meaning |
| --- | --- |
| `Id` | unique per event; also the Service Bus `MessageId` |
| `Type` | `<entity>.<action>` such as `project.changed`, used by subscription filters |
| `Source` / `Target` | system names from a fixed list (validated, not free text) |
| `Subject` | the business key the event is about |
| `DataVersion` | contract version of `Data` |
| `ShortEventType` | `created`, `changed`, `deleted` |
| `TrackingId` | end-to-end id across all hops; reuse the incoming one, else the current trace id |
| `Time` | UTC creation time |

- Validate the envelope before sending (known systems, known event type, version) and fail fast on a bad one.
- Promote `Type`, `Source`, `Target`, `TrackingId` to application properties so subscriptions can filter with SQL
  or correlation filters and logs can correlate without reading the body.
- Session id = the business key that needs ordering (`Subject`), so changes to one entity are processed in order.

## 4. Publishing

- One `ServiceBusSender` per topic, registered once as a keyed singleton; a small sender service builds the envelope,
  sets `MessageId`, `SessionId`, `CorrelationId`/`TrackingId`, logs a structured "sent" line and sends.
- Optional de-duplication of identical payloads within a short window: hash the payload (excluding volatile fields
  such as modified-at) and skip if the same hash was sent for that key recently. An in-memory cache doesn't survive
  restarts; Service Bus duplicate detection on `MessageId` is the durable layer.
- Batch sends (`CreateMessageBatchAsync`, flush when full) for bulk exports.
- If the event comes from your own database write, use an **outbox** (references/outbox-inbox.md). If it comes from
  polling a source system, store a **high-water mark** and advance it only after the publish succeeded.

## 5. Subscribing

- Messages are delivered **at least once**: every handler is idempotent (upsert by business key, compare versions or
  timestamps, or record processed ids).
- Decide per failure: transient -> throw or return a retryable result; can never succeed (malformed, unknown type,
  validation) -> dead-letter with a reason; success -> complete. Never retry a poison message to max delivery count.
- When the target system is slow, rate-limited, wants batches, or must not receive out-of-order updates, **don't
  call it from the trigger**: store the event in an inbox table and process it from a timer (references/outbox-inbox.md).
- Group work per target partition (company, tenant) and run groups in parallel with a bounded degree of parallelism;
  return one result per event so one bad record doesn't fail the batch.
- Treat a target API's 4xx as a data problem (not retryable, log with the entity id) and 5xx/timeouts as retryable;
  write that rule down per client because APIs differ.

## 6. Health, logging and tracking

- Health endpoints (`/health`, `/healthdetails`, behind auth) check Key Vault secrets the app needs, each table, each
  Service Bus subscription and each downstream API's health URL. Publish results to Application Insights periodically
  and log only on status change.
- One structured log line per event step (received, postponed, processed, skipped, failed, dead-lettered) with
  `TrackingId`, event id, entity type, source and target system. Dashboards and alerts query these fields.
- Enable the Azure SDK activity sources in OpenTelemetry so traces continue through Service Bus.
- Alert on dead-letter count > 0, inbox rows with exhausted retries, and age of the oldest unprocessed row.

## 7. Done when

Handlers are idempotent, every failure path is a deliberate retry/dead-letter/skip, there is a health check for
each dependency, an end-to-end test sends a real message through dev, and the dead-letter and retry alerts exist.
