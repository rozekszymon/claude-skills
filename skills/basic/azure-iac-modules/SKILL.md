---
name: azure-iac-modules
description: Build Azure infrastructure modules in Terraform (azurerm 5.x) and Bicep - basic vs composite modules, shared/workload/application layers, least-privilege roles, plan-time-safe count/for_each, secure defaults, generated docs and mocked tests that run without an Azure login.
---

# Azure infrastructure modules (Terraform and Bicep)

Use this when creating or changing reusable Azure modules or the root deployments that use them. Terraform and
Bicep follow the same model, so a reader can compare them side by side.

## 1. Two kinds of modules

| Kind | Rule |
| --- | --- |
| **basic** | One Azure resource, plus its diagnostic setting, locks and tightly bound children. Calls no other module. |
| **composite** | Combines basic modules into a stack or a layer. Wiring and role assignments, little raw resource code. |

`modules/basic/<name>`, `modules/composite/<name>`, `examples/<name>` (complete root deployments with tests).

## 2. Three layers

- **shared**: monitoring (Log Analytics, Application Insights), messaging namespace and **topics**, API gateway,
  shared Key Vault, deployment identities. Deployed once per environment.
- **workload**: the workload's resource group and compute plan; SKU follows the environment
  (production SKU, lock and scaling only in `acc`/`prd`).
- **application**: one app: its own resource group, Function/Web App on the workload plan, storage, optional
  dedicated Key Vault, its **own topic subscriptions**, and least-privilege roles.

A **naming** module produces every name from workload, environment and app (`rg-<workload>-<env>`,
`func-<workload>-<app>-<env>`, storage and Key Vault names within 24 characters). Never hard-code names elsewhere.

## 3. Identity and roles

- Managed identity everywhere; no connection strings or keys in app settings.
- Narrowest scope: messaging **Data Receiver on the app's subscription**, **Data Sender on the topic** (by resource
  **ID**, not name), Key Vault Secrets User on the vault the app reads.
- New identities: `principal_type = "ServicePrincipal"` (Bicep `principalType`), and in Terraform
  `skip_service_principal_aad_check = true`. Bicep role assignment names: `guid(scope.id, principalId, roleId)`.
- Use built-in role definition **IDs** from one shared list, not display names.
- Keep that list as the **role catalogue** (one JSON file for Terraform and Bicep) and treat it as the allow-list:
  the pipeline identity gets *Role Based Access Control Administrator* only with Microsoft's
  [Constrain roles and principal types](https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-examples#example-constrain-roles-and-principal-types)
  condition built from it (add **and** remove, `Group` and `ServicePrincipal` only). Every module that assigns
  roles checks the role and `principal_type` against the catalogue in a `precondition` (Bicep: `@allowed`), so a
  wrong role fails at plan. A new role goes into the catalogue, then the condition is rebuilt. Never put roles that
  can grant roles (Owner, User Access Administrator, RBAC Administrator) in it.

## 4. Service-specific choices made at creation

- **Service Bus:** Standard tier or higher for topics and sessions; sessions, duplicate detection (window) and
  partitioning can't be changed later, so expose them as module inputs per topic/subscription; set max delivery
  count and dead-lettering on expiry explicitly; subscription filters as code.
- **Azure SQL:** Microsoft Entra-only authentication, the app's managed identity as database user (created by a
  post-deploy script, not by the template), serverless for dev/test, provisioned for production.
- **Storage:** separate accounts (or at least containers/tables) for app state, inbox/retry tables and the Functions
  host; no shared keys (`shared_access_key_enabled = false`) once everything uses identities.
- **Function Apps:** `ServiceBus__fullyQualifiedNamespace`, `TableStorage__ServiceUri`, Key Vault references and
  `APPLICATIONINSIGHTS_CONNECTION_STRING` as app settings, identity-based connections instead of connection strings.

## 5. Secure defaults

TLS 1.2+, HTTPS only, FTP and basic publishing credentials off, no public blob access, RBAC Key Vault with purge
protection where allowed, diagnostics to Log Analytics behind a `diagnostics_enabled` flag, `tags` on everything.

## 6. Terraform rules

- `versions.tf` with `required_version >= 1.9` and provider ranges (`azurerm >= 5.0, < 6.0`). **No provider or
  backend blocks in modules**; only in roots and examples.
- **Every `count` / `for_each` known at plan time.** `count = var.id == null ? 0 : 1` fails with *Invalid count
  argument* when the ID is created in the same apply. Use a bool flag, an **object** input (its nullness is known
  even when attributes aren't), a known name, or static map keys.
- **No `depends_on` on module calls** that contain data sources: it defers them to apply and breaks `for_each`.
  Pass IDs instead.
- Never use secret values as `for_each` keys (`nonsensitive(toset(keys(var.secrets)))`).
- Rename or move a resource with a `moved {}` block; addresses stay stable.
- azurerm 5.x renamed and removed many arguments (`enable_*` -> `*_enabled`, `metric` -> `enabled_metric`,
  `storage_account_name` -> `storage_account_id`). Read the provider docs and the upgrade guide, not memory.
- Every variable has a `type` and `description`; defaults only where safe.

## 7. Bicep rules

- Explicit `targetScope`; cross-scope via `existing` + `scope: resourceGroup(name)`.
- User-defined types for every object parameter, `@description` on parameters and members, `@secure()` on
  secrets, never output a secret.
- Naming and role IDs as `@export()` functions/variables, `import`ed where needed.
- `environments/shared.bicepparam` plus `environments/<env>.bicepparam` that `extends` it.
- Current API versions from the Azure template reference; linter rule `use-recent-api-versions` on.

## 8. Docs and tests

- Each module: `README.md` with a description, a usage block and generated inputs/outputs
  (terraform-docs between `<!-- BEGIN_TF_DOCS -->` markers; Bicep tables kept in sync).
- **Terraform:** `terraform test` with `mock_provider "azurerm"` planning the full example per environment
  (dev and prd at least). No credentials needed, and it catches unknown-at-plan `count`/`for_each`. Assert on
  names, SKUs and that role assignments exist.
- **Bicep:** `bicep lint` and `bicep build` for every module, `bicep build-params` for every parameter file;
  `what-if` against a sandbox only when needed.
- CI on every pull request: `fmt -check`, `init -backend=false` + `validate` per module, `terraform test`,
  docs drift check; Bicep lint/build.
- A mocked plan proves wiring, not role scopes or app behaviour. Before calling a deployable change done, deploy
  it once to a real sandbox subscription and run a smoke test.

## 9. Public repositories

Never commit client names, tenant, subscription, group or object IDs, IP ranges or internal hostnames.
Pass them as variables; keep real values in pipeline secrets.
