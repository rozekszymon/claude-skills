---
name: prod-error-triage
description: Diagnose and fix a recurring production error in an Azure app from evidence - query Application Insights / Log Analytics, split the failure into its shapes, decide outage vs our bug, fix each shape and prove it with one test case each.
---

# Production error triage (Azure Application Insights)

Use this when an API, Function App or integration fails in production (a red E2E dashboard, a 500 report,
alerts) and the stack trace alone doesn't explain it.

## 1. Query the logs

Workspace-based Application Insights store telemetry in Log Analytics tables: `AppRequests`, `AppDependencies`,
`AppTraces`, `AppExceptions`. Query the workspace, not the classic App Insights API:

```bash
az rest --method post --resource "https://api.loganalytics.io" \
  --url "https://api.loganalytics.io/v1/workspaces/<workspace-customer-id>/query" \
  --body '{"query": "AppExceptions | where TimeGenerated > ago(1d) | summarize count() by OuterMessage"}'
```

Wrap that in a small script that takes `<env> "<KQL>"` and caches the workspace id per environment, so every
query is one line. Read-only access (Log Analytics Reader) is enough.

KQL traps:

- A shared workspace holds every app, the gateway and the CDN: always filter `AppRoleName has '<app>'`.
- `first`, `last` and `kind` are reserved words: don't use them as column aliases (`t0 = min(TimeGenerated)`).
- Over REST, write datetimes as ISO: `datetime(2026-10-22T05:00:00Z)`.
- Function apps with the host in OpenTelemetry mode put the function name in `Properties['faas.name']`;
  `Name` holds it only for timers. Group by `fn = coalesce(tostring(Properties['faas.name']), Name)`.

## 2. Measure before touching code

For a fixed window (e.g. 30 days): total failures, distinct affected entities, first and last occurrence,
grouped by exception type and top frame. One symptom ("500 on GET /x") often hides several shapes.

```kusto
AppExceptions
| where TimeGenerated > ago(30d) and AppRoleName has '<app>'
| summarize n = count(), entities = dcount(tostring(Properties['<EntityId>'])),
            t0 = min(TimeGenerated), t1 = max(TimeGenerated)
  by ExceptionType, OuterMessage
| order by n desc
```

## 3. Find the cause

1. **Real message:** group exceptions by `OuterMessage`; dashboards and alerts often truncate it.
2. **Failing dependency:** `AppDependencies | summarize count() by Success, ResultCode, Name`.
3. **One full operation:** take a failed `OperationId` and expand it across
   `union AppRequests, AppTraces, AppExceptions, AppDependencies`. Compare the full URLs (`Data`) of failing and
   succeeding calls before you blame the other system.
4. **Their outage or our bug:** build a timeline (`project TimeGenerated, Success, ResultCode, Data`).
   A continuous window of only failures across many endpoints is a provider outage; failures mixed with
   successes point at our data, encoding or configuration.
5. **Hidden config changes:** every app-settings write restarts the host. Look for
   `AppTraces | where Message has_any ('Stopping JobHost', 'Host started')`.

## 4. Fix the meaning, not the line

- For each shape, find the data state behind it (`null` external id, an enum value like `None`, empty list).
  Often they share one domain meaning, such as "not linked yet".
- Handle that case where the data is read, return an explicit "absent" result, and map it at the edge to the
  right status (`404`/`409`, not `500`). Log one **warning** that names the entity.
- Don't swallow unknown exceptions; only the shapes you explained become "absent".

## 5. Prove it and report

- One parameterized test case per shape (`[Theory]`, `parametrize`, table test) plus the happy path.
- After release, run the same query again.
- Report: `<N> failures in <days> days on <M> entities (<a> TypeA + <b> TypeB); fix <lines> lines +
  <k> test cases; <tests> tests green; after release: <count>.` Keep customer and entity names out of anything public.
