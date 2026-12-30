# Biscuit — Planning Documentation

Biscuit is an adaptive dog-training coach: a rules-driven progression engine built on expert-designed, positive-reinforcement frameworks, with an AI layer that explains, personalizes, and coaches. This folder is the single source of truth for what we are building and why. A coding agent should be able to implement the MVP from these documents without asking product questions.

## How to read these docs

1. Start with `planning/project-brief.md` (what and why), then `product/prd.md` (requirements).
2. `planning/decision-log.md` is authoritative. If a doc disagrees with the decision log, the decision log wins and the doc is a bug.
3. Requirement language: **MUST** / **MUST NOT** = non-negotiable; **SHOULD** = default unless a documented reason exists; **MAY** = optional. Each requirement has an ID (`FR-`, `NFR-`, `ENG-`, `UX-`, …) so stories and code can reference it.
4. Every section may end with a **Why** footer. The footer is rationale only. It is never a requirement.

## Index and status

| Folder | Doc | Status |
|---|---|---|
| planning | `project-discovery.md` — problem, market, moat, users | written (Session 0) |
| planning | `project-brief.md` — vision, scope, business model, success metrics | written (Session 0) |
| planning | `decision-log.md` — every product/architecture decision with ID and date | written, append-only |
| planning | `risks.md` — risk register | written (Session 0) |
| planning | `roadmap.md` — phases and launch gates | written (Session 0); curriculum workstream runs before implementation (D-083, 2026-12-29) |
| product | `prd.md` — product requirements | written (Session 0) |
| product | `personas.md` — primary/secondary users | written (Session 0) |
| **private** core | `../packages/core/docs/progression-methodology.md` — 3 D's, learning phases, adaptation rules, agenda constraints | written (Session 0) |
| **private** core | `../packages/core/docs/priority-engine.md` — priority formula, owner tiers, confidence score, age windows | written (Session 0) |
| product | `feedback-model.md` — three-tier session feedback | written (Session 0) |
| **private** core | `../packages/core/docs/frameworks/*.md` — one per skill (six v0 founder drafts, four scope briefs; the deep research pass replaces them) | v0 (Session 0) |
| product | `safety-escalation.md` — excluded concerns, severity tiers, screening questions, escalation UX, referrals, disclaimers | written (Session 5) |
| product | `freemium-model.md` — entitlement states, trial, free vs premium, pricing, paywall moments, funnel events | written (Session 5) |
| **private** core | `../packages/core/docs/adaptive-engine-spec.md` — deterministic pipeline, rules ENG-, reason objects, Tier 3 triggers | written (Session 1) |
| **private** core | `../packages/core/docs/engine-config.md` — every tunable number, schema, defaults, validation | written (Session 1) |
| architecture | `data-model.md` — Supabase tables, RLS, rebuild, seeds | written (Session 2) |
| **private** core | `../packages/core/docs/framework-schema.md` — typed framework document, FS- validation, versioning, example | written (Session 2) |
| **private** core | `../packages/core/docs/ai-orchestration.md` — four AI jobs, call contract, sequencing, guardrails, budgets, evals | written (Session 3) |
| architecture | `architecture.md` — one deployable with a private engine package, flows, engine integration, PWA, environments | written (Session 4) |
| architecture | `tech-stack.md` — stack table, rules, env vars, exclusions | written (Session 4) |
| architecture | `api-spec.md` — operations, payloads, crons, admin, idempotency | written (Session 4) |
| architecture | `security-and-privacy.md` — RLS, secrets, AI controls, advice safety, privacy, launch checklist | written (Session 4) |
| ux | `ux-spec.md` — principles, IA, screen inventory, states, accessibility, events | written (Session 6) |
| ux | `user-flows.md` — first run, daily loop, feedback, activation, comeback, escalation, paywall | written (Session 6) |
| ux | `wireframe-spec.md` — per-screen regions, components, data sources, behaviors | written (Session 6) |
| ux | `wireframes-layouts.md` — chosen layouts, grid, responsive rules, links to `mockups/` | written (Session 6) |
| ux | `visual-design-reference.md` — tokens, type, color, components, dark mode, shadcn mapping | written (Session 6) |
| ux | `content-and-tone.md` — voice, vocabulary, coaching templates, microcopy, banned terms | written (Session 6) |
| ux | `mockups/*.html` — standalone wireframes from the Session 6 brainstorm | written (Session 6) |
| stories | `epics.md` — conventions, definition of done, twelve epics in build order, story index | written (Session 7); build order amended, Epic 12 first (D-083, 2026-12-29) |
| stories | `epic-01` … `epic-12` — stories with Given/When/Then acceptance criteria, references, sizes, and a demo checkpoint per epic | written (Session 7); epic-12 runs first, with S-12-00, S-12-14, and S-12-15 added (D-083, D-084, 2026-12-29) |
| ops | `deployment.md` — pipeline, DEP- rules, Vercel project, GitHub workflows, plans and cost, first deploy and launch | written (Session 8) |
| ops | `environments-and-config.md` — local/preview/production matrix, Supabase projects, variable matrix, ENV- rules, local setup, config lifecycle, pinned versions | written (Session 8) |
| ops | `observability.md` — signals, correlation id, log catalogue, alerts, routine review, telemetry privacy | written (Session 8) |
| ops | `testing-strategy.md` — layers, engine fixtures and rule coverage, database policy tests, AI tests, end to end, performance, security, CI gates, test data | written (Session 8) |
| ops | `runbook.md` — incident, deploy, secret, cron, content, AI, billing, mirror, database, routine, and safety procedures | written (Session 8) |
| root | `../AGENTS.md` — how the coding agent works: roles, reading order, story loop, per-area guidance, autonomy boundary, git mechanics, scripts | written (Session 9) |
| root | `../RULES.md` — non-negotiable rules RULE-001..074 with owning documents | written (Session 9) |
| root | `../LICENSE` — view-only license for the public mirror (D-081) | written (review pass) |
| root | `../CLAUDE.md` — Claude Code entry point: read-first list, always rules, commands, environment notes | written (Session 9) |

## Public and private documents

This `docs/` folder is public. Rows marked **private** core live in `packages/core/docs/` of the private source repository and are not mirrored; links to them resolve only there (D-056, D-057). The curriculum itself (research notes, framework JSON) lives outside git entirely (D-058).

## Source material

The planning started in a BMAD-style chat (May–June 2026) and two founder-authored framework documents. Those sources are outside the repo and are superseded by the docs here; they are listed in `planning/project-discovery.md` for provenance only.
