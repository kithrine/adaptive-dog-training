# Epic 01 — Foundation

Goal: a private pnpm workspace that deploys to Vercel from the private repo, with Supabase schema v1, auth, CI, and the guardrails that keep the engine pure. Exit: sign up on a phone and see an empty Today on a preview URL.

References: `../architecture/architecture.md`, `../architecture/tech-stack.md`, `../architecture/data-model.md`, `../architecture/security-and-privacy.md`.

## S-01-01 Workspace scaffold (M)

As the maintainer I want a pnpm workspace with `apps/web` (Next.js App Router, TypeScript strict, Tailwind, shadcn/ui) and `packages/core` so that app and engine have the boundary the architecture requires.

- Given a fresh clone, when I run `pnpm install && pnpm dev`, then the app serves a placeholder home at `localhost:3000` and `@biscuit/core` is importable from `apps/web`.
- Given the repo root, then `pnpm-workspace.yaml`, root `package.json` scripts (`dev`, `build`, `lint`, `typecheck`, `test`), `.nvmrc`/engines (Node LTS), Prettier and ESLint configs exist and pass.
- Given the mirror allowlist (ARC-007), then only the allowlisted paths appear in the public mirror after merge (verified by the mirror run and the public repo's top level); the root `README.md` status line reflects the scaffold; `LICENSE` is added once Kit has chosen the license (decision-log row).

Refs: ARC-001, ARC-006, TS-001..007, D-056.

## S-01-02 Engine purity guardrails (S)

As the maintainer I want lint and test rules that stop framework or I/O code from entering the engine so that ARC-002 is enforced, not hoped.

- Given `packages/core/src/engine`, when a file imports any non-relative specifier other than `zod` (for example `next`, `react`, `@supabase/*`, `ai`, `stripe`, `node:fs`, `fs`, `node:http`), then `pnpm lint` fails with a message naming ARC-002; when a file references `Date`, `Math.random`, `crypto`, or `performance`, then lint fails naming ENG-002.
- Given the lint configuration, then a test asserts its severity and restricted set, and a static test asserts every engine import is relative or `zod` (TEST-009).
- Given `packages/core`, then it has its own Vitest project runnable with `pnpm --filter @biscuit/core test`.
- Given `packages/core/package.json`, then its only runtime dependency is `zod`.

Refs: ARC-002, TS-001, NFR-004.

## S-01-03 Supabase project and migrations v1 (L)

As the maintainer I want the schema from the data model as SQL migrations with RLS so that every later story writes to the right tables with the right access.

- Given `supabase start` locally, when migrations apply, then all tables in `data-model.md` §3 exist with enums, foreign keys, indexes (§6), and `trial_ledger`, `tally_mode`, `reason_chips` (§8–9).
- Given RLS policies per §4, when the policy test suite runs, then a user cannot read another user's dogs, agendas, or items, cannot write `skill_progress` or `agendas`, and can update only feedback columns of their own `agenda_items` through `submit_feedback`.
- Given `profiles`, then a trigger creates the row on `auth.users` insert with the timezone from the signup metadata; `trial_started_at` and `trial_ends_at` are set by the account-creation and link paths, not by the trigger (FM-002, D-066).
- Given `supabase gen types`, then generated types are committed to `apps/web/src/db/types.ts`.
- Given seeds, then `breeds`, `skill_groups`, `skills`, and the first `engine_config_versions` row exist, and no framework bodies are seeded (DM §7).

Refs: DM-001..022, SEC-001, SEC-005, NFR-006.

## S-01-04 Auth: email, Google, anonymous (M)

As an owner I want to sign up with email or Google, and to start anonymously, so that onboarding can happen before an account (D-066).

- Given the sign-up screen, when I use email + password or Google, then I land in the app with a `profiles` row.
- Given a first visit, when onboarding starts, then an anonymous Supabase session exists and can own `dogs` and `assessments`.
- Given an anonymous session with data, when I create an account, then the session is linked (same user id) and the data remains.
- Given a password reset request, then the email flow completes and I can sign in with the new password.
- Given server components and actions, then they use the `@supabase/ssr` session client; the service client is used only in `apps/web/src/db/service-client.ts`.

Refs: FR-001, FR-002, FR-005, TS-002, SEC-002.

## S-01-05 Environment schema and secrets (S)

As the maintainer I want environment variables validated at boot so that a missing secret fails the build, not a request.

- Given `src/config/env.ts` with Zod, when a required variable is missing, then `pnpm build` fails naming it.
- Given `.env.example`, then it lists every variable from `../ops/environments-and-config.md` §3 with no values.
- Given Vercel, then `vercel env` holds the values per environment and none are in the repo.

Refs: TS-005, SEC-010.

## S-01-06 CI and Vercel preview (M)

As the maintainer I want CI on every PR and preview deployments so that each demo checkpoint has a URL.

- Given a PR to `main` on the private repo, when CI runs, then lint, typecheck, unit tests, core fixtures, and RLS policy tests run and must pass before merge.
- Given a push to a branch, then Vercel creates a preview deployment connected to the staging Supabase project.
- Given a merge to `main`, then production deploys and the mirror workflow runs.
- Given `vercel.ts`, then the purge (daily) and progress-audit (nightly) crons are declared with `CRON_SECRET` protection on their routes; the agendas (hourly) and reminders (15 min) crons are declared in S-04-02 and S-10-05 once the Vercel project is on Pro (`../ops/deployment.md` §5).

Refs: ARC 3.4, SEC-012, `../ops/deployment.md`.

## S-01-07 App shell with tabs (M)

As an owner I want the three-tab shell, theme tokens, and dark mode so that every later screen lands in the right frame.

- Given the authenticated area, then Today, Progress, {Dog} tabs render with the visual tokens from `visual-design-reference.md` and respond to system dark mode with a settings override (D-069).
- Given a phone viewport, then tap targets are ≥ 44 px and the layout has no horizontal scroll from 360 px up; on desktop the app column is centered at 480 px.
- Given Today with no agenda, then the empty state copy from `content-and-tone.md` §8 shows.

Refs: UX-010, UX-040..044, VD-001..004, NFR-009.

## S-01-08 Demo checkpoint (S)

- Given the preview URL on Kit's phone, when the script "create account with email, see empty Today, switch to dark mode, sign out, sign in with Google" is followed, then every step works and the walkthrough takes under five minutes.
- Then Kit approves in the PR or sends it back with notes.
