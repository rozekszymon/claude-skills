# Outbox and inbox patterns

Messaging is at-least-once and systems fail between steps. These two patterns close the gaps on both ends.

## Outbox: never lose an event you meant to publish

**Problem (dual write):** the service saves to its database and then sends to Service Bus. If the process dies or
the broker is down in between, the data changed but nobody hears about it. Sending first and saving second has the
opposite bug.

**Pattern:**

1. In the **same database transaction** as the business change, insert the event into an `Outbox` table
   (`Id`, `Type`, `Payload`, `OccurredAt`, `ProcessedAt`, `Attempts`, `Error`).
2. A relay (timer function, hosted service) reads unprocessed rows in order, publishes them with `MessageId = Id`,
   and marks them processed. Use row locking (`FOR UPDATE SKIP LOCKED` / `READPAST`) or a lease when several
   instances run the relay.
3. Retry failed publishes with backoff; alert on rows older than a threshold.
4. Delete or archive processed rows on a schedule.

Notes:

- Delivery stays at-least-once (the relay can publish and crash before marking), so consumers must be idempotent.
  Service Bus duplicate detection on `MessageId` removes most repeats inside its window.
- With EF Core, add outbox rows in a `SaveChanges` interceptor from domain events raised by entities, so handlers
  can't forget it. With a messaging library (MassTransit, Wolverine, NServiceBus) use its outbox and make sure you
  publish through the API it intercepts.
- **Polling a source you don't own** is the same problem: keep a **high-water mark** (last run number, last
  modified timestamp, continuation token) per partition in a table, read the next batch after it, publish, and only
  then advance the mark. Loop until a batch comes back smaller than the batch size.

## Inbox: process each event once, in order, with stored retries

**Problem:** the subscriber's call to the target fails (target down, throttled, bad data, a dependency not there
yet). Relying on Service Bus redelivery alone retries too fast, loses ordering under sessions with retries, and gives
you no place to see or replay failures.

**Pattern (stored inbox with retry state):**

1. The trigger **stores** each received event in an inbox table: partition key = group id (session id / business
   key), row key = event id, plus payload, tracking id, source/target system, `ProcessCount`, `ShouldProcess`,
   `Succeeded`, `NextRetryAt`, `ErrorMessage`, timestamps. Then it completes the message.
2. **Fast path:** if the group has no pending rows, process the event immediately. If it has pending rows, only store
   it (postpone), so a newer change never overtakes an older failed one.
3. A **timer** processes pending rows: ordered by creation time, grouped by group id, groups in parallel, rows in a
   group sequentially. Skip groups whose `NextRetryAt` is in the future.
4. On failure set `NextRetryAt = now + baseDelay * factor^(failures-1)` (exponential backoff) and keep the error.
   After `MaxRetries`, set `ShouldProcess = false` and alert; a human fixes data and re-enables the row.
5. **Supersede:** for "latest state wins" entities, when a group has several pending rows, process only the newest
   and mark older ones skipped; also skip a row when a newer row for the same key already succeeded.
6. **Batch targets:** the timer can hand the target a batch (for example 200 rows, grouped per company) and get back
   one result per event, so each row is marked success or retryable independently.
7. Rows are idempotency records too: an event id that already succeeded is skipped on redelivery.
8. A retention job deletes rows older than N days (90 is a common default), driven by configuration per table.

Derive the state from the flags so dashboards stay simple:

| State | Rule |
| --- | --- |
| New | should process, not succeeded, 0 attempts |
| Retrying | should process, not succeeded, > 0 attempts |
| Completed | succeeded after 1 attempt |
| Resolved | succeeded after > 1 attempt |
| Skipped | superseded or deliberately not processed |
| Failed | not succeeded, retries exhausted |

Table Storage (or Cosmos DB Table API) is enough for this: partition per group gives cheap per-group queries.
Log every state change with the tracking id so one query shows an event's whole life.

## Choosing

| Situation | Use |
| --- | --- |
| Your service writes to its own DB and must publish | outbox |
| You poll a system you don't own | high-water mark per partition |
| Target is fast, idempotent and order doesn't matter | process in the trigger, rely on redelivery + dead-letter |
| Target is slow, throttled, batch-oriented, or order per key matters | stored inbox with timer retries |
| Several services must stay consistent | saga with compensating actions, not distributed transactions |
