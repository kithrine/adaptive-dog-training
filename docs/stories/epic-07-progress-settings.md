# Epic 07 — Progress, Dog Tab, Settings

Goal: the owner can see where each skill stands, revisit the path, change goals and settings (with engine reruns where they matter), re-run safety screening, and delete the account. Exit: Progress and journal on a phone after a week of seeded data.

References: `../ux/wireframe-spec.md` §9–11, `../ux/user-flows.md` UF-5, UF-9, UF-10, `../ux/content-and-tone.md` §5, `../architecture/api-spec.md` §4–5.

## S-07-01 Progress tab (M)

- Given active skills, then Progress renders the this-week strip and one card per skill with stage dots, "Stage n of N · name", and a status sentence chosen from `content-and-tone.md` §5 by engine state; no confidence numbers appear (FR-100, D-064, PE-021).
- Given deferred and maintained skills, then they list below; given day one, the empty state shows.

Refs: FR-100, UX-006, D-019, D-064.

## S-07-02 Skill detail and milestones (M)

- Given a skill card tap, then stage history with dates, milestones achieved and upcoming, the stage intro, and recent sessions render.
- Given a milestone reached (confidence ≥ `confidenceRequired` at its stage, PE-022), then a celebration card with `celebrationCopy` appears once, with the one permitted emoji (CT-002).

Refs: PE-022, FR-100, D-067.

## S-07-03 Journal (S)

- Given history, then a reverse-chronological feed shows per item the skill, the owner's entered result, chips, note excerpt, and the coaching one-liner, with milestone callouts and a skill filter; infinite scroll via cursor (FR-101, API `getHistory`).

Refs: FR-101.

## S-07-04 Dog tab and Training Path revisit (M)

- Given the {Dog} tab, then sections Training path, Goals, {dog}'s profile, Your settings, Subscription, Safety & help, Account render (UX-011).
- Given Training path in revisit mode, then current priorities, deferred goals, and a "Swap" link on a newly activated skill within the window render; swapping records the override and reruns the engine (FR-057, ENG-074).

Refs: FR-057, UX-011, UX-027.

## S-07-05 Goals edit (S)

- Given Goals, when I add or remove skills (excluded ones absent), then `dog_goals` updates, the engine reruns, and Today reflects it; selections above the cap show the deferred note (FR-042, API `updateGoals`).

Refs: FR-032, FR-042, ENG-011.

## S-07-06 Settings with reruns (M)

- Given capacity (minutes, sessions), equipment, timezone, DOB, or household edits, then the save confirms "We'll adjust today's agenda" and the engine reruns (FR-012, ENG-011); given tally toggle, theme, reminder time, weekly summary, then they save without a rerun.
- Given a timezone change, then local-date logic for today and the nightly cron uses the new zone (TS-007).

Refs: FR-003, FR-012, TS-007, UX-022.

## S-07-07 Re-screen and safety resources (S)

- Given Safety & help, then the referral block, disclaimers, and "Something changed about {dog}" (re-run screening S1–S7) are available; a new positive screen follows UF-7 (SAF-010, SAF-032).

Refs: SAF-010, SAF-032, SAF-040.

## S-07-08 Account deletion and purge (M)

- Given Delete account, then the explanation, typed confirmation, soft delete, sign-out, and confirmation email happen; the daily purge hard-deletes after 30 days including Stripe customer anonymization and `trial_ledger` retention by email hash (NFR-007, SEC-041, FM-003).
- Given data export (SEC-042), then a JSON of profile, dog, and history downloads; if deferred to Phase 2, the decision log says so.

Refs: FR-003, NFR-007, SEC-041, SEC-042.

## S-07-09 Demo checkpoint (S)

- Given a seeded dog with a week of mixed results, when Kit opens Progress, a skill detail, the journal, swaps an activated skill, changes minutes per day and sees Today adjust, and re-runs screening, then each behaves as specified on a phone in under five minutes.
