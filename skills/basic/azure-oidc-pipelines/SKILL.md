---
name: azure-oidc-pipelines
description: Build secretless Azure deployment pipelines in GitHub Actions or Azure DevOps with OIDC / workload identity federation - plan, approval, apply of the saved plan, least-privilege roles - and avoid the traps that break first runs.
---

# Secretless Azure pipelines (GitHub Actions and Azure DevOps)

Use this when you create or fix a pipeline that deploys infrastructure (Terraform or Bicep) or app code to
Azure. The goal: no client secret exists anywhere, every apply is the exact plan a human approved, and the
deployment identity can do only what the templates need.

## 1. Identity

- One app registration (or user-assigned managed identity) **per environment**, with federated credentials
  instead of a secret.
- GitHub subject: `repo:<owner>/<repo>:environment:<env>`. For repositories created, renamed or transferred
  recently, GitHub issues the **immutable** form `repo:<owner>@<owner-id>/<repo>@<repo-id>:environment:<env>`.
  Entra ID compares the subject exactly; on `AADSTS700213` copy the subject the error prints and register that.
- Azure DevOps: a service connection of type *workload identity federation*; its issuer and subject are shown
  on the connection, register them on the same identity.
- Roles: *Contributor* on the target scope, *Storage Blob Data Contributor* on the state container (Terraform),
  and, only if the templates create role assignments, *Role Based Access Control Administrator* **with a
  condition** that lists the exact role definition IDs they assign. Never Owner or User Access Administrator.

## 2. Pipeline shape

```text
plan  (environment without reviewers)  ->  saved plan as artifact
apply (environment with required reviewers)  ->  applies that saved file, never re-plans
deploy app code  ->  names read from `terraform output` / deployment outputs, not hard-coded
```

- Promote through environments (`dev -> tst -> acc -> prd`), one settings file per environment.
- Run app deploys only after the infra apply of the same run succeeded.

## 3. GitHub Actions specifics

- `permissions: id-token: write, contents: read` on the job.
- Put tenant, subscription and client IDs in **secrets**, not variables: variables print in clear text in
  public run logs, including Terraform output. Reading `secrets.X || vars.X` keeps both working.
- Protect the apply environment: required reviewers, deploy from the default branch only.

## 4. Azure DevOps specifics

- OIDC tokens are short-lived. For long applies, fetch a fresh token right before `terraform apply`
  (or use a task version that refreshes it) instead of reusing the one from the start of the job.
- Download each pipeline artifact **by name** (`- download: current`, `artifact: app-api`). `patterns` match
  inside each artifact, so a pattern like `app-*/*.zip` across all artifacts silently downloads nothing.
- A free organization shares **one** hosted parallel job across all projects: expect queue time and say so.
- Keep each secret value in one place (GitHub secret *or* variable group). Two sources of the same value show
  up as a plan diff the first time you switch pipelines.

## 5. Build and test stage (before any deploy)

- Run restore, build and tests on every pull request and push to main; deploy jobs depend on the test job, so nothing
  ships from a red build.
- Build once in Release, test that output, and deploy the **same artifact** to every environment.
- Container images: multi-stage Dockerfile with a runtime-only final image; tag with the commit SHA (deploy by SHA,
  `latest` moves); push with the built-in token and explicit `packages: write`.
- Database migrations run from the pipeline (migration bundle or idempotent script) before the app deploy.
- Cache NuGet packages; publish test results even when tests fail.

## 6. Function and web app code

- Pre-built .NET isolated apps: deploy the zip with remote build off (`--build-remote false`) and set
  `SCM_DO_BUILD_DURING_DEPLOYMENT=false`, `ENABLE_ORYX_BUILD=false`; otherwise a build runs on publish output
  and fails.
- Warm up Basic or Consumption apps after a deploy before you test or measure: the first call can take > 60 s.

## 7. Before the first real run

- Confirm the CLI points at the intended tenant and subscription (`az account show`) before any manual step.
- `terraform destroy` run by a person needs data-plane access to RBAC Key Vaults (or run it from the pipeline
  identity), otherwise refresh fails with 403 on secrets.
- Write every portal and CLI step down as you go (with IDs redacted): it becomes the setup guide.

## Done when

The pipeline ran plan -> approval -> apply -> app deploy end to end on a real subscription, no secret was
created, and the setup guide lists every step needed to repeat it.
