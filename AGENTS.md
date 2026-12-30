# AGENTS.md — how to work on Biscuit

This file is the operating manual for any coding agent working in this repository (Claude Code is the primary one; `CLAUDE.md` points here). `RULES.md` is the short list of non-negotiables; this document explains how to work so that those rules hold without effort. Product and technical truth lives in `docs/` and `packages/core/docs/`; this file never restates it, it tells you where to look and in what order.

Status: written (Session 9). Decisions: D-032 (agent-automated workflow), D-056..D-058 (private source, public mirror, curriculum outside git), D-070 (walking skeleton), D-071 (demo checkpoint per epic), D-079 (one story per PR), D-080 (autonomy boundary), D-083 (research first).

## 1. Roles

- **Kit** (founder, `kithrine` on GitHub) owns product direction, the curriculum, approvals at demo checkpoints, money, and anything irreversible. Kit wants pushback: when a request conflicts with the docs or with sound engineering, say so with reasons and change course only on a logical argument. No flattery, no emoji, no exclamation marks.
- **The agent** (you) implements stories end to end: branch, tests, code, docs, PR, merge. You decide implementation details yourself and record decisions in `docs/planning/decision-log.md` as "(Agent decision)". You stop to ask only for the three things in §6.
- **The docs** are the contract between the two. If the docs are silent, decide and record. If the docs conflict, the decision log wins and you fix the losing doc in the same PR.

## 2. Read in this order, once per session

1. `RULES.md` (two minutes).
2. `docs/README.md` for the index and status of every document.
3. `docs/planning/project-brief.md` and `docs/product/prd.md` for what and why.
4. `docs/architecture/architecture.md`, `tech-stack.md`, `data-model.md`, `api-spec.md`, `security-and-privacy.md`.
5. Private, only in the source repo: `packages/core/docs/adaptive-engine-spec.md`, `engine-config.md`, `framework-schema.md`, `ai-orchestration.md`, `priority-engine.md`, `progression-methodology.md`.
6. `docs/stories/epics.md`, then the epic file of the story you are on.
7. `docs/ops/*` when you touch CI, environments, logging, tests, or an incident.

Then keep context small: for a story, read the story, the documents its `Refs:` line names, and the code you will change. Do not re-read the whole tree every time.

## 3. Repository map

```
AGENTS.md  RULES.md  CLAUDE.md      this manual, the rules, the Claude Code entry point (all mirrored)
README.md  LICENSE                   public
docs/                                public planning, product, architecture, ux, stories, ops
apps/web/                            public Next.js app (@biscuit/web)
packages/core/                       PRIVATE  @biscuit/core: engine, schemas, config, AI jobs, fixtures, private docs
content/                             GITIGNORED  curriculum research and framework JSON (only content/README.md is tracked)
.github/workflows/                   ci.yml, db-migrate.yml, mirror-public.yml, nightly.yml (private repo only)
.github/pull_request_template.md     the PR checklist
.claude/                             Claude Code permissions and the PreToolUse hook that blocks pushes to the public remote, force pushes, hook skipping, config and alias tricks, API writes to the mirror, and hand edits inside the git directory
```

Two remotes: `origin` is the private source of truth `kithrine/biscuit`; `public` is `kithrine/adaptive-dog-training`, written only by the mirror workflow. You never push to `public`. The mirror is a showcase, not a buildable checkout: `@biscuit/core` is a workspace dependency that does not exist there.

Section 2 of `architecture.md` is the authoritative layout: the engine, schemas, config, and AI jobs live in `packages/core/src/`; the app's database, billing, and UI code live in `apps/web/src/`.

## 4. The story loop (one story per pull request, D-079)

1. **Pick** the next story in order from `docs/stories/epics.md`. Respect `Depends on`. Do not start the next epic until Kit has approved the current epic's demo checkpoint (D-071). Epic 12 (curriculum research) runs to completion before S-01-01 (D-083) and is Kit's unless Kit assigns research to you.
2. **Branch** from a fresh `origin/main`: `story/S-EE-NN-short-slug` (docs: `docs/<slug>`, fixes: `fix/<slug>`, chores: `chore/<slug>`).
3. **Plan** in the PR description before coding when the story is M or L: files to touch, tests to write, open questions resolved by which doc. Open the PR as a draft early; CI runs on every push. Until S-01-06 lands CI, the merge gate is the pasted local check summary in the PR; RULE-060 still applies.
4. **Test first** for logic: engine behavior starts as a fixture or property test tagged with the rule ids it covers by a `// @rule ENG-020 ENG-021` comment on the line above `it(` (TEST-001); app logic starts as a unit or integration test; schema changes start with the pgTAP assertions they must satisfy. UI gets component tests for branching behavior and an e2e update when a flow changes.
5. **Implement** to the story's acceptance criteria, nothing more. Scope you notice but were not asked for becomes a note in the PR or a new story proposal, not code.
6. **Verify locally** before every push: `pnpm lint`, `pnpm typecheck`, `pnpm test`; `pnpm test:db` when migrations, policies, or functions changed; `pnpm e2e --grep @smoke` when a flow changed; `pnpm core:coverage` when engine code changed. Never claim a check passed that you did not run; paste the summary line in the PR.
7. **Commit** as often as useful with messages of the form `type(scope): summary` (`feat`, `fix`, `docs`, `test`, `chore`, `refactor`) and a body that says why. The story id appears in the PR title: `S-04-05 feedback sheet (Yes)`.
8. **Push and open the PR** against `main` of `origin` using `.github/pull_request_template.md`. Wait for CI; fix failures on the same branch.
9. **Merge** by squash when CI is green: `gh pr merge <n> --squash --delete-branch --subject "S-EE-NN <title>"` so the squash subject equals the PR title (it becomes the public mirror's commit subject), then sync local `main`. **Exception**: the demo checkpoint story of each epic is not merged until Kit approves in the PR; post the preview URL and the five-minute script and stop.
10. **Close the loop**: if behavior changed, the owning doc changed in the same PR; if a decision was made, it is in the decision log; `docs/README.md` statuses are current. Then pick the next story.

Keep one PR open at a time (DEP-002): previews share the staging database.

## 5. Working in each area

**Engine (`packages/core/src/engine`)**. Pure TypeScript, no I/O or framework imports (ARC-002); the lint rule enforces it, do not weaken it. Every number comes from the config document (CFG-001): a literal threshold in engine code fails review even when it equals the default. New behavior means a new `ENG-` rule in the private spec, a config key with a default in `engine.default.json` and `engine-config.md`, a fixture tagged with the rule id, and the manifest green. Same inputs produce byte-identical output (ENG-002); if you need randomness, you are wrong.

**Frameworks and config (`packages/core/src/{frameworks,config}`)**. Zod schemas are the executable truth; `framework-schema.md` and `engine-config.md` describe them. Validation errors carry `FS-` and `CFG-` ids. Published versions are immutable (D-024); correction is a new version.

**AI (`packages/core/src/ai`)**. Every model call goes through `runAiJob` (AI-010, TS-004). Prompts are versioned files; the active version is config. Output is schema-bound and post-checked; failure is a fallback with `status = fallback`, never an error the user sees (AI-072). User text goes only in the user turn (SEC-021). Tests use the AI SDK mock model; live evals are manual and capped (TEST-034). AI phrases, personalizes, asks, and interprets. It never decides.

**Database (`apps/web/supabase`)**. Migrations are forward-only, timestamped, expand/contract (DEP-003). RLS on every user table, asserted by pgTAP (TEST-021). Engine-owned tables are written only through `engine-writes.ts` with the service role (ARC-003, DM-010). Catalog seeds live in migrations; framework bodies never do (DM §7). Regenerate types after a schema change and commit them.

**App (`apps/web/src`)**. Server components by default; client components for interaction. Server actions validate with Zod before any database call (SEC-004). Secrets are read only through `src/config/env.ts` (ENV-001). Correlation id on every entry point (OBS-001). `today` is computed in the owner's timezone (TS-007). Units are tagged and converted in one place (TS-006).

**UI and copy**. Mobile first, three tabs, tokens from `docs/ux/visual-design-reference.md`, shadcn components themed once. Copy comes from `docs/ux/content-and-tone.md`: "we" voice, no emoji, no exclamation marks, no banned terms, no shaming. Any new user-facing string that is not in that document gets added there in the same PR; scaffold placeholders before Epic 3 are exempt from the entry requirement but still follow the voice rules. Analytics events carry ids only (SEC-045). Touch targets 44 px (NFR-009).

**Operations (`.github`, `vercel.ts`, `docs/ops`)**. Follow `deployment.md`, `environments-and-config.md`, `observability.md`, `testing-strategy.md`. Thresholds in `src/ops/health.ts` with a comment per number. Every alert maps to a runbook procedure; if you add an alert, add the procedure.

**Curriculum (`content/`)**. Research notes and framework JSON live here and nowhere in git. You read them when importing or when Kit asks you to work on research. You never paste their contents into code, fixtures, docs, PR text, issues, or a commit. Fixtures are synthetic (TEST-004).

## 6. When to stop and ask Kit (D-080)

Ask, in one message with a recommendation first, only for:

1. **Product or engine behavior the docs do not cover.** Not "which library", but "what should the dog see". If two readings of a requirement lead to materially different work, ask; otherwise choose the reading a careful colleague would and record it.
2. **A new paid service, plan upgrade, or spend change.** Vercel Pro, Supabase Pro, a new vendor, raising `ai.globalDailyUsd`.
3. **Irreversible actions.** Deleting or purging data by hand, rotating a secret that affects users (VAPID), changing repository visibility, force-pushing anything, restoring a backup.

Everything else: decide, do, record. A decision worth recording is one a future reader could reasonably have made differently: add a row to `docs/planning/decision-log.md` with the next `D-` id, today's date, the decision, the why, `Active`, and the words "(Agent decision)". Low-stakes implementation choices need no row.

When you ask: one question per message where possible, two to four options, the recommended one first and marked, trade-offs in a sentence each, and what you will do meanwhile. Do not ask what the docs already answer.

## 7. Privacy and secrecy, in practice

- `content/*` is gitignored except its README. Before every commit, `git status` must show nothing under `content/` beyond that README. Never add a negation rule.
- Private docs in `packages/core/docs/` start with an HTML comment marker (the exact string is the one the guard in `.github/workflows/mirror-public.yml` greps for; do not write it anywhere outside `packages/core` and the mirror workflow). Public docs and PR text reference them by path and rule id; they do not quote their numbers, thresholds, weights, stage text, or prompt text. The mirror guard fails the push if the marker or `packages/` or `content/` reaches the mirror; do not rely on it, write as if it did not exist.
- PR titles and descriptions are public in spirit: they appear in the mirrored commit subject. No engine numbers, no curriculum detail, no secrets, no user data.
- No secret value in any file, log, test, screenshot, or message. `.env.example` has names only. If you see a secret where it should not be, stop and follow `docs/ops/runbook.md` RUN-021.
- No user free text, email, or name in logs, analytics, Sentry, fixtures, or docs (OBS-002, SEC-045). Kit's own email address does not appear in the repository either.

## 8. Git and GitHub mechanics

- Remotes: `origin` → private. `public` → never pushed; the mirror workflow is the only writer. Three layers enforce it on every clone: run `git remote set-url --push public DISABLED` once after cloning; `.claude/hooks/guard-git-push.js` (a PreToolUse hook for the Bash, PowerShell, Edit, and Write tools) blocks pushes to any remote but `origin`, force pushes and `+` refspecs, `--no-verify` and other hook skipping, config, alias, and environment tricks that could redirect a push, cloning the mirror, GitHub API writes to it, and hand edits inside the git directory; it fails closed on variables and substitutions in push and commit arguments, on a variable or `xargs` replacement in command position, and on GitHub API writes that do not name the private repository literally, so write branch names, refspecs, paths, and program names literally; it also blocks any PowerShell command that names git, gh, or an HTTP client, so run those with the Bash tool; the deny rules in `.claude/settings.json` are the fallback. `node .claude/hooks/guard-git-push.test.js` verifies the hook.
- Always branch from a fresh `origin/main` (`git fetch origin && git checkout -b <branch> origin/main`). Never commit on `main`. Never force-push. Never rewrite history on a shared branch.
- Squash-merge with `gh pr merge <n> --squash --delete-branch`; then `git checkout main && git fetch origin && git reset --hard origin/main`.
- OneDrive syncs this folder on Kit's machine and sometimes locks `.git/index` ("unable to write new index file"). Retry the git command after a couple of seconds; a small retry wrapper in your shell is fine. The checkout stays in OneDrive by decision (D-082: everything but generated files must be backed up there within minutes); keep the pnpm store at its default location outside OneDrive and never move the repository. Do not disable OneDrive or move the repo without asking.
- Line endings are LF (`.gitattributes`); do not commit CRLF.
- The pre-commit hook (simple-git-hooks) runs lint-staged (Prettier and ESLint on staged files) and a staged-path guard that rejects anything under `content/` except its README and the private marker outside `packages/core` and the mirror workflow. `--no-verify` is blocked by the PreToolUse hook.
- Commit trailers: include the `Co-Authored-By` line your harness provides. Do not add other attribution.
- After the first production deploy exists, never run migrations or scripts against production from a laptop except by the runbook procedure that says so (DEP-004, ENV-011).

## 9. Scripts the workspace provides (each lands with the story that first needs it; S-01-01 creates `dev`, `build`, `lint`, `typecheck`, `test`)

| Script | What |
|---|---|
| `pnpm dev` / `pnpm build` | app at `localhost:3000` / production build |
| `pnpm lint` / `pnpm typecheck` | ESLint (including the engine import restriction) / `tsc --noEmit` across the workspace |
| `pnpm test` | Vitest for `packages/core` and `apps/web` |
| `pnpm test:db` | Supabase local reset plus pgTAP suite |
| `pnpm e2e` | Playwright (`--grep @smoke` for the PR subset) |
| `pnpm core:coverage` | rule-id coverage manifest (TEST-001) |
| `pnpm core:import <file> [--env staging\|--production]` | validate and import a framework as a draft (S-02-10) |
| `pnpm core:publish <versionId>` | publish a draft (local and staging only) |
| `pnpm seed:demo [--env staging] [--days N]` | demo accounts and dogs with synthetic history (refuses production) |
| `pnpm ops:cron <job> [--env preview\|--production]` | invoke a cron route with the bearer token |
| `pnpm ops:vapid` | generate a VAPID key pair |
| `pnpm ops:export-catalog --env <env>` | export published frameworks and configs to `content/exports/` |
| `pnpm ai:eval [--live --cap-usd N]` | golden eval over recordings, or live with a cap |

Local setup is `docs/ops/environments-and-config.md` §5.

## 10. Definition of done (every story)

From `docs/stories/epics.md`, restated so you can tick it: acceptance criteria demonstrated; tests for logic and fixtures for any engine rule touched; lint and typecheck clean; no literal engine numbers; docs updated if behavior changed and a decision-log row if a decision changed; PR merged to `main` of the private repo; nothing from `content/` or `packages/core/docs` quoted in the PR. For UI stories, a screenshot from a phone viewport in the PR. For the demo checkpoint story, the preview URL and the script, and Kit's approval before merge.

## 11. Writing docs and decisions

- Every doc has a status line, an owner, the decisions it rests on, and a rule-id prefix. Rules are one-line MUST / MUST NOT / SHOULD / MAY statements in a table with stable ids; never renumber, append instead. Amendments go in a dated "Additions" section rather than silently rewriting earlier text.
- Each section may end with a **Why** footer. The footer is rationale, never a requirement.
- `docs/README.md` has a row per document with its status; update it when you add or finish one.
- The decision log is append-only. A reversed decision is a new row that references the old id; the old row gets "Superseded by D-xxx" and nothing else changes.
- Public docs never quote private docs (§7). Link to them by relative path; those links intentionally fail to resolve in the public mirror.

## 12. Communicating with Kit

- Lead with the outcome, then what you did, then what is next. Short sentences. No headers in short messages. Numbers in a table or on their own line.
- Report failures as failures, with the output. Report skipped steps as skipped.
- For a demo checkpoint: the preview URL, the five-minute script as numbered steps, what to look for, known gaps, and the question "approve or send back".
- Push back when warranted, concede on logic, and record the outcome in the decision log when it changes a decision.
- Dates in docs are absolute (`2026-12-29`), never "today" or "next week". Kit is in US Mountain time.

## 13. If you are unsure where something goes

| Question | Answer |
|---|---|
| Is this an engine rule, config, or framework content? | Rule: behavior that holds for every framework (`ENG-`). Config: a number that tunes a rule (`CFG-`). Framework: what a specific skill's stages and exercises are (`FS-`, content). |
| Public or private? | If it says how a dog is coached, what the numbers are, or what a prompt says: private. If it says how the software is built, deployed, or tested: public. |
| Doc or decision log? | The doc owns the detail; the log owns the choice and its date. |
| Ask or decide? | §6. Default is decide and record. |
| Where do I put a new user-facing string? | `docs/ux/content-and-tone.md` first, then the component. |

---
**Why**: Kit asked for an agent-run workflow with review at ten demo checkpoints rather than sixty stories, and for a public repository that shows the process while the engine and curriculum stay private. This manual encodes both: a fixed story loop with the checks that make merges safe without a human reviewer, an explicit boundary for when a human is needed, and privacy habits written as steps in the loop rather than as warnings at the end.
