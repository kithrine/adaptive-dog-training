# Epic 04 — Daily Loop

Goal: the core product loop on a phone: Today, Exercise with the optional tally, the feedback sheet in all branches, engine rerun, template coaching, skip, projected days, and nightly generation. Exit: run a full day on a phone and watch tomorrow change.

References: `../ux/wireframe-spec.md` §5–8, `../ux/user-flows.md` UF-2..4, `../ux/content-and-tone.md` §3–6, `../architecture/api-spec.md` §3, private `adaptive-engine-spec.md` §2, §9.

## S-04-01 Today screen (M)

As an owner I want to open the app and see what to do with my dog today so that I never wonder where to start.

- Given an agenda for the local date, then Today renders header, coach note (template day note until Epic 06), routine strip, Next up card with Start, Then list with minutes, and the tab bar per `wireframes-layouts.md` (D-060).
- Given started or completed items, then completed rows show a sage check and move below; the Next up card is the first pending item (UX-020).
- Given no pending items, then the day-complete state shows; given no agenda yet, the generating skeleton shows.
- Given p75 on a mid-range phone on 4G, then Today renders within 2 seconds (NFR-002) with two queries (DM §6).

Refs: FR-050, FR-056, UX-020, D-013, D-036.

## S-04-02 On-demand and nightly agenda generation (M)

As the system I want today's agenda to exist whenever the owner opens the app and to be generated nightly so that there is always a plan for today.

- Given no agenda for the owner's local date on open, then one is generated on demand (ARC 3.2) with the engine config version recorded (CFG-002).
- Given the hourly cron, then dogs whose local time is 00:00–00:59 get today's agenda generated idempotently, with a cursor so the run resumes under the function timeout (ARC 3.4, ENG-012).
- Given today's items were already started, then regeneration preserves them (ENG-093).

Refs: FR-051, FR-053, FR-054, ENG-010..012, API §8.

## S-04-03 Exercise screen (L)

As an owner I want the exercise laid out for one hand and a distracted brain so that I can actually run it.

- Given an item, then the screen shows pinned parameter tiles with units, the Setup / Do it / Trouble? tabs, the instruction card, timer, Finish session, and the safety footer (D-061, SAF-051, UX-021).
- Given the first exercise of a skill, then Setup is the default tab; otherwise Do it.
- Given no AI rendering yet, then text is rendered from the template with placeholders resolved (FR-063) and all seven parts are present (FR-060).
- Given distances, then they display in feet from unit-tagged values (TS-006).

Refs: FR-060..063, UX-021, D-015, D-061.

## S-04-04 Rep tally (M)

As an owner who likes counting I want to tap Came / Didn't per rep so that my feedback is exact without extra steps.

- Given the Do it tab, then a "Tally as I go" switch exists, remembered in `profiles.tally_mode`, default off (FR-076, UX-022).
- Given the switch on, then two 56 px buttons, the pip row for planned reps, and a running count appear; taps are undoable (long-press or an undo link).
- Given Finish with the tally on, then the feedback sheet pre-fills successes and attempts with source `tally`; when the tally has fewer taps than planned reps, the sheet asks to confirm.

Refs: FR-076, UX-022, D-061.

## S-04-05 Feedback sheet: Yes branch (M)

As an owner I want to log a completed session in under 30 seconds so that I will actually do it every time.

- Given Finish, then a bottom sheet with Yes / Partly / No appears; given Yes, then the framework's Tier 1 question renders by measurement type (number row, band chips, count stepper, reaction chips), followed by difficulty chips and the collapsed notes field (FR-070, FR-075, D-033).
- Given the tally pre-fill, then "From your tally · k of n · Adjust" replaces the number row.
- Given a stopwatch test on a phone, then Yes with a count and Done completes in under 30 seconds (FR-072).

Refs: FR-070..075, UX-023, D-012, D-033.

## S-04-06 Feedback sheet: Partly and No branches (M)

As an owner whose session fell apart I want to say what happened and still have it count so that tomorrow fits reality.

- Given Partly, then two steppers (reps you got through; of those, succeeded, capped at attempts) and the "What happened?" block with chips and text area as the primary question, then difficulty chips (D-062, FR-077).
- Given No, then the attempts quick-pick with 0 first; given a value above 0, the successes stepper appears; the "What got in the way?" block uses the skip-reason chips.
- Given submission, then `raw_answer` holds `{attempts, successes, source}` and `reason_chips` holds the chips (DM §9).

Refs: FR-077, UX-023, D-062, ENG-020a..c.

## S-04-07 submit_feedback and engine rerun (M)

As the system I want feedback persisted through a validated function and the engine rerun synchronously so that the next agenda is ready when the sheet closes.

- Given `submitFeedback` with an idempotency key, then the `submit_feedback` function validates the state transition, writes feedback columns only, and returns; a replay returns the original result (API-002, DM-011).
- Given the write, then the engine runs, persists `skill_progress`, today's and projected agendas, and returns the new agenda with `generation` incremented within 5 seconds p95 (NFR-003).
- Given attempts below the threshold, then the item is treated as a skip with reason and no success signal (ENG-020a).

Refs: FR-053, FR-090, API §3, DM-010, DM-011, NFR-003.

## S-04-08 Template coaching card (M)

As an owner I want an immediate reaction and what changes next so that the app feels like a coach even before AI is wired.

- Given a reason object, then the coaching card renders acknowledge, observe, next from the templates in `content-and-tone.md` §3 keyed by situation, inside the same sheet, with "Back to Today" (FR-080, FR-082, UX-024).
- Given a Tier 3 trigger from the engine, then the follow-up question and chips render from §3 and the answer is stored (FR-073).
- Given a safety flag from the reason chips (e.g., "scared of something" plus a Tier B concern), then the Tier B card replaces the coaching card (SAF-021).

Refs: FR-073, FR-080..082, UX-024, AI-002 (fallback path), D-011.

## S-04-09 Skip and immutability (S)

As an owner I want to skip a session with a reason without a lecture so that skipping is honest, not hidden.

- Given a Then row's menu or the Trouble? tab, when I skip with a reason chip, then the item is `skipped`, the engine reruns, and Today updates; a `dog_unwell` reason produces a light day (ENG-036).
- Given a started item, then regeneration never alters it (ENG-093, FR-054).

Refs: FR-055, FR-054, UX-028, ENG-036, ENG-093.

## S-04-10 Projected days (S)

As an owner I want a peek at tomorrow so that I can plan, while understanding it may change.

- Given "See tomorrow" on Today, then projected days render with the "may change based on today" label and no Start buttons (UX-031, FR-051); given the free tier after trial, the link is hidden (FM §3).

Refs: FR-051, UX-031, ENG-094.

## S-04-11 Demo checkpoint (S)

- Given a seeded "Bailey" with two days of history on the preview URL, when Kit runs today's three sessions on a phone (one with the tally on, one Partly with a note, one Yes), then each coaching card appears instantly, tomorrow's agenda differs from the projected one in at least one stage or exercise, and the walkthrough takes under five minutes.
