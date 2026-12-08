# Dependency registration, configuration and outbound clients

## Lifetimes

| Lifetime | Use for | Never |
| --- | --- | --- |
| Singleton | stateless services, SDK clients (`ServiceBusClient`, `ServiceBusSender`, `TableServiceClient`, `BlobServiceClient`), caches, `JsonSerializerOptions` | holding a scoped service (DbContext, per-request state) |
| Scoped | DbContext, unit-of-work state, per-request or per-message services | resolving from the root provider outside a scope |
| Transient | lightweight stateless helpers, delegating handlers | disposable heavy objects created in loops |

- Build the provider with `validateScopes: true` (and `ValidateOnBuild`) in development and tests: it catches
  captive dependencies at startup.
- Background workers and message handlers create **one scope per unit of work** (`IServiceScopeFactory`), so each
  message gets its own DbContext.
- Multi-tenant data access resolves the tenant's connection inside the scope; a singleton or cached tenant context
  leaks one tenant's data to another.

## Program.cs reads as a list of features

```csharp
var builder = FunctionsApplication.CreateBuilder(args);   // or WebApplication.CreateBuilder(args)

builder.Services
    .AddPlatformDefaults(builder.Configuration)          // logging, telemetry, health checks, Azure clients
    .AddOrdersFeature(builder.Configuration)
    .AddInvoicesFeature(builder.Configuration);

await builder.Build().RunAsync();
```

- Each feature folder has `Extensions/ServiceCollectionExtensions.cs` with one `AddXxxFeature` method that
  registers its services, mapper, options and clients. Adding a feature is one line in `Program.cs`.
- Cross-cutting setup (configuration sources, logging and OpenTelemetry, health checks, Azure clients, auth)
  lives in **one shared bootstrap extension** that every app in the organisation uses, ideally in an internal
  package. Apps then configure it with an options object instead of copying 200 lines of startup code.
- For many handlers of the same shape, register by assembly scanning against a marker interface, so a new slice
  needs no DI change.

## Keyed services

- Use keyed registrations (`AddKeyedSingleton`, `[FromKeyedServices("orders")]`) when the same type is needed with
  different configuration: one `ServiceBusSender` per topic, the same API client interface for two tenants.
- Keys are constants, never inline strings. Registering the same unkeyed type twice is a bug; fail fast on it.

## Options

```csharp
services.AddOptions<OrdersOptions>()
    .Bind(configuration.GetSection(OrdersOptions.Section))
    .ValidateDataAnnotations()        // or a custom IValidateOptions<T>
    .ValidateOnStart();
```

- `IOptions<T>` for values fixed at startup; `IOptionsSnapshot<T>` (scoped) for per-request freshness;
  `IOptionsMonitor<T>` in singletons and background services (`CurrentValue`, `OnChange`, which can fire twice).
- Never inject `IConfiguration` into services, and never read a required setting inside a handler constructor:
  missing settings must fail at startup, not on the first message at 3 a.m.
- Configuration keys use `Section:Key` in code and `Section__Key` in app settings / environment variables.
- Sources in order: `appsettings.json`, `appsettings.{Environment}.json`, user secrets (development only),
  Azure App Configuration (optional), Key Vault (secrets as `Section--Key`), environment variables.

## Outbound HTTP clients

- Always through `IHttpClientFactory`: typed clients or Refit interfaces. Base address from options.
- Authentication in a **delegating handler** that gets tokens from a token store (client credentials against
  Microsoft Entra or another OAuth2 endpoint) and caches them until shortly before expiry. Validate the token
  endpoint configuration at registration time.
- Add an API Management subscription key or other static headers in the same handler, from configuration.
- Each logical downstream API gets its own client type (or a keyed registration), its own options and its own
  handler chain.
- Development-only request/response logging handler; never log bodies with personal data or tokens in production.
- Check `IsSuccessStatusCode` / `IApiResponse.IsSuccessful` **and** that the content deserialized; a success code
  with an empty body is a failure.

## Resilience

- Start with the standard resilience handler (`AddStandardResilienceHandler`): rate limiter, total timeout, retry,
  circuit breaker, attempt timeout. Tune it instead of building your own.
- Retry only transient failures (network errors, 408, 429, 5xx), with exponential backoff and jitter, 3-5
  attempts. Total timeout around 30-60 s, attempt timeout around 10 s, so one slow attempt can't eat the budget.
- Circuit breaker counts 5xx as failures and needs a minimum throughput before it opens.
- Don't retry non-idempotent calls (payments, creates without an idempotency key).
- Retries that stack across layers (SDK, HTTP handler, message redelivery) multiply: decide which layer owns them.

## Azure SDK clients

```csharp
services.AddAzureClients(clients =>
{
    clients.UseCredential(new DefaultAzureCredential());
    clients.AddServiceBusClientWithNamespace(options.ServiceBusNamespace);
    clients.AddTableServiceClient(options.TableServiceUri);
    clients.AddBlobServiceClient(options.BlobServiceUri);
});
```

- Managed identity in Azure, developer login locally. No connection strings with keys.
- One `ServiceBusSender` per destination, created once (keyed singleton). Senders are thread-safe.
