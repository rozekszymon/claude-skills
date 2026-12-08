# Azure Service Bus details

## Entities

- **Queue** for a command with one consumer; **topic + subscription per consumer** for events. Each subscription
  gets its own copy, so a new consumer never touches the publisher.
- Topics, subscriptions and sessions need the **Standard** tier or higher. Basic has queues only.
- Name topics `<domain>.<entity>` and subscriptions after the consuming app. Filter with SQL or correlation filters
  on promoted properties (`Type`, `Target`), not in code.
- Settings that can only be chosen **at creation**: sessions (`requires_session`), duplicate detection and its
  window, partitioning. Decide them in the infrastructure code up front.
- Max delivery count (default 10) moves a message to the dead-letter sub-queue. Dead-lettered messages don't
  expire: monitor and replay them.

## Sessions and ordering

- Session id = the key whose order matters (one project, one employee). Messages in a session are handled in order
  by one receiver at a time; different sessions run in parallel.
- `host.json` controls throughput: `maxConcurrentSessions`, `sessionIdleTimeout`. A short idle timeout (a few
  seconds) stops a receiver from holding an empty session; `maxConcurrentSessions: 1` serializes everything, which is
  sometimes required by a fragile target but caps throughput.
- Retrying inside a session blocks the whole session; for long retries move the event to an inbox table.

## Settlement

- Function triggers auto-complete on success and abandon on exception. For explicit control bind
  `ServiceBusMessageActions` and call `CompleteMessageAsync`, `DeadLetterMessageAsync(reason, description)` or
  `AbandonMessageAsync`.
- Explicit settlement costs a round trip per message; buy throughput back with concurrency, not by switching to
  auto-complete for messages that must be dead-lettered.
- Lock duration must exceed the processing time, or renew it; a lost lock means redelivery and a duplicate.

## Producers

- `MessageId` unique per event (not per batch or run): parallel senders sharing an id get silently dropped by
  duplicate detection.
- Set `CorrelationId`/tracking id and `ContentType = application/json`.
- On `ServiceBusException` after the SDK's retries, return a clear 503 with how many messages were accepted instead
  of an unhandled 500.
- Scheduled delivery (`ScheduledEnqueueTime`) for "do this later" without a timer.

## Throughput

The namespace is rarely the bottleneck; the consumer is. Measure drain rate per instance, then scale with
`maxConcurrentCalls`/sessions and instances. Warm up Consumption/Basic apps before measuring.

## Service Bus, Event Grid or Event Hubs

| Need | Pick | Notes |
| --- | --- | --- |
| Commands and business events that must not be lost, ordering per key, dead-lettering | Service Bus | locks, retries, sessions, DLQ |
| React to Azure resource events or lightweight notifications | Event Grid | push to HTTP/Function, small payloads (signals, not data), retries up to 24 h then dead-letter to Storage, no ordering |
| Telemetry, logs, clickstreams, high volume, replay, many readers | Event Hubs | partitioned log; order per partition key; checkpoint periodically; no per-message DLQ |

All three are at-least-once: idempotent consumers everywhere.

## Messaging libraries

MassTransit, Wolverine or NServiceBus add outbox/inbox, sagas, retries and test harnesses on top of Service Bus.
Check the current license before adopting one (several moved to commercial licenses). If you need neither sagas nor
request/response, the Azure SDK plus the patterns in outbox-inbox.md is enough.
