# Environments and Configuration

Status: written (Session 8). Owner: engineering. Decisions: D-056, D-058, D-072 (staging and production Supabase projects), D-075. Rule IDs: `ENV-`. Companions: `deployment.md` (how code moves between environments), `../architecture/tech-stack.md` §3 (the initial variable list this document supersedes in detail), `../architecture/security-and-privacy.md` §3 (secret handling rules SEC-010..014), `runbook.md` (rotation and recovery procedures).

## 1. The three environments

| | Local | Preview | Production |
|---|---|---|---|
| App | `pnpm dev` at `localhost:3000` | one Vercel deployment per branch push, behind Vercel Authentication | Vercel production deployment from `main` |
| `APP_ENV` | `local` | `preview` | `production` |
| Database and Auth | Supabase CLI local stack (Docker) | **staging** Supabase project, shared by every preview | **production** Supabase project |
| Schema | `supabase db reset` applies migrations and `seed.sql` | `db-migrate.yml` on PR open or update | `db-migrate.yml` on merge to `main` |
| Data | synthetic seeds; demo dogs via `pnpm seed:demo`; a framework imported by the curriculum owner or a synthetic fixture | synthetic seeds, demo dogs, Kit's test accounts, imported curriculum drafts and published versions | real users; Kit's test accounts flagged in `profiles.is_internal` |
| Engine config | version 1 from `engine.default.json` (seeded) | staging-published versions; may run a newer version than production; its published version sets a low `ai.globalDailyUsd` | published versions only |
| Frameworks | imported from `content/frameworks/` (Kit) or fixtures (`--allow-any-path`) | imported from `content/frameworks/` as drafts, published for testing | imported and published after staging verification (RUN-041) |
| AI | AI Gateway **dev** key, low spend limit; or `AI_PROVIDER=mock` for offline work | AI Gateway dev key | AI Gateway **production** key |
| Stripe | test mode; `stripe listen` forwards webhooks to `localhost:3000` | test mode; webhooks forwarded with the Stripe CLI during a test session (previews have no stable URL) | live mode; webhook endpoint registered on the production URL |
| Web push | local VAPID pair (`pnpm ops:vapid`) | staging VAPID pair | production VAPID pair |
| Crons | not scheduled; `pnpm ops:cron <job>` calls the local route | not scheduled (Vercel); invoked manually with the bearer token (RUN-030) | scheduled per `vercel.ts` |
| Email | Supabase local mail catcher (Inbucket) | Resend test domain; Supabase staging auth emails | Resend verified domain; Supabase production auth emails |
| Sentry | off (no DSN) | on, `environment=preview`, full trace sampling | on, `environment=production`, sampled traces |
| PostHog | off | off by default; on for a funnel check with `environment=preview` | on |

## 2. Supabase projects

Two hosted projects, **staging** and **production**, plus the CLI local stack. Both hosted projects are configured identically except for URLs and plan:

- Auth providers: email + password, Google OAuth, anonymous sign-ins (D-066) enabled in both. Password reset and confirmation emails use the Biscuit templates committed under `apps/web/supabase/templates/`.
- Site URL and redirect allowlist: staging allows the Vercel preview wildcard for this project (`https://*-<team>.vercel.app/**`) and `http://localhost:3000/**`; production allows only the production domain. Google's OAuth client lists only the Supabase callback URLs, so previews need no Google changes.
- Access to the database is through the Supabase client (PostgREST) from the app and the Supabase CLI for migrations; the app never opens a direct Postgres connection, so no pooler configuration is needed.
- Extensions: `pgcrypto`, `pg_stat_statements`, `pgtap` (test schema only, local).
- The service role key, database password, and access token are different per project and never shared (ENV-002).
- Staging is on the Free plan and pauses when idle for a week; production is on Pro before launch with daily backups (D-072, `deployment.md` §5).

## 3. Environment variables

Declared once in `apps/web/src/config/env.ts` with Zod and validated at build (TS-005). `.env.example` lists every name with a one-line comment and no value (SEC-010). "Public" means the value is shipped to the browser (`NEXT_PUBLIC_` prefix).

| Variable | Public | Local | Preview | Production | Created in |
|---|---|---|---|---|---|
| `APP_ENV` | no | `local` | `preview` | `production` | derived from `VERCEL_ENV` when unset |
| `APP_URL` | no | `http://localhost:3000` | the deployment URL (`VERCEL_URL`) | production domain | Vercel |
| `NEXT_PUBLIC_SUPABASE_URL` | yes | local stack | staging | production | Supabase project settings |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | yes | local stack | staging | production | Supabase project settings |
| `SUPABASE_SERVICE_ROLE_KEY` | no | local stack | staging | production | Supabase project settings; read only in `apps/web/src/db/service-client.ts` (TS-002) |
| `AI_GATEWAY_API_KEY` | no | dev key | dev key | production key | Vercel AI Gateway, one key per environment with its own spend limit |
| `AI_PROVIDER` | no | `gateway` or `mock` | `gateway` | `gateway` | app; `mock` returns fixture outputs for offline work and tests |
| `STRIPE_SECRET_KEY` | no | test | test | live | Stripe dashboard |
| `STRIPE_WEBHOOK_SECRET` | no | from `stripe listen` | from `stripe listen` session | live endpoint secret | Stripe |
| `STRIPE_PRICE_PREMIUM_MONTHLY`, `STRIPE_PRICE_PREMIUM_ANNUAL` | no | test prices | test prices | live prices | Stripe products |
| `VAPID_PUBLIC_KEY` | yes (via server) | local pair | staging pair | production pair | `pnpm ops:vapid` |
| `VAPID_PRIVATE_KEY` | no | local pair | staging pair | production pair | `pnpm ops:vapid` |
| `VAPID_SUBJECT` | no | `mailto:` founder address | same | same | app |
| `CRON_SECRET` | no | any string | random 32 bytes | random 32 bytes, different from preview | `openssl rand -base64 32`; Vercel sends it on scheduled runs |
| `MAINTENANCE_MODE` | no | unset | unset | unset; `1` makes crons and mutations return 503 and the app show the maintenance screen | Vercel (RUN-091) |
| `RESEND_API_KEY` | no | optional | test domain key | live key | Resend |
| `NEXT_PUBLIC_SENTRY_DSN` | yes | unset | staging-and-preview DSN | production DSN | Sentry project (one project, environments separate the data) |
| `SENTRY_AUTH_TOKEN` | no | unset | build-time only | build-time only | Sentry, for source map upload during the Vercel build |
| `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST` | yes | unset | unset unless testing | set | PostHog project |

GitHub Actions secrets (not application variables): `SUPABASE_ACCESS_TOKEN`, `SUPABASE_STAGING_PROJECT_REF`, `SUPABASE_STAGING_DB_PASSWORD`, `SUPABASE_PROD_PROJECT_REF`, `SUPABASE_PROD_DB_PASSWORD`, `PUBLIC_MIRROR_DEPLOY_KEY`. Production ones live in the `production` GitHub Environment.

## 4. Rules

| ID | Rule |
|---|---|
| ENV-001 | `apps/web/src/config/env.ts` is the only module that reads `process.env`. Everything else imports the typed `env` object. A lint rule forbids `process.env` elsewhere. |
| ENV-002 | Staging and production never share a secret: separate Supabase projects, Stripe test versus live keys, separate VAPID pairs, separate AI Gateway keys, different `CRON_SECRET`. A production value is never set on the preview environment. |
| ENV-003 | A unit test asserts that every variable declared in `env.ts` appears in `.env.example` and vice versa, so the example file cannot drift. |
| ENV-004 | Local secrets live in `apps/web/.env.local` (gitignored). They are assembled from `.env.example`, `supabase status -o env`, and the Stripe CLI; `vercel env pull --environment=development` MAY be used for the non-secret defaults. No secret is ever pasted into a doc, issue, PR, or chat transcript. |
| ENV-005 | A secret suspected of exposure is rotated the same day (`runbook.md` RUN-020, RUN-021). Long-lived keys are reviewed quarterly (RUN-102). VAPID keys rotate only with a reason because rotation invalidates every push subscription. |
| ENV-006 | Engine configuration and frameworks are database rows (`engine_config_versions`, `framework_versions`), not environment variables. The same JSON document is published to staging first and to production after verification (RUN-041, RUN-043). Production runs only published versions. |
| ENV-007 | Staging's published engine config sets a lower `ai.globalDailyUsd` than production so a runaway test cannot spend the production budget; the dev AI Gateway key additionally carries its own spend limit in the Gateway dashboard. |
| ENV-008 | Production data never leaves production. No production dumps to laptops or staging; debugging uses the admin tools, `agendas.trace`, and `ai_calls`, or a synthetic reproduction. Staging holds only synthetic data, demo dogs, and Kit's test accounts. |
| ENV-009 | Auth provider configuration is identical in staging and production (ENV §2); only URLs differ. A change to one project is made to the other in the same session and recorded in the PR that needed it. |
| ENV-010 | `AI_PROVIDER=mock` is allowed only when `APP_ENV` is `local` or in tests; `env.ts` rejects the combination otherwise. |
| ENV-011 | Scripts that mutate data (`seed:demo`, `core:import`, `ops:cron`) read `APP_ENV` and refuse to run against production unless passed `--production` and an explicit confirmation string; `seed:demo` refuses production unconditionally. |

## 5. Local setup

Prerequisites: Node.js LTS pinned in `.nvmrc` (use fnm or nvm), pnpm at the exact version in the root `package.json` `packageManager` field (install with `npm i -g pnpm@<version>` or the standalone installer; Corepack only on Node versions that bundle it), Docker Desktop, Supabase CLI, Stripe CLI, and optionally the Vercel CLI.

1. Clone the private repository (on Kit's machine it lives inside OneDrive, D-082; keep the pnpm store at its default location outside OneDrive) and run `pnpm install`. If you add the public mirror as a remote for inspection, disable its push URL at once: `git remote set-url --push public DISABLED`.
2. `supabase start` (first run pulls images). `supabase status -o env` prints the local URL and keys.
3. Copy `apps/web/.env.example` to `apps/web/.env.local` and fill in the local Supabase values, a Stripe test secret key, and any string for `CRON_SECRET`. Generate a VAPID pair with `pnpm ops:vapid`.
4. `supabase db reset` applies every migration and `seed.sql` (catalog tables and engine config version 1; never framework bodies, DM §7).
5. Load a framework: the curriculum owner runs `pnpm core:import content/frameworks/<skill>.v1.json`; anyone else runs `pnpm core:import packages/core/src/__fixtures__/frameworks/<synthetic>.json --allow-any-path`. Publish it from `/admin` (after Epic 8) or with `pnpm core:publish <versionId>` (local and staging only).
6. `pnpm seed:demo` creates demo accounts and dogs with synthetic history for the demo scripts.
7. `pnpm dev`. In another terminal, `stripe listen --forward-to localhost:3000/api/webhooks/stripe` and copy the printed signing secret into `.env.local`.
8. Crons: `pnpm ops:cron agendas` (or `reminders`, `purge`, `progress-audit`) calls the local route with the bearer token.
9. Auth emails arrive in the local mail catcher (`supabase status` prints its URL).

`pnpm test`, `pnpm test:db`, and `pnpm e2e` run the suites described in `testing-strategy.md` against the same local stack.

## 6. Configuration lifecycle

| Kind | Lives in | Changes by | Promotion |
|---|---|---|---|
| Engine config (`CFG-`) | `engine_config_versions`; version 1 seeded from `packages/core/src/config/engine.default.json` (CFG-004) | admin config editor publishes a new immutable version (D-024) | publish to staging, run the fixture scenarios and a seeded-dog check, then publish the same JSON to production (RUN-043) |
| Frameworks (`FS-`) | `framework_versions`; bodies come from `content/frameworks/` via `pnpm core:import` (ARC-008) | draft → validate → preview → publish in `/admin` | staging first, then production (RUN-041); dogs keep their locked version (FS-021) |
| Questionnaire definition | code (`apps/web/src/app/(app)/onboarding/questionnaire.ts`, versioned object) | pull request | deploys with the app |
| Copy and tone | code, per `../ux/content-and-tone.md` | pull request | deploys with the app |
| Alert thresholds and health checks | code (`apps/web/src/ops/health.ts`) | pull request | deploys with the app; these are operations numbers, not engine numbers, so CFG-001 does not apply |
| Feature flags | none in MVP | | |

## 7. Pinned versions

Versions are pinned exactly in `package.json` files and recorded here by S-01-01 when the workspace is scaffolded, then kept current by the dependency routine (RUN-101). Columns: tool, pinned version, where pinned, upgrade notes.

Tools to record: Node.js (`.nvmrc` and `engines`), pnpm (`packageManager`), Next.js, React, TypeScript, Tailwind CSS, shadcn/ui generator, Zod, Vercel AI SDK (`ai`) and the Gateway provider, `@supabase/supabase-js`, `@supabase/ssr`, Supabase CLI, Stripe SDK, Serwist, `web-push`, `@sentry/nextjs`, `posthog-js` and `posthog-node`, Vitest, Playwright, ESLint, Prettier, Resend SDK.

---
**Why**: Kit chose one shared staging database over per-PR database branches, so this document spends its effort on the two things that choice makes necessary: keeping staging and production from ever sharing a credential (ENV-002), and keeping scripts from touching production by accident (ENV-011). The variable matrix is written per environment because the most common deployment mistake in a small project is a production value on a preview; the `env.ts` single-reader rule and the example-file test exist so that a coding agent cannot add a variable in one place and forget the others.
