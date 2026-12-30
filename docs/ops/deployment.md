# Deployment

Status: written (Session 8). Owner: engineering. Decisions: D-056 (private source of truth, filtered public mirror), D-072 (staging and production Supabase projects), D-074 (continuous deployment on merge), D-075 (migrations applied by CI, expand/contract). Rule IDs: `DEP-`. Companions: `environments-and-config.md` (what each environment contains), `observability.md` (what we watch after a deploy), `runbook.md` (what to do when a deploy goes wrong), `testing-strategy.md` (what CI runs).

## 1. Pipeline

```
branch push
  ├─► GitHub Actions  ci.yml            lint · typecheck · unit (core + web) · rule coverage
  │                                     db tests (RLS, functions) · build · smoke e2e
  │                                     secret scan · mirror guard            → required checks
  ├─► GitHub Actions  db-migrate.yml    PR with migration files → supabase db push (staging)
  └─► Vercel          preview deploy    apps/web against the staging Supabase project → URL on the PR

PR review            tests green · demo checkpoint on the preview URL at epic end (D-071)

squash-merge → main
  ├─► db-migrate.yml  main → supabase db push (production)
  ├─► Vercel          production deploy from main
  ├─► mirror-public.yml                 allowlisted subset → kithrine/adaptive-dog-training
  └─► ci.yml on main  same checks, recorded (not blocking: main is already merged)

after deploy         Sentry release = commit sha · /api/health smoke · alerts (observability.md §5)
```

## 2. Rules

| ID | Rule |
|---|---|
| DEP-001 | Every change reaches production by a squash-merge to `main` of the private repository. `main` is protected: no direct pushes, no force pushes, `ci.yml` required checks green. Production deploys automatically from `main` (D-074). |
| DEP-002 | One pull request SHOULD be open against `main` at a time because all previews share one staging database (D-072). When two are open, the one carrying migrations merges first and the other rebases before its migrations are applied to staging. |
| DEP-003 | Migrations are forward-only, timestamped SQL files in `apps/web/supabase/migrations/`. An applied migration is never edited; a mistake gets a new migration. Every migration is expand/contract: the application version before and after the migration MUST both run against the migrated schema, because the Vercel deploy and the migration job run concurrently and either can finish first (D-075). |
| DEP-004 | `db-migrate.yml` applies migrations to staging when a pull request that touches `apps/web/supabase/migrations/**` opens or updates, and to production on every push to `main`. It is the only path that changes a hosted schema; nobody runs `supabase db push` against production from a laptop except in the restore procedure (`runbook.md` RUN-091). |
| DEP-005 | Preview deployments connect to the staging Supabase project and to Stripe test mode and MUST NOT hold a production secret. Variables are scoped per Vercel environment (`environments-and-config.md` §3). |
| DEP-006 | Preview deployments stay behind Vercel Deployment Protection (Vercel Authentication). For a phone demo Kit signs in to Vercel on the phone once, or uses a shareable link on the Pro plan. Protection is never turned off: previews hold staging credentials and seeded demo accounts. Production is public. |
| DEP-007 | Crons are declared in `apps/web/vercel.ts` and are scheduled only on the production deployment; Vercel does not schedule crons for previews. Cron routes are exercised on previews and locally by invoking them with the bearer token (`runbook.md` RUN-030) and are verified on production before launch while production has no users (Epic 11). |
| DEP-008 | Rollback for an application regression is Vercel Instant Rollback to the previous production deployment (or a redeploy of the previous commit), followed the same day by a revert PR so `main` matches what is live. Database changes are never rolled back; a corrective forward migration is written (`runbook.md` RUN-012). |
| DEP-009 | The Sentry release name and the `x-biscuit-release` response header both equal the short commit sha from `VERCEL_GIT_COMMIT_SHA`. Source maps are uploaded during the Vercel build. A bug report from a phone can therefore be matched to a deploy. |
| DEP-010 | `mirror-public.yml` runs on every push to `main`. A mirror failure is an alert, not a production blocker; the fix is a follow-up PR. The deploy key is the only writer of the public repository; nobody pushes to the `public` remote by hand except Kit inside the RUN-080 and RUN-081 incident procedures (ARC-007, R-13). |
| DEP-011 | A hotfix follows the same path as any change (branch, PR, CI, squash-merge). CI may be reduced to the required checks but never skipped. If production is down and CI is the bottleneck, roll back first (DEP-008), then fix on a branch. |
| DEP-012 | Docs-only changes do not trigger an app build: the Vercel "Ignored Build Step" exits 0 when the diff touches only `docs/**`, `content/**`, or `*.md` at the root. The mirror still runs so public docs stay current. |
| DEP-013 | Production exists from Epic 1 with no users so that the pipeline is real from the first story. Until launch it holds only Kit's test accounts and is treated as production anyway (no shortcuts, no shared secrets). |

## 3. Vercel project

One Vercel project, connected to the private GitHub repository `kithrine/biscuit`.

| Setting | Value |
|---|---|
| Root Directory | `apps/web` |
| Framework preset | Next.js |
| Node.js version | the LTS pinned in `.nvmrc` (`environments-and-config.md` §7) |
| Install command | `pnpm install --frozen-lockfile` (run from the repo root; Vercel detects the workspace) |
| Build command | `pnpm --filter @biscuit/web build` (`@biscuit/core` is consumed as TypeScript source through Next.js `transpilePackages`; it has no build artifact) |
| Production branch | `main` |
| Ignored Build Step | script in `apps/web/scripts/vercel-ignore.sh` implementing DEP-012 |
| Deployment Protection | Vercel Authentication on previews (DEP-006) |
| Functions | Node.js runtime, Fluid Compute (ARC-004); max duration raised for `/api/cron/*` routes in `vercel.ts` |
| Crons | `/api/cron/purge` daily and `/api/cron/progress-audit` nightly from Epic 1 (the two daily crons Hobby allows); `/api/cron/agendas` hourly from Epic 4 and `/api/cron/reminders` every 15 min from Epic 10, both on Pro (§5); each with `CRON_SECRET` (SEC-012). Until the agendas cron exists, Today generates on demand (ARC 3.2). |
| Environment variables | per environment, see `environments-and-config.md` §3; system variables exposed (`VERCEL_ENV`, `VERCEL_GIT_COMMIT_SHA`) |
| Domains | `*.vercel.app` until the custom domain is bought (launch task); `APP_URL` follows the domain |

## 4. GitHub Actions workflows

| Workflow | Trigger | Jobs | Secrets |
|---|---|---|---|
| `ci.yml` | pull request; push to `main` | `check`: install, lint, typecheck, unit tests (core and web), rule coverage manifest, build. `db`: Supabase CLI local stack, `supabase db reset`, pgTAP suite (`supabase test db`), generated types drift check. `e2e-smoke`: Playwright `@smoke` against `next start` and the local stack. `secrets`: gitleaks over the diff. `mirror-guard`: dry run of the allowlist copy with the same forbidden-path and marker checks as the mirror. Details in `testing-strategy.md` §11. | none beyond `GITHUB_TOKEN` |
| `db-migrate.yml` | pull request touching `apps/web/supabase/migrations/**` (staging); push to `main` (production) | `supabase link --project-ref` then `supabase db push`; prints the applied migration list to the job summary | `SUPABASE_ACCESS_TOKEN`, `SUPABASE_STAGING_PROJECT_REF`, `SUPABASE_STAGING_DB_PASSWORD`, `SUPABASE_PROD_PROJECT_REF`, `SUPABASE_PROD_DB_PASSWORD` (production ones live in the `production` GitHub Environment) |
| `mirror-public.yml` | push to `main`; manual | allowlist copy, hard guards, push with the deploy key (ARC-007) | `PUBLIC_MIRROR_DEPLOY_KEY` |
| `nightly.yml` | schedule (daily, early morning US Mountain) | full Playwright suite against `next start` and the local stack; Lighthouse CI against the production landing and sign-in pages; recorded golden eval (AI-070, no live model); `pnpm audit --prod` (report only) | none |

Dependency updates arrive as grouped weekly Dependabot pull requests and go through the same checks (`runbook.md` RUN-101).

## 5. Plans and recurring cost

| Service | Until | Then | Why the step up |
|---|---|---|---|
| Vercel | Hobby through Epic 3 | Pro from Epic 4 | Hobby schedules crons at most once a day and forbids commercial use; the hourly agenda cron (Epic 4), the 15-minute reminder cron (Epic 10), and paid subscriptions (Epic 9) all need Pro. Pro also brings Instant Rollback and shareable preview links. |
| Supabase staging | Free | Free | Pauses after a week idle; unpausing is a dashboard click (`runbook.md` RUN-090). Acceptable for a test database. |
| Supabase production | Free (Epics 1–10) | Pro before Epic 11 launch gates | Free pauses idle projects and has no backups; production MUST be on Pro with daily backups before the first paying user (D-072). |
| Sentry | Developer (free) | Team when the free event quota is exceeded | 5k errors a month covers pre-launch and early users. |
| PostHog | Free | Free | Generous event quota; no session recording (OBS-008). |
| Resend | Free | Pro when the daily email limit binds | Weekly summaries are P1. |
| AI Gateway | usage-based | usage-based | Bounded by `ai.globalDailyUsd` (AI-053) and per-key spend limits (ENV-007). |
| Stripe | per transaction | per transaction | Stripe Tax adds a per-transaction fee; accepted (D-048). |
| Domain | none | one domain at launch | `APP_URL`, Supabase redirect allowlist, Stripe redirect URLs, and VAPID subject change with it. |

Verify plan limits against the vendors' current pricing pages when each step is reached; the table records the reasons, not the prices.

## 6. First production deploy (Epic 1) and launch (Epic 11)

Epic 1 (S-01-06) sets up: the Vercel project and its environment variables; both Supabase projects with Auth providers enabled identically (ENV-010); the GitHub Environments and secrets; branch protection on `main`; the two daily crons (purge, progress-audit; the hourly and 15-minute crons arrive with Epics 4 and 10 on Pro); the Ignored Build Step; and one end-to-end run of the pipeline (branch → preview → merge → production → mirror) with a visible release header.

Epic 11 (S-11-06) adds before launch: Supabase production on Pro with daily backups confirmed, one backup restore exercised on production while it has no users, and the dump-and-restore drill done (RUN-102); the custom domain and every URL that depends on it; Stripe live keys and the live webhook endpoint; Sentry alert rules and cron monitors live (observability.md §5); the uptime monitor on `/api/health`; the security checklist (`../architecture/security-and-privacy.md` §7) with evidence linked in the PR.

---
**Why**: Kit asked for an automated flow (branch, commits, push, PR, squash-merge) and chose continuous deployment on merge over manual promotion or tagged releases: the PR preview plus the demo checkpoint already is the review, and a second gate would duplicate it while hiding integration bugs on an unreleased `main`. Two Supabase projects rather than per-PR branching is the cheapest arrangement that keeps a broken migration away from real users; its one cost, shared staging, is paid with DEP-002 and the expand/contract rule, which a solo project with serialized PRs can afford. Crons running only on production is a Vercel constraint, not a choice, so the document says how they are tested instead of pretending previews run them.
