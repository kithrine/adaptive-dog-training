# Runbook

Status: written (Session 8). Owner: founder (operator) and engineering. Decisions: D-072, D-073, D-074, D-075. Procedure IDs: `RUN-`. Every alert in `observability.md` §5 names a procedure here. Each procedure states when it applies, the steps, how to verify, and how to undo. Commands assume the private repository root and the Supabase, Stripe, Vercel, and GitHub CLIs signed in to the founder's accounts. No secret value appears in this document.

## 1. Operating model

- **One operator.** Kit is the operator; the coding agent prepares fixes as pull requests. Response targets follow the severities in `observability.md` §5: S1 within hours, S2 next working day, S3 at the weekly review.
- **Where things are**: Sentry (errors, cron monitors, releases), Vercel (deployments, logs, environment variables, crons), Supabase dashboards for staging and production (database, auth, SQL editor, backups), Stripe (customers, subscriptions, webhook events), GitHub (`kithrine/biscuit` Actions, `kithrine/adaptive-dog-training` mirror), PostHog (funnels), the uptime monitor.
- **Incident record**: anything S1, and any S2 that needed a code change, gets a file in `docs/ops/incidents/YYYY-MM-DD-<slug>.md` using the template in §13, written within a week. It names no user and quotes no user text.
- **Change during an incident**: rollback first, fix second (DEP-011). Never edit production data by hand without a SQL file saved to the incident record.

## 2. Incidents

### RUN-001 Triage an error alert

When: a Sentry issue or error-rate alert, or a user report.

1. Open the Sentry issue: release, environment, first and last seen, count, affected users, the `correlationId` tag.
2. Decide the class: regression after a deploy (release tag equals the latest deploy) → RUN-011; dependency outage (Supabase, AI provider, Stripe) → RUN-003 or RUN-004; data-specific (one dog, one agenda) → pull `agendas.trace` and `ai_calls` by `correlation_id` in the SQL editor and read the rule ids.
3. If owners are blocked (S1) and the cause is the latest deploy, roll back now (RUN-011). Otherwise open an issue with the Sentry link and the correlation id, and the agent prepares a fix PR.
4. Verify: the issue's event count stops rising after the action; mark it resolved in the release that fixes it.

### RUN-002 Production down

When: the uptime monitor fails twice, or `/api/health` returns 503.

1. Check `/api/health` from a phone: if the body says `db` is not ok, go to RUN-003; if the page does not load at all, check the Vercel status page and the latest deployment state.
2. If the latest deployment is the cause, RUN-011. If Vercel is degraded, wait; the service worker keeps today's agenda readable (ARC-020).
3. Verify: the monitor turns green and Today loads on a phone.
4. Record the incident (§13).

### RUN-003 Supabase outage or degraded database

When: `db` is not ok on `/api/health`, Supabase status page shows an incident, or connection errors dominate Sentry.

1. Confirm on the Supabase status page and the project's dashboard (paused? disk full? → RUN-090, RUN-092).
2. Nothing in the app needs to change: reads fail closed, feedback queues offline (ARC-021), crons retry on the next schedule (idempotent per dog per day).
3. After recovery, run the agendas cron manually (RUN-030) if the nightly window was missed so owners have today's agenda before morning.
4. Verify: `cron_runs` shows an `ok` run for `agendas`; `/api/health` is 200.

### RUN-004 AI provider outage or high fallback rate

When: `health.breach` for fallback rate, or many `ai.fallback` lines with `provider_error` or `timeout`.

1. Check the AI Gateway dashboard and the provider status. Fallbacks are automatic (AI-051); owners see template coaching and placeholder rendering, never an error (AI-072).
2. If the outage is long (hours), nothing to do; the hourly health check clears when calls succeed again. If the fallback reason is `schema` or `post_check` after a deploy or prompt change, treat as a regression: RUN-052.
3. Verify: `ops_daily_health` fallback rate returns under threshold; spot-check one coaching response in the app.

### RUN-005 Incident record and postmortem

Within a week of any S1: write the record (§13), list the follow-up stories, and add a decision-log entry if a rule or threshold changed.

## 3. Deploys

### RUN-010 Production deployment failed

When: Vercel email says the production build failed.

1. Open the deployment log. Build failures are usually a type error, a missing environment variable (TS-005 fails the build by design), or a dependency install problem.
2. Production keeps serving the previous deployment; nothing is down. Fix on a branch, PR, merge (DEP-011). For a missing variable, add it in Vercel for the production environment and redeploy.
3. Verify: the new deployment is `Ready`, `x-biscuit-release` shows the new sha, `/api/health` is 200.

### RUN-011 Roll back the application

When: a regression tied to the latest release.

1. In Vercel, Instant Rollback to the previous production deployment (or `vercel rollback` from the CLI; on Hobby, redeploy the previous commit).
2. Confirm `x-biscuit-release` now shows the previous sha and the Sentry issue stops.
3. Same day: a revert PR of the offending squash commit so `main` equals production (DEP-008). If a migration shipped with it, the schema stays (expand/contract makes the previous app compatible, DEP-003); do not revert the migration.
4. Undo: redeploy the rolled-back release once fixed.

### RUN-012 Bad migration

When: a migration failed in `db-migrate.yml`, or applied and caused errors.

1. If it failed to apply, production schema is unchanged and the app may have deployed expecting it: roll back the app (RUN-011), fix the SQL in a **new** migration file (never edit the applied one, DEP-003), PR, merge.
2. If it applied and broke data or queries, write a corrective forward migration. Only if data was destroyed is a restore considered (RUN-091), and only after confirming the loss in the SQL editor.
3. Verify: `db-migrate.yml` is green; `supabase migration list --linked` shows every file applied; the Sentry issue stops.

### RUN-013 Hotfix

Same path as any change: branch from `main`, fix, PR, CI, squash-merge. If production is blocked meanwhile, roll back first (RUN-011). Never push to `main` directly; never skip the required checks (DEP-011).

## 4. Secrets

### RUN-020 Rotate a secret

When: scheduled review (RUN-102), a person leaves a shared tool, or suspected exposure (RUN-021).

| Secret | Generate in | Set in | What breaks until set | Note |
|---|---|---|---|---|
| Supabase service role key or anon key | Supabase project → API keys (regenerate) | Vercel (matching environment), `.env.local` for local | every request until the new key is deployed | rotate anon and service role together; redeploy |
| Supabase database password | Supabase project → Database | GitHub Environment secret | migrations | |
| Supabase access token | Supabase account → access tokens | GitHub secret | migrations | |
| AI Gateway key | Vercel AI Gateway | Vercel environment | AI calls fall back (AI-051) until set | |
| Stripe secret key | Stripe → API keys (roll) | Vercel production | checkout and portal | roll with a grace period in Stripe |
| Stripe webhook secret | Stripe → webhook endpoint (roll) | Vercel production | webhooks fail signature until set; Stripe retries for days | replay missed events after (RUN-070) |
| `CRON_SECRET` | `openssl rand -base64 32` | Vercel production (Vercel reads it for scheduled runs) | crons return 401 until redeploy | redeploy immediately |
| VAPID pair | `pnpm ops:vapid` | Vercel environment | every push subscription becomes invalid; owners must opt in again | rotate only with a reason (ENV-005) |
| Sentry auth token | Sentry → auth tokens | Vercel (build) | source maps missing | |
| Resend key | Resend | Vercel | emails | |
| Mirror deploy key | `ssh-keygen -t ed25519`, public half as a deploy key with write on the public repo | GitHub secret `PUBLIC_MIRROR_DEPLOY_KEY` on the private repo | mirror fails | delete local key files after |

Steps: generate; set the new value in every place in the table; redeploy production (and the preview branch if applicable); verify the dependent feature; revoke the old value last.

### RUN-021 Suspected leak

1. Rotate the secret now (RUN-020); revoke the old value first if the tool allows revocation before replacement.
2. Find the exposure: `git log -S<fragment>` across both repositories, CI logs, chat transcripts, screenshots. If it is in git history of the **public** repo, treat as RUN-081 as well.
3. Check the vendor's audit log for use of the old value (Supabase auth logs, Stripe events, Gateway usage) and record findings.
4. Record the incident (§13). Add a gitleaks rule if the pattern was not caught.

## 5. Crons

### RUN-030 Run a cron manually

When: testing on preview or local, or recovering a missed window.

```
curl -X POST "$URL/api/cron/agendas" -H "Authorization: Bearer $CRON_SECRET"
```

`$URL` is `http://localhost:3000`, the preview URL, or production; `pnpm ops:cron agendas --env preview` wraps the same call and reads the token from the environment, refusing production without `--production` (ENV-011). Jobs: `agendas`, `reminders`, `purge`, `progress-audit`. All are idempotent: an agenda already generated for a dog's local date is skipped; purge and audit re-select from the database.

### RUN-031 Cron missed or failed

When: Sentry Cron Monitor alert or `cron.failed`.

1. Read the latest `cron_runs` row for the job: status, `processed`, `cursor`, `error`.
2. `failed` with an error: it is a bug; open an issue with the correlation id; for `agendas` run it manually (RUN-030) after the fix is deployed, or immediately if the error was transient.
3. `missed` (no row): Vercel did not invoke it; check the Vercel cron log and that `CRON_SECRET` is set (a 401 shows in the function log). Run manually.
4. Verify: a new `ok` row exists; for `agendas`, a sample of dogs has an agenda for today.

### RUN-032 Cron ran out of time

When: `cron_runs.status = resumed` repeatedly, or durations close to the function timeout.

The next scheduled run resumes from `cursor` (ARC-005). If the hourly run cannot finish within the hour at current volume, raise the function `maxDuration` for the cron route in `vercel.ts` or move to Vercel Queues (ARC-005, Phase 2). Record the decision.

## 6. Admin and content

### RUN-040 Grant or revoke admin

1. Insert (or delete) the user's row in `admin_users` through the SQL editor of the target project; the auth hook adds the `app_admin` claim on the next token refresh (SEC-003). The user signs out and in.
2. Confirm the account uses Google sign-in with 2FA at the provider; email-and-password admin accounts are not allowed (SEC-003).
3. Verify: `/admin` loads for the user; a non-admin gets 404 (S-08-01).

### RUN-041 Import and publish a framework version

When: a curriculum file in `content/frameworks/` is ready (S-12-13), or a correction is needed.

1. Validate and import to staging: `pnpm core:import content/frameworks/<skill>.v<N>.json --env staging` → prints the draft version id. Validation errors list `FS-` ids; fix the file, never the validator.
2. In staging `/admin`: open the draft, preview with a sample dog, diff against the published version, publish.
3. Run the engine on the seeded demo dogs (`pnpm seed:demo --env staging --days 7` creates fresh ones) and read the Training Path and one agenda; check `agendas.trace` for surprises.
4. Import to production with `--production` and the confirmation string; publish in production `/admin`. New dogs lock to the new version; existing dogs keep theirs (FS-021).
5. Export: `pnpm ops:export-catalog --env production` writes the published `framework_versions` and `engine_config_versions` to `content/exports/` (gitignored, OneDrive backup).
6. Undo: frameworks are immutable; publish a corrected version. A dog can be moved to it only by the explicit re-lock path if one exists in the admin panel; otherwise it stays locked.

### RUN-042 Progress audit divergence

When: `engine.audit.divergence` (DM-022).

1. Read the event: dog, skill, materialized versus rebuilt values.
2. Decide: a bug in incremental progression (the rebuild is right) or a bug in the rebuild (rare). Reproduce with a fixture built from the dog's synthetic equivalent (never copy user notes into a fixture).
3. Fix in a PR with a new fixture (TEST-005). After deploy, `POST /api/admin/dogs/{dogId}/rebuild` (or the admin page) for affected dogs; the nightly audit confirms.
4. Verify: no divergence for those dogs on the next audit.

### RUN-043 Publish an engine config version

1. Edit in staging `/admin` config editor from the current published version; validation lists `CFG-` ids.
2. Publish in staging; run the engine on demo dogs; compare agendas before and after (the admin diff view shows parameter changes; `agendas.trace` shows rule effects).
3. Publish the same JSON in production. Dogs pick up the new version on their next engine run; `agendas.engine_config_version` records it (API-005).
4. Undo: publish the previous JSON as a new version.

### RUN-044 Rebuild a dog

`POST /api/admin/dogs/{dogId}/rebuild` or the admin page; shows a diff summary (DM-020, ARC-012). Safe at any time: it does not touch history or agendas (DM-021).

## 7. AI

### RUN-050 Global spend ceiling hit or spend pacing alert

1. In `ops_daily_health` and `ai_calls`, find whether spend is spread across users (growth) or concentrated (abuse, a loop, a prompt regression producing retries).
2. Concentrated: check that user's `ai_calls` by purpose; per-user budgets (AI-050) should have capped them; if not, it is a bug, open an issue, and soft-block the user by setting them to the free tier budget in a config change if needed.
3. Growth: publish a config version with a higher `ai.globalDailyUsd` (RUN-043) after checking the Gateway key's own limit (ENV-007) and the month's budget.
4. Until then, all jobs run on fallbacks (AI-053); owners still train.
5. Verify: `ai.global_ceiling` stops; fallback rate returns to baseline.

### RUN-051 Disable the AI layer

When: provider misbehavior, a safety concern in generated text (RUN-110), or cost emergency.

Publish a config version with `ai.globalDailyUsd` set to `0` (RUN-043). Every job falls back to templates immediately; nothing else changes (AI-051). To disable one job, set its `perDay` budgets to `0` for both tiers. Undo by publishing the previous config.

### RUN-052 Prompt or model regression

When: fallback reasons `schema` or `post_check` rise after a change to `ai.promptVersions` or `ai.models`, or coaching quality complaints.

1. Publish a config version pinning the previous `ai.promptVersions[job]` or `ai.models[job]` (RUN-043). Prompt files are versioned (AI-015), so the previous version is still in the repo.
2. Run the live golden eval (TEST-034) against the new version with a cap before trying again.

## 8. Users and billing

### RUN-060 Account deletion request

Owners delete from settings (S-07-08): soft delete now, purge within 30 days (SEC-041). If a request arrives by email instead: verify the sender controls the account email (reply from the registered address), then soft-delete through the admin action; the purge cron finishes it. Stripe customer is deleted or anonymized by the same job. Record the request date in the incident log format (no email in the record).

### RUN-061 Data export request

Settings export (SEC-042) if shipped; otherwise run the export script for the user id with `--production` and send the JSON to the registered address only.

### RUN-062 Refund or cancel on request

Refunds and cancellations happen in the Stripe dashboard. The webhook updates `subscriptions`; the app recomputes entitlement on the next request (TS-003). If entitlement does not change within minutes, RUN-071.

### RUN-070 Webhook failures

When: Stripe reports failed deliveries or `billing.webhook.failed`.

1. In Stripe → webhook endpoint, read the response codes. 400 signature errors mean the endpoint secret differs from `STRIPE_WEBHOOK_SECRET` (RUN-020); 500 means a handler bug (Sentry has it).
2. Fix the cause; then "Resend" the failed events from Stripe. Handlers are idempotent by event id (SEC-011), so resending already-processed events is safe.
3. Verify: deliveries succeed; `subscriptions` rows match Stripe for the affected customers.

### RUN-071 Entitlement mismatch

Compare the Stripe subscription with the `subscriptions` row for the user. Resend the latest `customer.subscription.updated` event from Stripe; the handler upserts the row. If the row is still wrong, it is a mapping bug: open an issue with the event id.

## 9. Mirror

### RUN-080 Mirror workflow failed

1. Open the Actions run on the private repo. Common causes: `PUBLIC_MIRROR_DEPLOY_KEY` missing or revoked, the public repo's `main` moved (someone pushed to it), or a transient clone failure.
2. Key problem: regenerate the deploy key pair (RUN-020 row), set the public half as a deploy key with write on `kithrine/adaptive-dog-training` and the private half as the secret. Public `main` moved: nobody should push there; reset it to the last mirror commit and re-run.
3. Re-run with `workflow_dispatch`. Verify the public repo shows the latest subject line and the top level is still `.gitattributes .gitignore AGENTS.md CLAUDE.md README.md RULES.md docs` plus `apps`, `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, the root tool configs listed in ARC-007, and `LICENSE` once they exist.

### RUN-081 Private content reached the public repository (S1)

1. Immediately: `gh repo edit kithrine/adaptive-dog-training --visibility private`. This stops further exposure while you work.
2. Identify what leaked and how it got past the allowlist or guards (a new allowlisted path, a doc quoting a private spec, a PR description, a recording).
3. Remove it from the public repo history (`git filter-repo` or a fresh orphan history pushed with force) and ask GitHub Support to purge cached views and any forks.
4. If a secret leaked, RUN-021. If curriculum or engine detail leaked, record exactly what and when; it informs whether anything must change in the product.
5. Fix the root cause in the private repo (allowlist, guard, doc), merge, run the mirror, confirm clean, then make the repository public again if Kit decides so.
6. Record the incident and update R-13 in `../planning/risks.md`.

## 10. Database

### RUN-090 Staging project paused

Supabase Free pauses idle projects after a week. Unpause from the dashboard; it takes a minute or two. Previews and local-against-staging work resume. No data is lost. If it keeps interrupting demos, create a weekly scheduled GitHub Action that issues one lightweight authenticated read against staging to keep it active, or move staging to Pro.

### RUN-091 Restore production from backup

When: confirmed data destruction (RUN-012) that a forward migration cannot repair.

1. Set `MAINTENANCE_MODE=1` on the Vercel production environment and redeploy: crons and mutations return 503, owners see the maintenance screen, today's cached agenda stays readable.
2. In the Supabase production dashboard, restore the latest daily backup (Pro) to the point before the destruction. Note that everything written after that point is lost; export those rows first with the SQL editor if they can be replayed.
3. Replay what can be replayed (feedback rows have idempotency keys; Stripe events can be resent, RUN-070).
4. Unset `MAINTENANCE_MODE`, redeploy, run `agendas` manually (RUN-030), verify `/api/health` and a seeded dog's Today.
5. Record the incident; repeat the restore drill within the month (RUN-102).

### RUN-092 Disk, connection, or rate-limit pressure

Supabase emails at thresholds. Disk: check `ai_calls`, `cron_runs`, and `dog_events` growth and the retention jobs; vacuum if needed; upgrade compute or disk. Connections: the app uses PostgREST so pressure comes from the CLI or a runaway script; find it with `pg_stat_activity`. Auth rate limits: raise limits in the dashboard only if the traffic is legitimate.

### RUN-093 Catalog export

Weekly or after any publish (RUN-041, RUN-043): `pnpm ops:export-catalog --env production` writes published frameworks and configs to `content/exports/` (gitignored, backed up by OneDrive). User data is never exported this way; Supabase backups cover it (ENV-008).

## 11. Routine

### RUN-100 Weekly review (fifteen minutes)

`ops_daily_health` trends; spend against ceiling; fallback rate by purpose; cron durations; PostHog funnel and trial-to-paid; Sentry issue trends; open Dependabot PRs (RUN-101); staging paused?; anything S3 from the week. Note findings in the week's `now.md` or an issue.

### RUN-101 Dependencies

Dependabot opens grouped PRs weekly. Each runs the full CI gates; merge when green. Major upgrades of Next.js, Supabase, the AI SDK, or Stripe get a story and a demo on a preview before merge. Update `environments-and-config.md` §7 when a pinned version changes.

### RUN-102 Quarterly

Rotate secrets due for review (RUN-020); review who has access to GitHub, Vercel, Supabase, Stripe, Sentry, PostHog and that 2FA is on everywhere; run a restore drill: `supabase db dump` from staging restored into a fresh local stack with the app started against it (a production backup never leaves production, ENV-008; the Pro backup restore itself is exercised once on production before launch while it has no users); review alert thresholds against reality (OBS-011); read the incident records for patterns.

## 12. Safety

### RUN-110 Report of harmful or wrong advice

When: an owner or trainer reports that the app recommended something unsafe or the AI text was wrong or off-tone.

1. Get the agenda item id or the approximate time and dog; find the `correlation_id`, `agendas.trace`, the `agenda_items.coaching` payload, and the `ai_calls` rows.
2. Classify: engine decision (a rule produced the item; check the framework stage text and the trace), AI text (post-checks should have caught banned terms, `ai-orchestration.md` §5.3), or escalation miss (a screen should have fired, SEC-030).
3. If AI text is at fault and could recur, disable the coaching job (RUN-051, per-job) until the fix is deployed; add the case to the golden eval (TEST-034).
4. If a framework stage is at fault, publish a corrected version (RUN-041) and record it in `content/research/<skill>.md` for the trainer reviewer.
5. If an excluded concern was missed, treat as S1: review the screening questions (`../product/safety-escalation.md`) and the note-interpretation routing, fix, and record the incident.

## 13. Incident record template

```
# YYYY-MM-DD <slug>
Severity: S1 | S2
Detected: <how, when (UTC)>
Impact: <who could not do what, for how long; counts only, no identities>
Timeline: <UTC times: detected, action, recovered>
Cause: <one paragraph>
Fix: <PR links>
Follow-ups: <story ids>
Decision-log: <D-xxx if a rule changed>
```

---
**Why**: A runbook for one operator must be readable on a phone at the moment something breaks, so every procedure is short, names its alert, and says how to confirm success. The procedures lean on properties the architecture already guarantees (idempotent crons and webhooks, immutable framework and config versions, fallbacks instead of errors, expand/contract migrations) so most recoveries are "run it again" or "publish the previous version" rather than a manual data repair. The mirror-leak procedure is here rather than in the security document because R-13 is the one incident where minutes matter and the first step (make the public repo private) is a single command.
