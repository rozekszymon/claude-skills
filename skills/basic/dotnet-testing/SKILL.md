---
name: dotnet-testing
description: Write .NET tests that catch real bugs - xUnit unit tests (naming, Arrange-Act-Assert, one behaviour per test, mocks, Theory), architecture tests, and BDD end-to-end API tests (Reqnroll) that run per environment after every deploy.
---

# Testing .NET services

Use this when writing or reviewing tests for a .NET API, Azure Function or integration.

## 1. Unit tests (xUnit)

- **Name** every test `Method_Scenario_ExpectedResult`, so it reads like a sentence:
  `GetByIdAsync_WhenIdIsUnknown_ReturnsNotFound`, `UpsertAsync_WhenTypeIsUnsupported_ReturnsError`.
  All three parts are required; `GetAsync_Test` or `AddClient_DerivesEndpoint` (no scenario) fail review.
- **Arrange / Act / Assert** with those three comments. Large setup goes into a builder or helper.
- **One behaviour per test.** A test that checks the call, the log line and the message body is three tests.
- **`[Theory]` + `[InlineData]`** (or `[MemberData]`) when one behaviour has several inputs; one row per
  production failure shape you fixed.
- **Every bug fix gets a test that fails without the fix.**
- **Builders** (`new OrderBuilder().WithStatus(Paid).Build()`) for objects in Arrange, so a test shows only the
  values that matter to it.
- **Test data:** realistic but fake (`jane.doe@example.com`, a plausible name, code or GUID), never gibberish
  like `asdf`, never production data. Expected values live in the test or in named constants.
- **Mocks** (Moq or NSubstitute, whichever the repo uses): suffix fields with `Mock`
  (`_ordersClientMock`), verify calls on injected services explicitly (`Verify(..., Times.Once)`), and only mock
  what you own an interface for (external API clients, clock, ID generator).
- Verify logging only where the log line is the behaviour (an alert depends on it); verify `ILogger.Log` with
  `It.IsAny` matchers and the expected level, not the formatted text.
- Mock a failed HTTP client call through the client library's response abstraction (for Refit: an
  `IApiResponse` with `IsSuccessStatusCode = false`, a `StatusCode` and an `ApiException`), not by throwing a
  random exception.
- Cover business logic, mappings and error paths. 100% coverage is not the goal; a test that asserts nothing is
  worse than no test. Read every generated test before you accept it.

## 2. Architecture tests

Encode structure rules as tests (NetArchTest or ArchUnitNET): domain doesn't reference infrastructure, handlers
are `sealed`, no project references the API host. They fail the build the moment someone breaks a boundary.

## 3. Integration tests with real dependencies

Integration tests catch what mocks can't: LINQ that doesn't translate, missing includes, constraints, serialization,
middleware order, auth.

- Real dependencies in containers (Testcontainers: PostgreSQL/SQL Server, Redis, Azurite, Service Bus emulator), or
  an env var such as `TEST_DATABASE_URL` that enables the test; skip clearly, never fail, when it's absent locally.
- `WebApplicationFactory<Program>` for one API; for several services use the .NET Aspire testing builder against the
  AppHost (real service discovery, connection strings from Aspire, `WaitFor` on every dependency).
- Start the app and containers **once per test run** (collection fixture), wait for health checks with a timeout,
  and reset data between tests (Respawn limited to your schemas, after migrations ran).
- **Duplicate request/response contracts in the test project** instead of referencing the API's types, so a renamed
  property fails a test instead of a client.
- Test every status code an endpoint can return, not only 200.
- The InMemory EF provider is for fast logic tests only; it doesn't translate SQL.

## 4. End-to-end API tests per environment (BDD)

Readable scenarios that run against the **deployed** APIs after each deploy (and nightly):

```gherkin
@api @orders-api-v1
Feature: Orders API v1

Scenario: Not authenticated
    Given I am not authenticated
    When I get all orders
    Then the response code should be 401

Scenario: Get all orders (default page size)
    Given I am authenticated
    And the correlationId is 10
    When I get all orders
    Then the response code should be 200
    And the response correlationId should be 10
    And the response body should contain between 0 and 100 records

Scenario: Get an order by id that does not exist
    Given I am authenticated
    When I get an order with a non-existing id
    Then the response code should be 404
    And the correlationId should be present
```

- Framework: Reqnroll (the maintained successor of SpecFlow) on xUnit.
- **Every API gets the same baseline:** 401 unauthenticated, 401/403 unauthorized, 200 list with paging bounds,
  404 for an unknown id with a correlation id, get by existing id, get many by ids, the error contract.
- **Shared steps** (auth, correlation id, query string, status code, record counts, headers) live once in a
  common step class; feature-specific steps bind with `[Scope(Tag = "orders-api-v1")]`.
- **Assertions print the response body** on failure, so the report explains itself.
- **Config per environment:** `appsettings.json` names the environment, `appsettings.<env>.json` holds URLs,
  secrets come from Key Vault with `DefaultAzureCredential`. Never commit secrets.
- **Skip an environment by tag** (`@ndev`, `@ntst`, `@nacc`) and filter in the pipeline:
  `dotnet test --filter "Category=api & Category!=n<env>"`.
- `HttpClient` from a factory with a timeout that matches the gateway's and retries only on 408/429/504.
- **Asynchronous flows** (queues, Logic Apps, functions): trigger, then poll the run history or the target with a
  timeout and assert the expected step statuses (`Succeeded`, `Skipped`) instead of sleeping a fixed time.
- **Contract checks:** a property renamed or removed in an API response fails the E2E suite because the test models
  are separate copies.
- **Pipeline:** one stage per environment after its deploy, not on pull requests; publish `.trx` results and an
  HTML report (Allure or similar) even when tests fail.

## 5. Done when

`dotnet test` is green locally and in CI, new behaviour and every fixed bug have a test, and the E2E suite runs
in every environment the change deploys to.
