# CLAUDE.md

Biscuit: an adaptive dog-training coach. A deterministic progression engine decides what a dog trains today; an AI layer only phrases, personalizes, asks, and interprets. This file is loaded into every Claude Code session. It is deliberately short.

## Read first

1. `RULES.md`: the non-negotiables, two minutes.
2. `AGENTS.md`: how to work here, the story loop, when to ask Kit, where everything lives.
3. `docs/README.md`: index and status of every document. The decision log `docs/planning/decision-log.md` is authoritative.

## Always

- This checkout is the **private** source of truth (`origin` = `kithrine/biscuit`). A filtered public mirror is pushed by a workflow. Never push to the `public` remote; `.claude/settings.json` denies it.
- Never commit anything under `content/` except its README. Never quote `packages/core/docs/*` or `content/*` in public docs, PR text, fixtures, or commit subjects.
- No literal engine numbers in code; every threshold is a config key. The engine imports nothing but the standard library and Zod.
- One story per PR, branch from a fresh `origin/main`, run `pnpm lint && pnpm typecheck && pnpm test` (plus `pnpm test:db` for schema changes) before pushing, squash-merge yourself when CI is green. The epic's demo checkpoint PR waits for Kit.
- Ask Kit only for: product or engine behavior the docs do not cover, a new paid service or spend change, an irreversible action. Otherwise decide and record "(Agent decision)" rows in the decision log.
- No secrets, emails, names, or user free text anywhere in the repo, logs, or analytics.
- Copy: "we" voice, no emoji, no exclamation marks, no banned aversive terms. Mobile first.
- Kit wants pushback with reasons; concede on logic, not on tone.

## Commands

`pnpm dev` · `pnpm lint` · `pnpm typecheck` · `pnpm test` · `pnpm test:db` · `pnpm e2e --grep @smoke` · `pnpm core:coverage` · `pnpm core:import <file>` · `pnpm seed:demo` · `pnpm ops:cron <job>`. Full list and local setup: `AGENTS.md` §9 and `docs/ops/environments-and-config.md` §5.

## Environment notes

- Windows 11, Git Bash and PowerShell. The repo lives in a OneDrive folder: if git reports "unable to write new index file", wait two seconds and retry; do not move the repo or disable sync.
- Kit is in US Mountain time. Dates in docs are absolute.
- Memory for the project is the decision log and the docs, not chat history.
