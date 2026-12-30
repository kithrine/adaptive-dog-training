# Observability

Status: written (Session 8). Owner: engineering. Decisions: D-073 (alerts by email and Sentry defaults), D-076 (correlation id and `cron_runs` added to the data model). Rule IDs: `OBS-`. Requirement: NFR-010 (every agenda generation, adaptation, and LLM call logged with its reason object and a correlation id). Companions: `runbook.md` (what to do when an alert fires), `../architecture/data-model.md` §10 (the tables named here), `../../packages/core/docs/ai-orchestration.md` §7 (budgets, AI-050..053).

## 1. Four questions

Observability exists to answer, within a minute and without a laptop if possible:

1. **Is it up?** Requests succeed, crons ran, deploys are healthy.
2. **Did the engine do what we think?** Which rules fired for this dog, under which config and framework versions.
3. **What did the AI do and cost?** Calls, fallbacks, spend per user and overall.
4. **Where do owners drop?** Onboarding to first feedback, trial to paid.

## 2. Signals

| Signal | Tool | Durable record | Retention |
|---|---|---|---|
| Errors, traces, releases | Sentry (`@sentry/nextjs`), `environment` and `release` tags | Sentry | 90 days (plan default) |
| Runtime logs | Vercel logs; structured JSON lines (§3) | none; treated as ephemeral | hours to days (plan dependent) |
| Engine decisions | `agendas.trace`, reason objects on `agenda_items`, `dog_events` | database | with the data (purged with the account) |
| AI calls | `ai_calls` (purpose, model, prompt version, tokens, cost, latency, status, `correlation_id`) | database | with the data; unlinked from the user on deletion (SEC-041) |
| Cron health | `cron_runs` (job, started, finished, status, processed, cursor, error) and Sentry Cron Monitors | database and Sentry | 90 days in the table (purged by the daily cron) |
| Health summary | `ops_daily_health` SQL view over the tables above | database | computed |
| Product analytics | PostHog events (`../ux/ux-spec.md` §6, `../product/freemium-model.md` §6) | PostHog | plan default |
| Deploys and mirror | Vercel deployment status, GitHub Actions run status | vendor | vendor default |
| Billing | Stripe dashboard, webhook event log, `billing.*` log events | Stripe and database | Stripe default |
| Database | Supabase dashboard (disk, connections, `pg_stat_statements`), Supabase status emails | vendor | vendor default |
| Uptime | an external free uptime monitor polling `GET /api/health` every 5 minutes | vendor | vendor default |

`GET /api/health` returns 200 with `{ release, db: "ok" }` after a trivial database read, 503 otherwise; it is unauthenticated and reveals nothing else.

## 3. Rules

| ID | Rule |
|---|---|
| OBS-001 | Every server entry point (server action, route handler, cron route) runs inside `withRequestContext()`, which assigns a `correlationId` (UUID v4, or the client's `x-correlation-id` when a retryable mutation is replayed) and exposes it through `AsyncLocalStorage` to the logger, the Sentry scope, and database writes. The id is returned in the `x-correlation-id` response header. |
| OBS-002 | Logs are single-line JSON written by `apps/web/src/lib/log.ts` with the shape `{ ts, level, event, correlationId, userId?, dogId?, agendaId?, configVersion?, durationMs?, ...fields }`. `event` comes from the catalogue in §4. No user free text, email, or name ever appears in a log line (extends SEC-045). |
| OBS-003 | Levels: `error` (a human must look), `warn` (a degraded path was taken: fallback, retry, removed push endpoint), `info` (a business event), `debug` (local only). Production emits `info` and above. Sentry receives `error` events and unhandled exceptions; `warn` lines stay in logs and counters. |
| OBS-004 | Every engine run logs `engine.run` with the trigger (`onboarding`, `feedback`, `nightly`, `settings`, `rebuild`), the engine config version, the locked framework versions, the count and list of rule ids fired, and the duration. The full trace with per-term priority contributions is persisted on `agendas.trace` (ENG-060), not logged. |
| OBS-005 | Every AI call writes an `ai_calls` row with `status` in `ok`, `fallback`, `error` and the `correlation_id` of the request that caused it. A fallback also logs `ai.fallback` at `warn` with a reason in `timeout`, `refusal`, `schema`, `post_check`, `budget`, `provider_error`. |
| OBS-006 | Every cron run inserts a `cron_runs` row at start and updates it at finish (or at the resume point when the cursor is saved, ARC-005), and checks in with a Sentry Cron Monitor at start and finish. A missed or failed check-in is an alert (§5). |
| OBS-007 | Sentry is configured with `sendDefaultPii: false`; a `beforeSend` hook drops request bodies and any field named `note`, `answer`, `text`, `email`, or `name`; Session Replay and Profiling are off in MVP; `tracesSampleRate` is 1.0 on preview and 0.1 in production. |
| OBS-008 | PostHog runs with `autocapture: false`, `capture_pageview: false`, `disable_session_recording: true`, and `person_profiles: "identified_only"`. Users are identified by `user.id` only; when an anonymous session is linked to an account (D-066) the anonymous id is aliased to the account id so the onboarding funnel stays whole. Server-side events (billing, entitlement) go through `posthog-node` with the same distinct id. |
| OBS-009 | `ops_daily_health` is a SQL view readable by admins that summarizes the last 24 hours and the previous 7 days: agendas generated, engine runs by trigger, feedback submitted, `ai_calls` by purpose and status, fallback rate, spend in USD, `cron_runs` by job and status, progress-audit divergences, escalations shown, accounts created and deleted. The admin panel MAY render it (P1); until then it is read in the Supabase SQL editor. |
| OBS-010 | Each production deploy creates a Sentry release named by the short commit sha with source maps uploaded during the build (DEP-009). `x-biscuit-release` is set on every response. |
| OBS-011 | Thresholds for alerts and health checks live in `apps/web/src/ops/health.ts` with a comment per number. They are operations numbers, not engine numbers; CFG-001 does not apply to them. |
| OBS-012 | The hourly agendas cron ends with a cheap health step that evaluates the §5 conditions computed from the database (fallback rate, spend pace, audit divergences, stale cron) and emits a `health.breach` Sentry event per breached condition, deduplicated by Sentry fingerprint so one condition pages once per episode. |

## 4. Log event catalogue

| Event | Level | Required fields |
|---|---|---|
| `request.finish` | info | `route`, `status`, `durationMs` |
| `engine.run` | info | `trigger`, `configVersion`, `frameworkVersions`, `ruleCount`, `ruleIds`, `durationMs` |
| `engine.rebuild` | info | `dogId`, `changedSkills` |
| `engine.audit.divergence` | error | `dogId`, `skillId`, `materialized`, `rebuilt` (DM-022) |
| `feedback.submitted` | info | `agendaItemId`, `completed`, `attempts`, `tallySource`, `durationMs` |
| `feedback.replayed` | info | `agendaItemId`, `idempotencyKey` (API-002) |
| `ai.call` | info | `purpose`, `model`, `promptVersion`, `inputTokens`, `outputTokens`, `costUsd`, `latencyMs`, `status` |
| `ai.fallback` | warn | `purpose`, `reason` |
| `ai.budget.exhausted` | warn | `userId`, `tier`, `purpose` (AI-050) |
| `ai.global_ceiling` | error | `spendUsd`, `ceilingUsd` (AI-053) |
| `cron.start` / `cron.finish` / `cron.resume` | info | `job`, `runId`, `processed`, `cursor` |
| `cron.failed` | error | `job`, `runId`, `error` |
| `push.sent` / `push.removed` | info | `count` (removed on 410, ARC 3.5) |
| `billing.webhook.received` / `.ignored` / `.failed` | info / info / error | `eventType`, `eventId` |
| `billing.entitlement.changed` | info | `userId`, `from`, `to` |
| `safety.screen.positive` | info | `dogId`, `tier`, `concernIds` (SEC-030) |
| `safety.escalation.shown` | info | `dogId`, `tier` |
| `admin.framework.published` / `admin.config.published` | info | `skillId?`, `version`, `adminId` |
| `import.framework` | info | `skillId`, `version`, `source` |
| `auth.anonymous.linked` | info | `userId` |
| `account.deleted` / `account.purged` | info | `userId` (no email) |
| `health.breach` | error | `condition`, `value`, `threshold` |

## 5. Alerts

All alerts go to the founder's email through each tool's native notification (D-073). Severity: **S1** owners are blocked or data or money is at risk, respond within hours; **S2** degraded, respond next working day; **S3** informational, reviewed weekly (RUN-100).

| Condition | Source | Severity | Response |
|---|---|---|---|
| Uptime monitor fails twice in a row on `/api/health` | uptime monitor | S1 | RUN-002 |
| Error rate above 2% of requests over 15 minutes, or more than 20 error events a minute | Sentry alert rule | S1 | RUN-001 |
| A new Sentry issue in production | Sentry | S2 | RUN-001 |
| Agendas or reminders cron missed its check-in window or failed | Sentry Cron Monitor | S1 | RUN-031 |
| Purge or progress-audit cron missed or failed | Sentry Cron Monitor | S2 | RUN-031 |
| `ai.global_ceiling` fired | Sentry | S1 | RUN-050 |
| Daily AI spend above half of `ai.globalDailyUsd` before midday UTC | `health.breach` | S2 | RUN-050 |
| AI fallback rate above 20% over the last hour with at least 20 calls | `health.breach` | S2 | RUN-004 |
| Any `engine.audit.divergence` | Sentry | S2 | RUN-042 |
| Stripe reports repeated webhook delivery failures, or `billing.webhook.failed` | Stripe email and Sentry | S1 | RUN-070 |
| Production deployment failed | Vercel email | S2 | RUN-010 |
| `mirror-public.yml` failed | GitHub Actions email | S2 | RUN-080 |
| Mirror guard refused a push (private path or marker found) | GitHub Actions email | S1 | RUN-081 |
| Supabase project paused, disk above 80%, or auth rate limit hit | Supabase email | S3 for staging paused; S2 otherwise | RUN-090, RUN-092 |
| A dependency with a critical advisory | Dependabot | S2 | RUN-101 |

## 6. Routine review

- **Daily** (two minutes, from a phone): Sentry inbox, Vercel deployment list, the uptime monitor.
- **Weekly** (RUN-100): `ops_daily_health` trends, spend against ceiling, fallback rate by purpose, cron durations against the function timeout, PostHog funnel (onboarding started → Training Path → account → first feedback → day-7 return), trial-to-paid, Sentry issue trends, open Dependabot PRs.
- **Monthly** (RUN-101): plan quotas (Sentry events, PostHog events, Resend volume, Vercel function hours), AI cost per active user, retention of `cron_runs`.

## 7. What never leaves the system

Free-text notes, follow-up answers, email addresses, names, and dog names never go to Sentry, PostHog, or logs (OBS-002, OBS-007, OBS-008, SEC-045). The AI provider receives notes inside prompts by design (SEC-044 discloses it); nothing else does. Analytics carry ids only. If a vendor's default would capture more (autocapture, replay, PII inference), the default is turned off in code, not in a dashboard setting that can be reset.

---
**Why**: NFR-010 asks that every engine decision and AI call be traceable, which the data model already satisfies with `agendas.trace` and `ai_calls`; what was missing was the thread between a user's report, a log line, a Sentry event, and those rows, so the correlation id is the backbone of this document. Kit chose email plus Sentry's own alerting over a chat channel or nothing: for a solo operator, fewer tools that each alert natively beats a routed channel that needs maintaining, and "no alerts until launch" was rejected because demo checkpoints already exercise the whole stack. Thresholds are kept in code with comments rather than in engine config because they describe operations, not the dog's training, and must not trigger the config-versioning machinery.
