# RULES.md — non-negotiables for Biscuit

Short, absolute, and enforced where a machine can enforce them. Each rule names the document that owns the detail. `AGENTS.md` explains how to work so these hold. Rule ids are `RULE-`; they are stable and append-only.

## Secrecy and privacy

| ID | Rule | Owner |
|---|---|---|
| RULE-001 | Nothing under `content/` other than `content/README.md` is ever committed, to any remote. No negation rule is added to `.gitignore` for it. | D-058, `content/README.md` |
| RULE-002 | `packages/core/` is never mirrored to the public repository. Nobody pushes to the `public` remote; the mirror workflow with its allowlist and guards is the only writer. The one exception is Kit, by hand, inside the RUN-080 and RUN-081 incident procedures. | D-056, ARC-007 |
| RULE-003 | Public documents, PR titles, PR descriptions, commit subjects, issues, fixtures, and tests never quote private material: engine numbers, weights, thresholds, stage content, coaching text, prompt text, research notes. Reference by path and rule id only. | D-057, TEST-071 |
| RULE-004 | No secret value in any file, log, screenshot, test, or message. `.env.example` lists names only. Secrets live in Vercel, Supabase, and GitHub secret stores. | SEC-010, ENV-004 |
| RULE-005 | No user free text, email address, or name in logs, analytics events, Sentry, fixtures, incident records, or docs. Ids only. | SEC-045, OBS-002, OBS-007 |
| RULE-006 | Production data never leaves production: no dumps to laptops or staging, no production rows in fixtures. | ENV-008 |

## Engine

| ID | Rule | Owner |
|---|---|---|
| RULE-010 | Inside `packages/core/src/engine`, any import specifier that is not relative or `zod` fails lint: no `next`, `react`, `@supabase/*`, `ai`, `stripe`, Node built-ins in either spelling, or any other package. The lint rule and its severity are asserted by a test (TEST-009) and never weakened. | ARC-002, TS-001 |
| RULE-011 | No literal engine number in code. Every threshold, weight, window, cap, and duration is a config key with a default in `engine.default.json`, documented in `engine-config.md`. | CFG-001, D-017 |
| RULE-012 | Same `state`, `config`, and `now` produce byte-identical output. No randomness, no clock reads, no I/O inside the engine; lint forbids `Date`, `Math.random`, `crypto`, and `performance` there. | ENG-002, NFR-004, TEST-009 |
| RULE-013 | Every `ENG-`, `PM-`, `PE-`, `CFG-`, and `FS-` rule is covered by at least one tagged test; the coverage manifest is a required CI check. | TEST-001 |
| RULE-014 | Fixture frameworks are synthetic. The curriculum is never used as test data. Expected outputs change only with a written explanation in the PR. | TEST-004, TEST-005 |
| RULE-015 | Published framework and config versions are immutable. Corrections are new versions. A dog stays on its locked version until an explicit re-lock. | D-024, DM-002, FS-021 |
| RULE-016 | The AI never decides. It phrases, personalizes, asks, and interprets. Every decision about what a dog trains is the engine's and is traceable in `agendas.trace`. | D-020, ENG-060 |

## Data and access

| ID | Rule | Owner |
|---|---|---|
| RULE-020 | Row-level security is enabled on every table with user data and asserted by the pgTAP suite in CI. A policy change ships with its test. | SEC-001, TEST-021 |
| RULE-021 | Engine-owned tables are written only by server code through `engine-writes.ts` with the service role. Users write feedback only through `submit_feedback`. | ARC-003, DM-010, DM-011 |
| RULE-022 | The service role key is read in exactly one module and never reaches a client or a server component that renders user data. | TS-002, SEC-002 |
| RULE-023 | Migrations are forward-only, timestamped, never edited after they apply, and expand/contract so the previous app version still runs. | DEP-003, D-075 |
| RULE-024 | Framework bodies are never in migrations, seeds, or fixtures. They enter the database only through the import command from `content/`. | ARC-008, DM §7 |
| RULE-025 | Every server action validates its input with Zod before any database call. Retryable mutations carry an idempotency key and replays return the original result. | SEC-004, API-002 |

## AI layer

| ID | Rule | Owner |
|---|---|---|
| RULE-030 | Every model call goes through `runAiJob`. Direct SDK calls anywhere else fail lint. | AI-010, TS-004 |
| RULE-031 | Every AI output is schema-bound and post-checked. A failure of any kind is a fallback with `status = fallback`, never an error shown to the owner and never a retry loop. | AI-072, SEC-023 |
| RULE-032 | User text appears only in the user turn of a prompt. Other users' data never appears in any prompt. | SEC-021, SEC-022, AI-005 |
| RULE-033 | Per-user and global budgets are enforced from `ai_calls`; exhaustion degrades in the documented order and never blocks the owner. | AI-050..053, NFR-005 |
| RULE-034 | Prompt text is versioned in files; the active version is config. A prompt or model change ships with a live golden-eval report. | AI-015, TEST-034 |
| RULE-035 | Tests use the mock model. Live model calls in CI are forbidden. | TEST-031, TEST-034 |

## Safety

| ID | Rule | Owner |
|---|---|---|
| RULE-040 | Screening for excluded concerns runs server-side at onboarding and on note interpretation; a positive screen records the concern and shows the escalation flow. | SEC-030, `docs/product/safety-escalation.md` |
| RULE-041 | A skill in a dog's excluded concerns is never activated or recommended; the engine fails loudly on inconsistent state. | SEC-031, ENG-031 |
| RULE-042 | Banned terms (aversive tools and methods) never appear in generated or authored copy. The post-check and the copy review both enforce it. | AI-031, `ai-orchestration.md` §5.3, `docs/ux/content-and-tone.md` |
| RULE-043 | The disclaimer and the "not a substitute for a professional" copy are shown and their acceptance recorded. Referral copy is never removed to shorten a flow. | SEC-032, SAF rules |

## Code and quality

| ID | Rule | Owner |
|---|---|---|
| RULE-050 | TypeScript `strict: true` everywhere; no `any` in engine, AI, or database code. | TS table |
| RULE-051 | `process.env` is read only in `apps/web/src/config/env.ts`; a missing variable fails the build. | TS-005, ENV-001 |
| RULE-052 | Node.js runtime only; no Edge runtime, no Edge middleware for auth. | ARC-004 |
| RULE-053 | No new runtime dependency in `packages/core` without a decision-log row. New app dependencies stay within the stack table or get a row. | TS-001, D-080 |
| RULE-054 | Required CI checks are never skipped, disabled, or marked optional to get a merge through. A red check is fixed or the PR waits. | D-077, DEP-011 |
| RULE-055 | Never claim a check passed without running it. Paste the summary line in the PR. | AGENTS §4 |

## Process

| ID | Rule | Owner |
|---|---|---|
| RULE-060 | One story per pull request, normally one pull request open at a time (DEP-002), squash-merged to `main` of the private repo. No commits on `main`, no force pushes, no history rewrites on shared branches. | D-079, DEP-001, DEP-002 |
| RULE-061 | The demo checkpoint story of an epic is not merged and the next epic is not started until Kit approves in the PR. | D-071 |
| RULE-062 | Stop and ask Kit only for: product or engine behavior the docs do not cover, a new paid service or spend change, an irreversible action. Everything else is decided and, when it is a decision, recorded as an agent decision. | D-080 |
| RULE-063 | The decision log is authoritative and append-only. A doc that disagrees with it is a bug fixed in the same PR. Dates are absolute. | `docs/README.md`, decision-log header |
| RULE-064 | Behavior changes ship with the doc change and, where applicable, the decision-log row, in the same PR. `docs/README.md` statuses stay current. | epics DoD |
| RULE-065 | Nothing is run against production from a laptop except by a runbook procedure that says so. Scripts refuse production without an explicit flag; the demo seeder refuses it always. | DEP-004, ENV-011 |

## Product and UX

| ID | Rule | Owner |
|---|---|---|
| RULE-070 | Mobile first, three tabs, tokens from the visual design reference, 44 px touch targets, light and dark from the same tokens. | UX, VD, NFR-009, D-069 |
| RULE-071 | Copy follows `content-and-tone.md`: "we" voice, no emoji, no exclamation marks, no shaming the owner or the dog. New strings are added to that document in the same PR. | CT rules, D-067 |
| RULE-072 | The free tier narrows, it never blocks: feedback and progress are always available; the paywall gates content and AI depth only. | FM-011, FM-012, FM-021 |
| RULE-073 | The full Training Path is shown before any account or email is requested. | D-066, UF-1 |
| RULE-074 | Today is computed in the owner's timezone; distances are stored with units and displayed per locale. | TS-006, TS-007, NFR-008 |

---
**Why**: These are the rules whose violation would be expensive or embarrassing: a leak of the engine or curriculum, a cross-tenant read, an unsafe recommendation, a number hard-coded where the product's whole premise is tunability, or a merge that skipped the checks. Everything else is guidance in `AGENTS.md` and detail in `docs/`. Each rule names the document that owns it so that a rule here is never the only place a requirement lives.
