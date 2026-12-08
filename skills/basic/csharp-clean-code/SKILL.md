---
name: csharp-clean-code
description: Write and review C#/.NET code - build-enforced guardrails (analyzers as errors, nullable, central packages, .editorconfig), clean-code rules, dependency registration per feature, options, typed HTTP clients with OAuth and resilience, error handling with Result types, logging, and a fixed review order with grep checks. Use for any C# work; pair with dotnet-architecture for structure and azure-functions-messaging for Functions and Service Bus.
---

# Clean C# / .NET

Use this for any C# work: new code, refactoring or review.

**Overriding rule: a standard enforced by the build beats a standard described in a prompt.** Prompt rules get
diluted as the context fills with file reads and build output; a compile error gets fixed before anyone sees the
diff. So check and complete the guardrails first, then write code. When a repository's existing code disagrees
with this skill, mirror the repository and say so in one line.

References (open when the task needs them):

- [references/guardrails.md](references/guardrails.md): `Directory.Build.props`, `Directory.Packages.props`,
  `.editorconfig`, analyzers, what goes in `CLAUDE.md`.
- [references/dependency-injection.md](references/dependency-injection.md): lifetimes, per-feature registration,
  keyed services, options, typed and Refit clients with OAuth, resilience, Azure SDK clients.
- [references/review.md](references/review.md): the review order, grep checks and report format.

## 1. Before writing

1. Guardrails exist (see references/guardrails.md). Propose a missing file in its own commit, never mixed with logic.
2. Find an existing file that does the same kind of thing (an endpoint, a function, a handler) and use it as the
   template. Examples define the style better than prose.
3. Plan first, then code. Separate the design step from the implementation step.

## 2. Writing rules

**Types and shape**

1. `internal sealed` by default; `public` only for contracts other assemblies use.
2. `record` (or `record struct` for small value DTOs) for DTOs, messages and commands; file-scoped namespaces;
   primary constructors for dependencies.
3. Each feature has its own request and response models. Never bind requests onto database entities.
4. Return materialized data as `IReadOnlyList<T>`/`IReadOnlyCollection<T>`, empty instead of `null`.
5. Entities protect their state: private setters, factory methods, explicit transition methods
   (`order.Cancel(reason)`), so rules can't be bypassed from a service.

**Naming and readability**

6. Classes are nouns, methods are verbs, booleans read positively (`isActive`, not `isNotDisabled`).
7. No `Manager`, `Helper`, `Utils`, `Common`: name by one responsibility; small things become extension methods
   grouped by the type they extend.
8. Early return and guard clauses; at most about two nesting levels; no `else` after `return`.
9. No magic numbers or strings: constants, enums or options. A constant that was agreed with the business gets a
   one-line comment saying so.
10. At most about three parameters; group the rest into a request object. **No bool flag parameters**:
    `Send(msg, true)` becomes two methods.
11. Comments say *why*, never *what*. Extract a complex expression into a well-named method instead of commenting it.
    No commented-out code, no `#region`.
12. Braces always, even for one-line `if`.

**Async and resources**

13. Never `async void`; `Async` suffix; no `.Result`, `.Wait()` or `GetAwaiter().GetResult()`.
14. Every async method takes a `CancellationToken` and passes it to every call (HTTP, SDKs, EF Core). In Azure
    Functions take it from the function parameters.
15. `using`/`await using` for everything disposable. Parallel work with `Parallel.ForEachAsync` and a bounded degree
    of parallelism, results collected in thread-safe collections.

**Errors**

16. Expected business outcomes (not found, invalid, conflict, unsupported) are **values**: `Result<T>` or, on
    C# 15+, a union of outcome types. Exceptions are for the unexpected. One central place maps outcomes to HTTP
    status codes / `ProblemDetails`.
17. Fail loudly and early: validate configuration at startup (`ValidateOnStart`), validate input at the boundary,
    never swallow an exception and report success.
18. In message handlers decide deliberately per failure: retry (throw / retryable result), dead-letter (never
    succeeds) or complete. See azure-functions-messaging.

**Dependencies and configuration** (details in references/dependency-injection.md)

19. Register each feature in one `AddXxxFeature(this IServiceCollection, IConfiguration)` extension next to the
    feature; `Program.cs` reads as a list of features.
20. Inject `IOptions<T>`/`IOptionsSnapshot<T>`/`IOptionsMonitor<T>`, never `IConfiguration` into services.
21. Outbound HTTP through `IHttpClientFactory` (typed clients or Refit) with a resilience handler; auth headers
    via a delegating handler. One `ServiceBusClient`, `TableServiceClient`, `BlobServiceClient` per app, registered
    once with `AddAzureClients` and `DefaultAzureCredential`. Never `new HttpClient()` or an SDK client per call.
22. No interface for a single implementation just for DI. Keep one for external clients that tests stub, for a
    second implementation, or for a contract between modules.

**Mapping, logging, secrets**

23. Manual mapping in static extension methods or a small mapper class per feature; no AutoMapper.
24. Structured logging with message templates (`"Posted {Count} entries for {EntityId}"`), never string
    interpolation in log calls; `[LoggerMessage]` source-generated methods on hot paths. Every log line carries
    the correlation or tracking id. No secrets or personal data in logs, responses or exceptions.
25. No secrets in code or committed config: Key Vault references, managed identity, user secrets locally.

**Size**

26. Write the least code that solves the problem. Delete unused code. Every abstraction must hide real complexity;
    a thin wrapper that only forwards calls is removed.

## 3. Work loop

1. After every change: `dotnet build` with zero warnings, then `dotnet test`. Fix analyzer findings; never silence
   them with `#pragma` or `NoWarn` without a comment giving the reason. If a rule doesn't fit, propose an
   `.editorconfig` change with the reason.
2. Every bug fix gets a test that fails without the fix (see dotnet-testing).
3. Keep pull requests small and the commit message about *why*.
4. Review in a **fresh session** with references/review.md: the author session defends its own choices.
