# Discovery interview

Run this before any design or code. Ask the questions **in one short round** (a numbered list the person can
answer in a few lines), skip anything the brief or repository already answers, and offer a default for every
question so "use your defaults" is a valid answer. Then write the answers down as the first ADR
(`docs/adr/0001-context-and-sizing.md`) and show the person the sizing table below before building.

## The questions

1. **Business problem.** What breaks or costs money today, for whom, and what does "done" look like for the
   business? Which process stops if this system is down for an hour? For a day?
2. **Users and subscribers.** How many users, tenants, consuming systems or subscriptions on day one? Internal,
   partners or public internet?
3. **Growth and extensibility.** Expected numbers in 12 months. Which new sources, targets, entities or features
   are already known? Will other teams build on it (then contracts and versioning matter from day one)?
4. **Production traffic.** Requests or messages per day and at peak (per second or per minute), payload size,
   batch windows, seasonality. Latency target (p95) and ordering needs.
5. **Reliability and data.** Acceptable downtime (SLO), how much data loss is acceptable (RPO) and how fast it must
   be back (RTO). Personal or regulated data? Data residency (region)?
6. **Deployment.** GitHub Actions or Azure DevOps? Terraform or Bicep? Which environments (dev, tst, acc, prd)?
   Who approves a production deploy? Release cadence? Existing landing zone, networking or naming rules to follow?
7. **Cost (FinOps).** Monthly budget per environment. Smaller, cheaper SKUs and subscriptions for dev/test and
   production-grade only for acceptance and production (the default)? Can non-production scale to zero or be
   switched off at night? Who receives budget alerts?
8. **Monitoring and alerting.** Who gets alerted, through which channel (email, Teams, on-call tool), and for what:
   failed messages, dead letters, latency, availability, cost? Office hours or 24/7?
9. **Business reporting.** Does the business want its own view: processed vs failed per flow, end-to-end lead time,
   volumes per day, SLA reports? Workbook or dashboard in Azure, Power BI, or a report by email?

## From answers to decisions

| Answer | Drives |
| --- | --- |
| Business problem, downtime impact | SLO, which flows get alerts first, what the E2E tests prove |
| Users, subscribers, growth | Contract versioning, topic and subscription layout, module boundaries, multi-tenancy |
| Traffic and payload | SKUs, partitioning and sessions, batching, outbox vs direct publish, load test targets |
| Reliability, data | Zone redundancy, geo backup, Service Bus Premium, private endpoints, region |
| Deployment | Pipeline flavour, environments, approvals, IaC language (pick the matching basic skill parts) |
| Cost | SKU per environment (table below), auto-pause and schedules, budgets and cost alerts |
| Monitoring | Alert rules, action groups, runbook links in every alert |
| Business reporting | Custom events and dimensions to emit from code, workbook or dashboard in the infrastructure |

## Default sizing per environment

Start here and change only what an answer justifies. Write the final table into the ADR and into the
environment variable files (`environments/<env>.tfvars` or `.bicepparam`), never into module defaults.

| Resource | dev / tst | acc | prd |
| --- | --- | --- | --- |
| Subscription | shared non-production subscription | own subscription (production-like) | own subscription |
| Function / App Service plan | Consumption or Flex Consumption | same plan type as prd, smaller instance | Premium/Flex with always-ready instances, zone redundant if the SLO needs it |
| Service Bus | Standard | Standard (Premium if prd is) | Standard; Premium for private networking, >1 MB messages or predictable latency |
| SQL | Serverless with auto-pause | General Purpose, small | General Purpose or Business Critical by load test |
| Log Analytics | 30 days, daily cap | 30-90 days | retention by policy, no cap (alert on volume instead) |
| Application Insights | sampling on | sampling on | sampling tuned so failures are never sampled out |
| Networking | public with identity-only access | as prd | private endpoints if the data class requires it |
| Budget alert | low, to the team | medium | by forecast, to the owner and the team |

Cost rules that always apply: tag every resource with `environment`, `workload`, `owner`, `cost-center`; one budget
per subscription or resource group with alerts at 80 % and 100 %; non-production resources that can be deleted and
recreated from code are switched off or destroyed when idle.

## Monitoring and business view (build them with the infrastructure, not after go-live)

- **Technical alerts** (to the team): dead-lettered messages > 0, failed function executions rate, inbox records in
  `Failed`, high-water mark not moving for N runs, p95 latency over target, availability test failing, budget.
  Every alert names the flow and links the runbook section for it.
- **Business view** (to the business owner): per flow and day, received / processed / failed / waiting, end-to-end
  lead time, top error reasons in plain words. Emit one custom event per message outcome with dimensions
  `flow`, `entity`, `outcome`, `source`, `target` so the workbook needs no log parsing.
- Keep both as code: alert rules and the workbook live in the application or shared layer module.
