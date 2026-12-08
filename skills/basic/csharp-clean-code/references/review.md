# C# review: fixed order, one aspect at a time

Run it in a fresh session, not the one that wrote the code. Every rule gets a row in the report, including passes,
so skipped checks are visible.

## 1. Scope

```bash
git diff --name-only origin/main...HEAD -- '*.cs' '*.csproj' '*.props' '*.json'
```

## 2. Mechanical checks

```bash
rg -n 'async void' --glob '*.cs'
rg -n '#region' --glob '*.cs'
rg -n 'class \w*(Manager|Helper|Utils|Utility|Common)\b' --glob '*.cs'
rg -n --pcre2 'async Task\S*\s+\w+(?<!Async)\(' --glob '*.cs'
rg -n 'public IEnumerable<' --glob '*.cs'
rg -n '\.Result\b|\.Wait\(\)|GetAwaiter\(\)\.GetResult\(\)' --glob '*.cs'
rg -n 'new HttpClient\(|new ServiceBusClient\(|new BlobServiceClient\(' --glob '*.cs'
rg -n 'IConfiguration \w+[,)]' --glob '*.cs' --glob '!**/Program.cs' --glob '!**/*Extensions.cs'
rg -n 'Log(Information|Warning|Error|Debug)\(\$"' --glob '*.cs'
rg -n '#pragma warning disable|<NoWarn>' --glob '*.cs' --glob '*.csproj'
rg -n 'catch \(Exception\)\s*\{\s*\}' --glob '*.cs'
rg -n 'Version="' --glob '*.csproj'
```

## 3. Clean code

The writing rules from SKILL.md that grep can't see: names, size of methods and classes, parameter count, bool
flags, early return, result types for expected outcomes, comments that explain what instead of why, dead code,
thin wrappers.

## 4. Correctness and performance

- `CancellationToken` passed on everywhere; no fire-and-forget tasks.
- N+1 queries, materializing before filtering (`ToList()` then `Where`), missing `AsNoTracking` on reads,
  loading entities for list screens instead of projecting.
- Clients or senders created per call; DbContext shared across threads or messages.
- Retries on non-idempotent operations; retries stacked across layers.
- Message handlers: idempotent, deliberate settle/retry/dead-letter decision, unique MessageId.

## 5. Security

Authorization on every endpoint and ownership check per resource, input validation at the boundary, DTOs instead of
entities for binding, parameterized SQL, secrets and personal data out of logs and responses, no secrets in config.

## 6. Tests

New behaviour and every fixed bug have tests; names follow `Method_Scenario_ExpectedResult`; each test asserts
something meaningful.

## Report

| # | Rule | Result |
| --- | --- | --- |
| 1 | No `async void` | PASS |
| 2 | Token passed on | 2 findings: `Orders/Create.cs:41`, `Orders/Create.cs:57` |

End with the top three issues to fix first.
