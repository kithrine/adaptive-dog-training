# Testing Strategy

Status: written (Session 8). Owner: engineering. Decisions: D-020 (engine fixture suite is a launch gate), D-058 (curriculum never in git or tests), D-071 (demo checkpoints), D-077 (CI gates). Rule IDs: `TEST-`. Requirements served: NFR-004 (determinism), NFR-002/003 (performance), NFR-006 (isolation), NFR-009 (accessibility). Companions: `deployment.md` §4 (where these run), `../../packages/core/docs/adaptive-engine-spec.md` §12 (the engine's testing contract), `../../packages/core/docs/ai-orchestration.md` §9 (AI evaluation), `../architecture/data-model.md` §4 (the RLS matrix under test).

## 1. Principles

- **The engine is tested with fixtures, not mocks.** Inputs and expected outputs are files; a test is a comparison. Every private rule id is traceable to at least one fixture.
- **Synthetic curriculum only.** Fixture frameworks are invented; nothing under `content/` is read by a test (D-058, ARC-008).
- **AI is tested at its boundaries.** Schemas, post-checks, budgets, and fallbacks are deterministic and run in CI with recorded outputs; live model evaluation is a manual, capped step.
- **Access control is a test suite.** The RLS matrix is asserted by database tests, not reviewed by eye.
- **End to end covers the flows an owner must complete**, on a phone viewport, and nothing more.
- **Kit verifies epics, tests verify stories** (D-071).

## 2. Layers

| Layer | Tool | Location | When |
|---|---|---|---|
| Engine fixtures and properties | Vitest (own project), fast-check | `packages/core/src/**/*.test.ts`, `packages/core/src/__fixtures__/` | every PR |
| Schema and config validation | Vitest | `packages/core/src/{frameworks,config}/**/*.test.ts` | every PR |
| AI jobs (deterministic) | Vitest with the AI SDK mock model | `packages/core/src/ai/**/*.test.ts` | every PR |
| Golden eval (recorded) | Vitest over recorded outputs | `packages/core/src/ai/evals/` | nightly, and on any prompt version change |
| Golden eval (live) | `pnpm ai:eval --live` | same, writes a dated report | manual, before publishing a prompt or model change |
| App unit and component | Vitest, Testing Library | `apps/web/src/**/*.test.ts(x)` | every PR |
| Server actions and queries | Vitest against the Supabase local stack | `apps/web/src/**/*.int.test.ts` | every PR |
| Database: migrations, RLS, functions | pgTAP via `supabase test db` | `apps/web/supabase/tests/` | every PR |
| End to end | Playwright, mobile emulation | `apps/web/e2e/` | `@smoke` every PR; full nightly |
| Accessibility | axe through Playwright | inside the e2e specs | with the e2e runs |
| Performance | Lighthouse CI; Vitest timing on fixtures | `apps/web/lighthouse/`, core | nightly; every PR for the engine timing |
| Security | pgTAP, Vitest, gitleaks, mirror guard | across the above; `.github/workflows/ci.yml` | every PR |
| Manual | demo checkpoint scripts in `../stories/epic-*.md`; device matrix | | end of each epic |

## 3. Engine

| ID | Rule |
|---|---|
| TEST-001 | Every `ENG-`, `PM-`, `PE-`, `CFG-`, and `FS-` rule id MUST be covered by at least one test tagged with a `// @rule ENG-020 ENG-021` comment on the line above its `it(` or `test(`. `pnpm core:coverage` parses the rule ids from `packages/core/docs/*.md`, compares them with the tags, and fails when any id is uncovered or any tag names an id that does not exist. Until Epic 05 completes, `packages/core/expected-uncovered.json` lists ids not yet implemented; the script fails if a listed id is in fact covered (so the list only shrinks), and the list MUST be empty by S-05-11. |
| TEST-002 | Scenario fixtures live in `packages/core/src/__fixtures__/scenarios/<name>/` as `state.json`, `config.json`, `now.txt`, and `expected.json`. The test runs `generateAgenda(state, config, now)` and deep-equals the output; it then runs it a second time and asserts the serialized output is byte-identical (ENG-002, NFR-004). |
| TEST-003 | Required scenarios: Puppy A and Puppy B from the progression methodology; the four priority scenarios from the priority doc; comeback after 5 and after 14 days; capacity trimming; group cap; version locking (publishing a new framework version changes nothing for a locked dog); free versus premium entitlement locking; an excluded concern blocking activation (ENG-031); tally-derived versus rating-derived signals including Partly and No with zero attempts (ENG-020a..c); the age-window and biology gates at their boundaries. |
| TEST-004 | Fixture frameworks are synthetic: invented skill ids and names, invented stage text and coaching lines, realistic structure and field coverage. Their README states that they are not the curriculum and MUST NOT be replaced by it. When the v1 curriculum introduces a schema field the fixtures lack, the fixtures gain a synthetic use of it (S-12-13). |
| TEST-005 | Expected outputs change only with an explanation. `-u` style snapshot updates are forbidden in CI. A PR that changes any `expected.json` lists the rule ids whose behavior changed and why; the reviewer (Kit at the demo checkpoint, the agent in the PR text) can see the diff. |
| TEST-006 | Validation is table-driven: for each `CFG-` and `FS-` rule there is a minimal invalid document and the test asserts the violation list contains exactly that id. `engine.default.json` and every synthetic fixture framework validate clean. |
| TEST-007 | Property tests with fast-check cover invariants that fixtures cannot enumerate: confidence stays within its bounds; priority ranking is monotonic in each term with the others fixed; no agenda exceeds the dog's capacity or the group cap; the engine never selects a skill in `excluded_concerns`; serialization round-trips. Seeds are fixed so failures reproduce. |
| TEST-009 | A test asserts the engine lint block: `no-restricted-imports` at severity `error` with a restricted set covering every non-relative specifier other than `zod`, plus the determinism restrictions on `Date`, `Math.random`, `crypto`, and `performance`; a static test walks `src/engine` imports and asserts each is relative or `zod` (RULE-010, RULE-012). |
| TEST-008 | Engine timing: a Vitest test runs the largest scenario fixture 50 times and asserts the mean is under the budget the architecture assumes for regeneration (NFR-003 allocates the engine well under one second). The number lives in the test with a comment. |

## 4. Application

| ID | Rule |
|---|---|
| TEST-010 | Pure helpers have unit tests, with explicit cases for the traps: timezone and "today" across DST transitions and the midnight boundary (TS-007); unit conversion (TS-006); entitlement derivation for every state in `../product/freemium-model.md` §1; idempotency key handling. |
| TEST-011 | Component tests cover the feedback sheet's branches (Yes; Partly and No with attempts including zero; tally on and off; reason chips), the Training Path explanation rendering from a trace, and the locked-item card, using Testing Library against the real shadcn components. |
| TEST-012 | Server actions run as integration tests against the local Supabase stack with a real user session: onboarding completion creates the expected rows and locks versions; `submitFeedback` replays return the original result and write nothing twice (API-002); anonymous-to-account linking keeps the dog (D-066); admin actions are rejected for non-admins. |
| TEST-013 | Route handlers: cron routes reject a missing or wrong bearer (SEC-012); the Stripe webhook rejects a bad signature and ignores a replayed event id (SEC-011); the coaching stream falls back to the template when the AI mock fails. |

## 5. Database

| ID | Rule |
|---|---|
| TEST-020 | Migrations apply from scratch on every PR (`supabase db reset` in CI). The generated types are regenerated and diffed against `apps/web/src/db/types.ts`; a difference fails the build. |
| TEST-021 | The RLS matrix in `../architecture/data-model.md` §4 is asserted by pgTAP: for every table and every role (anonymous, user A, user B, admin, service) and operation, the expected allow or deny. User A reading user B's dogs, agendas, items, or progress is the canonical failing case (NFR-006). |
| TEST-022 | `submit_feedback` is tested for each valid transition, each rejected transition (completed item, foreign item, malformed payload), and the enqueue side effect (DM-011). |
| TEST-023 | `rebuild_progress` parity: seed a dog with a synthetic history, compare the materialized `skill_progress` with a rebuild, assert equality; then corrupt the materialized row and assert the rebuild restores it (DM-020, DM-021). |
| TEST-024 | Purge selection: soft-deleted accounts older than 30 days and anonymous users idle for 7 days are selected; everything else is not (DM-006, §9). |

## 6. AI layer

| ID | Rule |
|---|---|
| TEST-030 | Post-checks are unit tested with positive and negative cases: banned terms (`ai-orchestration.md` §5.3), action echoed, length and tone band, no invented numbers, follow-up only when triggered. |
| TEST-031 | Fault injection (AI-072): timeout, refusal, malformed output, schema mismatch, budget exhausted, and provider error each produce the documented fallback with `status = fallback`, an `ai_calls` row, and no user-visible error, using the AI SDK's mock language model. |
| TEST-032 | Budgets (AI-050, AI-051): the degradation order is asserted job by job as the per-user counters and the global ceiling are exhausted. |
| TEST-033 | Prompt layering: a snapshot test over the assembled prompt asserts the static layers are byte-stable across calls (so the cache breakpoint holds) and that user text appears only in the user turn (SEC-021). |
| TEST-034 | Golden eval (AI-070): at least 50 cases of (reason object, feedback, expected properties). In CI the cases run against recorded model outputs committed under `packages/core/src/ai/evals/recordings/` (private repo) and assert the property checks. `pnpm ai:eval --live` re-records with the configured models under a USD cap passed on the command line and writes a dated report; it is run before any change to `ai.promptVersions` or `ai.models` and the report is linked in the PR. |
| TEST-035 | Rendering property test (AI-071): for every synthetic fixture framework, every exercise renders with a sample dog through the mock model and passes the post-checks. |

## 7. End to end

| ID | Rule |
|---|---|
| TEST-040 | Playwright runs with a phone device profile (one iPhone and one Pixel emulation) against `next start` and the local stack, seeded by `pnpm seed:demo`. Desktop Chrome runs the admin specs. |
| TEST-041 | Flows, each its own spec: (1) anonymous onboarding to the Training Path and account creation; (2) the daily loop: Today → exercise → tally → feedback for Yes, Partly, and No → coaching card → tomorrow's agenda changed; (3) skip and started-session immutability; (4) trial end → locked items → Checkout redirect asserted → a signed test webhook event unlocks premium; (5) admin publishes a framework version and a locked dog is unaffected; (6) offline: Today readable and feedback queued with the network off, replayed on reconnect; (7) a positive safety screen shows the escalation flow and blocks the concern's skills. |
| TEST-042 | `@smoke` is flows 1 and 2 and runs on every PR. The full set runs nightly and before each demo checkpoint. |
| TEST-043 | axe checks run on Today, Exercise, the feedback sheet, each onboarding screen, and the paywall; serious and critical violations fail (NFR-009). Touch targets are asserted at 44 px minimum on the primary controls. |
| TEST-044 | Stripe's hosted Checkout page is not driven by Playwright. The spec asserts the redirect URL and then posts a webhook event signed with the test secret; the real Checkout is exercised manually in the Epic 9 demo. |

## 8. Performance

| ID | Rule |
|---|---|
| TEST-050 | Lighthouse CI runs nightly against the production landing and sign-in pages and against a seeded Today on a preview using a stored auth state, with a simulated mid-range phone on 4G. Budgets: Today LCP within the NFR-002 target at p75 across runs; initial JavaScript for Today under 200 KB compressed; no layout shift on the agenda list. Breaches fail the nightly run and open an issue. |
| TEST-051 | Regeneration time (NFR-003) is measured in production from `feedback_submitted.duration_ms` (PostHog) and reviewed weekly (RUN-100); the engine's share is bounded by TEST-008. |

## 9. Security

| ID | Rule |
|---|---|
| TEST-060 | Required on every PR: the RLS suite (TEST-021), cron bearer and webhook signature tests (TEST-013), the admin gate test (TEST-012), a header test asserting HSTS and the content security policy on a built page (SEC-013), gitleaks over the diff, and the mirror guard dry run (forbidden paths and the private marker). |
| TEST-061 | Nightly: `pnpm audit --prod` as a report; Dependabot handles the fixes (RUN-101). |
| TEST-062 | The launch checklist in `../architecture/security-and-privacy.md` §7 is evidence-based: each item links to a passing CI job or a dated manual record in the launch PR (S-11-03). |

## 10. Test data

| ID | Rule |
|---|---|
| TEST-070 | `seed.sql` seeds catalog tables and engine config version 1 only. `pnpm seed:demo` creates the demo accounts and dogs named in the demo scripts with synthetic histories of configurable length, using whichever frameworks are published in the target environment. It refuses to run when `APP_ENV` is `production` (ENV-011). |
| TEST-071 | No test, seed, fixture, or recording contains curriculum text, research notes, or a production export. The mirror guard and a grep for the private marker over the mirror dry-run tree run in CI; a human check for curriculum content is part of the PR definition of done (`../stories/epics.md`). |
| TEST-072 | Recorded AI outputs under `evals/recordings/` are produced from synthetic fixtures only and are reviewed before commit like any other file in the private repo. |

## 11. CI gates

| Gate | Runs | Blocks merge |
|---|---|---|
| lint, typecheck | every PR | yes |
| unit: core, web | every PR | yes |
| engine rule coverage manifest (TEST-001) | every PR | yes |
| database: migrations from scratch, types drift, pgTAP | every PR | yes |
| build (`pnpm --filter @biscuit/web build`) | every PR | yes |
| e2e `@smoke` (TEST-042) | every PR | yes |
| secret scan, mirror guard (TEST-060) | every PR | yes |
| full e2e, axe | nightly, before demo checkpoints | opens an issue |
| Lighthouse budgets (TEST-050) | nightly | opens an issue |
| recorded golden eval (TEST-034) | nightly, and on prompt or model change | yes on prompt or model change |
| live golden eval | manual with a cap | required evidence for prompt or model PRs |
| dependency audit | nightly | report |

Target: PR CI under ten minutes. If the database job becomes the long pole, it is split so pgTAP runs only when migrations, policies, or functions change.

## 12. Manual verification

- **Demo checkpoints**: the last story of each epic in `../stories/` is a five-minute phone script run on the preview URL by Kit (D-071).
- **Device matrix**: current iOS Safari (installed and in-browser), current Android Chrome (installed and in-browser), desktop Chrome for admin. Checked at the Epic 7, 10, and 11 checkpoints.
- **Real session**: before launch, Kit runs at least one real training session with a real dog through the installed app and files what felt wrong as stories. This is the only test that measures the 30-second feedback gate (roadmap).
- **Trainer review** of the curriculum is a launch gate, not a test (D-030); it is recorded in `content/research/`, outside git.

---
**Why**: The engine is the asset, so the strategy spends its rigor there: fixtures for every rule, a manifest that proves it, byte-identical reruns for determinism, and properties for the invariants fixtures cannot enumerate. Everything else follows the chat's original warning about an LLM in the loop by testing the AI where it is deterministic (schemas, budgets, fallbacks) and treating live-model quality as a capped, recorded evaluation rather than a flaky CI step. RLS as a pgTAP suite comes from the security document's insistence that isolation be tested, and the synthetic-only rule keeps the curriculum out of every artifact a test could leak.
