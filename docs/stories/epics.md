# Epics and Build Order

Status: written (Session 7). Owner: product + engineering. Decisions: D-070 (walking skeleton first), D-071 (demo checkpoint per epic), D-083 (research first; amends the timing in D-070), D-084 (advanced behavior in the research scope). Story IDs are `S-EE-NN` and live in `epic-EE-*.md`.

## Conventions

- **Story shape**: title; "As a … I want … so that …"; acceptance criteria as Given / When / Then bullets; references to requirement IDs (`FR-`, `NFR-`, `UX-`, `UF-`, `SAF-`, `FM-`, `API-`, `DM-`, `ARC-`, `TS-`, `AI-`, and the private `ENG-`, `CFG-`, `FS-`, `PM-`, `PE-`); size S (≤ half a day for the agent), M (≈ 1 day), L (2–3 days; split if larger); dependencies. Stories within an epic run in numeric order unless a `Depends on` line says otherwise.
- **Definition of done** (every story): acceptance criteria demonstrated; unit tests for logic and fixture tests for any engine rule touched; lint and typecheck clean; no literal engine numbers in code (CFG-001); docs updated if behavior changed, decision log entry if a decision changed; PR merged to `main` of the private repo (the mirror runs automatically); nothing from `content/` or `packages/core/docs` in the PR text.
- **Epic exit**: the last story of every epic is the **demo checkpoint**: a preview deployment URL plus a five-minute phone walkthrough script that Kit runs and approves before the next epic starts (D-071).
- **Research first, then the walking skeleton** (D-070, amended by D-083): Epic 12, the curriculum research workstream, runs first and to completion; its outputs never enter git (D-058), and implementation starts with S-01-01 once Kit has reviewed them. Epics 1–4 then deliver a thin but real end-to-end loop with the engine behind its final interface and only its core rules; Epics 5–6 deepen the engine and add the AI layer; Epics 7–11 complete the product. The one Epic 12 story that waits for code is S-12-13 (publish), which needs the import command (S-02-10) and the admin editor (Epic 08).

## Epic list

| # | Epic | Goal | Depends on | Demo checkpoint |
|---|---|---|---|---|
| 01 | Foundation | Private monorepo scaffold, Supabase schema and auth, CI, Vercel deploy, engine purity guardrails | 12 (research outputs reviewed by Kit, D-083) | Sign up on a phone and see an empty Today on a preview URL |
| 02 | Framework schema and engine core | Framework and config schemas with validation, engine skeleton with core progression and simple priority, fixtures Puppy A/B, content import command | 01 | Test report: Puppy A advances, Puppy B simplifies; import a framework from `content/` |
| 03 | Onboarding and Training Path | Anonymous questionnaire with branching and safety screening, goals, first engine run, Training Path, account creation and linking | 02 | Complete onboarding on a phone to the Training Path, create the account |
| 04 | Daily loop | Today, Exercise with tally toggle, feedback sheet (all branches), engine rerun, template coaching, skip, projected days, nightly agenda cron | 03 | Run a full day on a phone; tomorrow's agenda changes with the results |
| 05 | Full adaptive engine | Confidence, gates and secondary signals, owner tiers, full priority with windows, caps and groups, activation and swap, comeback, capacity trimming, rebuild, config versions | 04 | Fixture report for every ENG rule; scripted scenario walkthrough on a seeded dog |
| 06 | AI layer | `runAiJob`, four jobs with prompts v1, post-checks, budgets, streaming coaching, pre-render, note interpretation with safety routing, fallbacks, golden eval | 04 | Coaching streams on a phone; fault-injection demo shows fallbacks |
| 07 | Progress, Dog tab, settings | Progress cards, skill detail, journal, Dog tab sections, goals edit, settings with engine reruns, re-screen, deletion and purge | 05 | Progress and journal on a phone after a week of seeded data |
| 08 | Admin | Framework editor (JSON, validation, preview, diff, publish), config editor, dog rebuild | 02 | Publish framework v2 for one skill; a locked dog is unaffected |
| 09 | Billing and freemium | Stripe checkout, portal, webhooks, entitlement, trial, locked items, paywall moments, past due, funnel events | 04 | Trial end on a seeded account, paywall, test-mode checkout, unlock |
| 10 | PWA, offline, notifications | Installable PWA, offline Today and feedback queue, install prompt, web push reminders, weekly summary | 04 | Install on iPhone and Android, train in airplane mode, receive a reminder |
| 11 | Launch readiness | Observability, analytics, security checklist and RLS tests, performance budgets, legal pages, marketing and pricing pages, launch gates | 06, 09, 10 | Launch-gate review: every gate green or explicitly waived |
| 12 | Curriculum v1 (research workstream) | Curriculum map and skill inventory, research protocol, deep cited research per skill, advanced behavior research (D-084), engine grounding, framework v1 documents in `content/`, trainer review, import and publish | — (runs first, D-083); S-12-13 publish needs 02 and 08 | Kit reviews the research outputs before S-01-01 starts; later, each skill: research note and v1 framework published, review recorded |

## Rough sequencing

```
12 (research: every story but S-12-13, runs first and to completion; Kit reviews the outputs, D-083)
↓
01 → 02 → 03 → 04 → 05 → 06 → 07 → 09 → 10 → 11
             └─ 08 (any time after 02; needed before 12 publishes)
             └─ 12 publish (S-12-13, after 02 and 08; must finish before 11)
```

## Story index

| Epic | Stories |
|---|---|
| 01 Foundation | S-01-01 workspace scaffold · S-01-02 engine purity guardrails · S-01-03 Supabase project and migrations v1 · S-01-04 auth (email, Google, anonymous) · S-01-05 env schema and secrets · S-01-06 CI and Vercel preview · S-01-07 app shell with tabs · S-01-08 demo |
| 02 Engine core | S-02-01 framework schema and validation · S-02-02 engine config schema and defaults · S-02-03 engine state and output types · S-02-04 signal processing (cue, management) · S-02-05 core progression rules · S-02-06 simple priority and selection · S-02-07 exercise selection and agenda assembly · S-02-08 reason objects and trace · S-02-09 fixtures Puppy A/B · S-02-10 content import command · S-02-11 demo |
| 03 Onboarding | S-03-01 anonymous session · S-03-02 questionnaire definition and runner · S-03-03 dog and owner screens · S-03-04 safety screening and escalation · S-03-05 goals selection · S-03-06 branch questions and baselines · S-03-07 first engine run and Training Path · S-03-08 account creation and linking · S-03-09 demo |
| 04 Daily loop | S-04-01 Today screen · S-04-02 on-demand and nightly agenda generation · S-04-03 exercise screen · S-04-04 rep tally · S-04-05 feedback sheet (Yes) · S-04-06 feedback sheet (Partly, No) · S-04-07 submit_feedback and engine rerun · S-04-08 template coaching card · S-04-09 skip and immutability · S-04-10 projected days · S-04-11 demo |
| 05 Full engine | S-05-01 confidence · S-05-02 biology gates · S-05-03 secondary signals · S-05-04 owner tiers and revision · S-05-05 full priority formula and windows · S-05-06 selection caps, groups, activation, swap · S-05-07 comeback mode · S-05-08 capacity trimming and entitlement locking · S-05-09 rebuild_progress and audit cron · S-05-10 config versions and admin publish · S-05-11 fixture coverage for every rule · S-05-12 demo |
| 06 AI layer | S-06-01 runAiJob contract · S-06-02 prompt layering and caching · S-06-03 exercise rendering job · S-06-04 coaching job (streaming) · S-06-05 note interpretation job · S-06-06 questionnaire follow-up job · S-06-07 budgets and ai_calls · S-06-08 fallbacks and fault injection · S-06-09 golden eval · S-06-10 demo |
| 07 Progress and settings | S-07-01 Progress tab · S-07-02 skill detail and milestones · S-07-03 journal · S-07-04 Dog tab and Training Path revisit · S-07-05 goals edit · S-07-06 settings with reruns · S-07-07 re-screen and safety resources · S-07-08 account deletion and purge · S-07-09 demo |
| 08 Admin | S-08-01 admin gate · S-08-02 frameworks list and editor · S-08-03 validation and preview · S-08-04 diff and publish · S-08-05 config editor · S-08-06 dog rebuild page · S-08-07 demo |
| 09 Billing | S-09-01 Stripe setup and entitlement · S-09-02 checkout and portal · S-09-03 webhooks · S-09-04 trial and grace · S-09-05 paywall and locked items · S-09-06 funnel events · S-09-07 demo |
| 10 PWA | S-10-01 manifest and service worker · S-10-02 offline Today and exercise · S-10-03 feedback queue · S-10-04 install prompt · S-10-05 web push and reminders cron · S-10-06 weekly summary · S-10-07 demo |
| 11 Launch | S-11-01 observability · S-11-02 analytics · S-11-03 security checklist and RLS tests · S-11-04 performance budgets · S-11-05 legal and marketing pages · S-11-06 launch gates review |
| 12 Curriculum | S-12-00 curriculum map and skill inventory · S-12-01 research protocol · S-12-02..11 per-skill research and v1 framework (count finalised after S-12-00) · S-12-12 trainer review · S-12-13 publish v1 and fixture parity (after Epics 02 and 08) · S-12-14 advanced behavior research · S-12-15 engine grounding |

---
**Why**: Kit chose a walking skeleton so the product is usable within weeks and integration risk shows early, and a demo checkpoint per epic so review happens at the ten moments that matter rather than at sixty stories or only at launch. The curriculum is its own epic because it has a different owner (research, not code), a different output location (never git), and a different gate (trainer review). It runs first (D-083) because it is the work most likely to change the framework schema, and the schema's consumers all arrive with implementation: a gap found before S-01-01 is a doc edit, found after it is a migration.
