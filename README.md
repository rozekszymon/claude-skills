<p align="center">
  <img src="assets/banner.jpg" alt="Claude skills for .NET and Azure: basic and composite skills" width="100%">
</p>

<h1 align="center">Claude skills for .NET and Azure</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-674AFC.svg" alt="License: MIT"></a>
  <a href="skills"><img src="https://img.shields.io/badge/skills-9%20basic%20%2B%203%20composite-2FAD6B.svg" alt="12 skills"></a>
  <a href="https://claude.com/claude-code"><img src="https://img.shields.io/badge/Claude%20Code-skills-D97757.svg" alt="Claude Code skills"></a>
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4.svg?logo=dotnet&logoColor=white" alt="C# and .NET">
  <img src="https://img.shields.io/badge/Azure-Functions%20%C2%B7%20Service%20Bus-0078D4.svg?logo=microsoftazure&logoColor=white" alt="Azure">
  <img src="https://img.shields.io/badge/Terraform%20%2B%20Bicep-IaC-844FBA.svg?logo=terraform&logoColor=white" alt="Terraform and Bicep">
  <a href="https://www.linkedin.com/in/szymon-rozek-2455b4156/"><img src="https://img.shields.io/badge/LinkedIn-Szymon%20Ro%C5%BCek-0A66C2.svg?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/szymon_rozek"><img src="https://img.shields.io/badge/X-@szymon__rozek-000000.svg?logo=x&logoColor=white" alt="X"></a>
  <a href="https://github.com/rozekszymon/claude-skills/stargazers"><img src="https://img.shields.io/github/stars/rozekszymon/claude-skills?style=flat&color=674AFC" alt="GitHub stars"></a>
</p>

<p align="center"><b>Make Claude write .NET and Azure code like a senior engineer on your team.</b></p>

[Claude Code](https://claude.com/claude-code) skills for clean C#, architecture, Azure Functions and Service Bus
integrations with outbox and inbox, production-ready APIs, tests that catch real bugs, Terraform and Bicep, secretless
pipelines and production triage. The rules come from code reviews, deployments and incidents on real integration
platforms, cross-checked against current .NET guidance. Organized like infrastructure modules: **basic** skills for
one job, **composite** skills that build something bigger and start by asking the right questions.

## Install in one command

```bash
npx skills add rozekszymon/claude-skills
```

Or copy the folders you want by hand:

```bash
git clone https://github.com/rozekszymon/claude-skills
cp -r claude-skills/skills/basic/csharp-clean-code ~/.claude/skills/            # all projects
cp -r claude-skills/skills/basic/csharp-clean-code <your-repo>/.claude/skills/  # one repository
```

Claude picks a skill up by its description when the task matches; you can also name it ("use the dotnet-testing skill").

## Skills

Like Terraform and Bicep modules, the skills come in two kinds:

- **Basic skills** (`skills/basic/`) each cover one area and work on their own.
- **Composite skills** (`skills/composite/`) build something bigger by running basic skills in order. They start
  with a **discovery interview** (business problem, users and subscribers, growth, production traffic, deployment,
  cost per environment, monitoring and alerting, business reporting) and turn the answers into decisions: SKUs per
  environment, alerts, dashboards and which basic skills apply.

### Composite skills

| Skill | Use it when | Runs |
| --- | --- | --- |
| [azure-integration-platform](skills/composite/azure-integration-platform/SKILL.md) | You connect systems through Azure, from an empty subscription to a monitored production flow. | azure-iac-modules, azure-oidc-pipelines, azure-functions-messaging, csharp-clean-code, dotnet-testing, prod-error-triage |
| [dotnet-api-service](skills/composite/dotnet-api-service/SKILL.md) | You start a production .NET API on Azure, or bring one up to production standard. | csharp-clean-code, dotnet-architecture, aspnetcore-api-production, dotnet-testing, azure-iac-modules, azure-oidc-pipelines |
| [dotnet-code-review](skills/composite/dotnet-code-review/SKILL.md) | You review a .NET + Azure pull request in a fixed pass order with a findings table. | the review parts of all basic skills |

Install a composite together with the basic skills it runs (`npx skills add` installs all of them).

### Basic skills

| Skill | Use it when |
| --- | --- |
| [csharp-clean-code](skills/basic/csharp-clean-code/SKILL.md) | You write or review C#: build-enforced guardrails, clean-code rules, dependency registration per feature, options, typed and OAuth HTTP clients with resilience, Result types, logging, and a review with grep checks. |
| [dotnet-architecture](skills/basic/dotnet-architecture/SKILL.md) | You structure a service or review a design: vertical slices with a domain core, modular monolith boundaries, pragmatic EF Core, errors as values, sharing code, sync vs async, consistency and concurrency. |
| [azure-functions-messaging](skills/basic/azure-functions-messaging/SKILL.md) | You build integrations on Azure Functions and Service Bus: publisher/subscriber apps, message envelope, sessions, settlement, idempotency, outbox, inbox with stored retries, health and tracking. |
| [aspnetcore-api-production](skills/basic/aspnetcore-api-production/SKILL.md) | An API is about to ship: security, rate limiting, caching, EF Core and SQL performance, health checks, OpenTelemetry, Azure SQL and Blob Storage. |
| [dotnet-testing](skills/basic/dotnet-testing/SKILL.md) | You test a .NET service: xUnit conventions, builders and mocks, architecture tests, integration tests with real dependencies, and BDD end-to-end API tests per environment. |
| [azure-iac-modules](skills/basic/azure-iac-modules/SKILL.md) | You build Azure infrastructure in Terraform or Bicep: basic and composite modules, shared/workload/application layers, least-privilege roles, mocked tests without an Azure login. |
| [azure-oidc-pipelines](skills/basic/azure-oidc-pipelines/SKILL.md) | You deploy to Azure from GitHub Actions or Azure DevOps: OIDC instead of secrets, build once, plan -> approval -> apply the saved plan. |
| [work-like-a-colleague](skills/basic/work-like-a-colleague/SKILL.md) | You start a longer task or project with an AI agent: act on intent, own the work end to end, decide with a recommendation, remember rules, report honestly with links. |
| [prod-error-triage](skills/basic/prod-error-triage/SKILL.md) | Production keeps failing: query Application Insights, split the error into shapes, decide outage vs our bug, fix each shape with a test. |

Each skill is a short `SKILL.md` with the rules and steps; longer material sits in its `references/` folder and is
read only when the task needs it.

## More skills

- [azure-integration-platform](https://github.com/rozekszymon/azure-integration-platform): the repository-specific
  `azure-terraform-module` and `azure-bicep-module` skills, and the modules that `azure-iac-modules` describes,
  deployed and load tested on Azure.

## Further reading

The skills are written in our own words. These articles by Anton Martyniuk were among the sources we checked the
rules against, and are worth reading in full:

- Architecture: [choosing a code architecture](https://antondevtips.com/blog/how-to-choose-code-architecture-in-2026),
  [vertical slices in production](https://antondevtips.com/blog/how-to-structure-production-apps-with-vertical-slice-architecture-in-dotnet-in-2026),
  [avoiding duplication in vertical slices](https://antondevtips.com/blog/how-to-avoid-code-duplication-in-vertical-slice-architecture-in-dotnet),
  [EF Core in Clean Architecture](https://antondevtips.com/blog/ef-core-in-clean-architecture-the-pragmatic-way),
  [Clean Architecture with vertical slices](https://antondevtips.com/blog/the-best-way-to-structure-your-dotnet-projects-with-clean-architecture-and-vertical-slices),
  [modular monolith transactions](https://antondevtips.com/blog/querying-and-performing-transactions-across-multiple-database-schemas-in-a-modular-monolith),
  [modular monolith to microservices](https://antondevtips.com/blog/migrating-modular-monolith-to-microservices-in-dotnet),
  [system design decisions](https://antondevtips.com/blog/getting-started-with-system-design),
  [distributed system patterns](https://antondevtips.com/blog/12-essential-distributed-system-design-patterns-every-architect-should-know),
  [sync vs async communication](https://antondevtips.com/blog/synchronous-vs-asynchronous-communication-in-microservices).
- Messaging and Azure: [event-driven services with Service Bus](https://antondevtips.com/blog/building-event-driven-microservices-with-azure-service-bus-in-dotnet),
  [outbox with MassTransit](https://antondevtips.com/blog/use-masstransit-to-implement-outbox-pattern-with-ef-core-and-mongodb),
  [MassTransit licensing](https://antondevtips.com/blog/masstransit-rabbitmq-and-azure-service-bus-is-it-worth-a-commercial-license),
  [Event Grid and Event Hubs](https://antondevtips.com/blog/azure-event-grid-and-event-hubs-in-dotnet),
  [EF Core and Azure SQL](https://antondevtips.com/blog/ef-core-and-azure-sql-database),
  [large files in Blob Storage](https://antondevtips.com/blog/implementing-large-file-uploads-and-downloads-in-azure-blob-storage-with-dotnet),
  [Azure Functions multitenant app](https://antondevtips.com/blog/building-a-multitenant-cloud-application-with-azure-functions-and-neon-postgres),
  [distributed locking](https://antondevtips.com/blog/distributed-locking-in-dotnet),
  [optimistic vs pessimistic concurrency](https://antondevtips.com/blog/optimistic-vs-pessimistic-concurrency-in-dot-net),
  [job scheduling](https://antondevtips.com/blog/tickerq-the-modern-dotnet-job-scheduler-that-beats-quartz-and-hangfire).
- C# and code quality: [40 lessons in 12 years](https://antondevtips.com/blog/40-lessons-i-learned-in-12-years-as-a-dotnet-developer),
  [cleaner code](https://antondevtips.com/blog/how-to-write-better-and-cleaner-code-in-dotnet),
  [15 common mistakes](https://antondevtips.com/blog/top-15-mistakes-dotnet-developers-make-how-to-avoid-common-pitfalls),
  [making AI write high-quality code](https://antondevtips.com/blog/how-to-make-ai-write-high-quality-code-in-dotnet),
  [starting a .NET project](https://antondevtips.com/blog/how-to-start-a-new-dotnet-project-in-2026),
  [options pattern](https://antondevtips.com/blog/master-configuration-in-asp-net-core-with-the-options-pattern),
  [resilience with Polly](https://antondevtips.com/blog/how-to-implement-retries-and-resilience-patterns-with-polly-and-microsoft-resilience),
  [union types in C# 15](https://antondevtips.com/blog/union-types-in-csharp-15-the-most-awaited-feature-in-6-years),
  [extension members in C# 14](https://antondevtips.com/blog/extension-members-in-csharp14-changed-how-we-write-code-forever),
  [10 things for 2026](https://antondevtips.com/blog/top-10-things-every-dotnet-developer-needs-to-do-in-2026).
- APIs and performance: [REST API security](https://antondevtips.com/blog/rest-api-security-best-practices-in-aspnetcore),
  [rate limiting](https://antondevtips.com/blog/aspnet-core-rate-limiting-algorithms-explained),
  [caching part 1](https://antondevtips.com/blog/all-types-of-caching-in-dotnet-and-when-to-use-each-part1) and
  [part 2](https://antondevtips.com/blog/all-types-of-caching-in-dotnet-and-when-to-use-each-part2),
  [EF Core optimization](https://antondevtips.com/blog/ef-core-optimization-guide-step-by-step),
  [SQL query optimization](https://antondevtips.com/blog/how-to-optimize-sql-queries-20-proven-best-practices),
  [health checks](https://antondevtips.com/blog/how-to-set-up-production-ready-monitoring-with-aspnetcore-health-checks),
  [YARP gateway](https://antondevtips.com/blog/yarp-as-api-gateway-in-dotnet).
- Testing, CI and AI: [Aspire integration testing](https://antondevtips.com/blog/dotnet-aspire-integration-testing-best-practices-for-distributed-applications),
  [GitHub Actions for .NET](https://antondevtips.com/blog/github-actions-for-dotnet-build-test-and-ship-with-docker),
  [Claude skills for .NET](https://antondevtips.com/blog/creating-claude-skills-for-dotnet-apps),
  [production projects with Claude Code](https://antondevtips.com/blog/how-to-build-production-ready-projects-with-claude-code).

## Layout

```text
skills/basic/<name>/SKILL.md        a standalone skill (front matter: name, description), references/ next to it
skills/composite/<name>/SKILL.md    a skill that runs basic skills in order, starting with a discovery interview
.claude/skills/<name>               links to the skill folders, so Claude Code loads them when you work in this repo
```

## How skills get here

Each skill starts in day-to-day work: a review comment that keeps coming back, a deployment that broke, an
incident that took a day to explain. When the same lesson shows up again, it is written down as rules and steps,
stripped of anything project- or client-specific, tried on a real task, and only then published here.

Releases: [CHANGELOG.md](CHANGELOG.md). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md). License: [MIT](LICENSE).

## Support

- Found a wrong or outdated rule? [Open an issue](https://github.com/rozekszymon/claude-skills/issues) with what
  Claude did and what it should have done.
- Want a skill for your stack? Ask in an issue; the best requests come with a real task where Claude went wrong.
- If one of these saves you time, **a star** helps other .NET and Azure engineers find them.

## Creator

Made with ❤️ by **Szymon Rożek**, .NET and Azure integration engineer. I build integration platforms on Azure for a
living and write these skills from that work, in public.

- X: [@szymon_rozek](https://x.com/szymon_rozek)
- LinkedIn: [Szymon Rożek](https://www.linkedin.com/in/szymon-rozek-2455b4156/)
- GitHub: [@rozekszymon](https://github.com/rozekszymon)
- Azure modules and pipelines these skills describe: [azure-integration-platform](https://github.com/rozekszymon/azure-integration-platform)
