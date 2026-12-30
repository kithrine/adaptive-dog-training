# User Flows

Status: written (Session 6). Owner: product + design. Flow IDs: `UF-`. Each flow lists steps, the data touched, and the exits. Screens are specified in `wireframe-spec.md`.

## UF-1 First run (anonymous → Day 1)

1. Welcome → Start. An anonymous Supabase session is created (D-066).
2. Dog basics: name, breed (search with "mixed/unknown"), age (DOB or "about N weeks/months"), sex, spay/neuter, when acquired. Written to `dogs` under the anonymous user.
3. Owner and time: trained a dog before (never / once or a class / several), minutes per day (10 / 20 / 30 / 45+), sessions per day (1–2 / 3–4 / 5+), equipment chips. Written to `profiles`.
4. Safety screening S1–S7, one per screen (SAF §2). A yes on S1/S2 → **UF-7 Tier A** immediately. A yes on S3–S7 shows the Tier B card at the end of screening (SAF-012), before goals; the affected skills are absent from goal selection.
5. Goals: multi-select chips grouped Foundations / Common challenges / Fun, excluded skills absent; ranking "pick your top 2" after selection. Written to `dog_goals`.
6. Branch questions by age and goals (housing, yard, kids, prior attempts on selected goals, current behavior frequency for management tracks to set baselines). AI follow-up appears inline when a branch is ambiguous (FR-033).
7. Engine runs (locks framework versions, first agenda, pre-renders today). Loading state: "Building {dog}'s path" with three short facts cycling (no fake progress bar).
8. **Training Path** (full, D-063). Reads from the priority trace and reason objects. Exits: Begin Day 1; "Change goals" (back to step 5).
9. Begin Day 1 → **Create account**: "Save {dog}'s path": email + password or Google. Links the anonymous session; no engine rerun. Disclaimer acceptance (SAF-050) is the checkbox on this screen.
10. → Today (Day 1). Coach note introduces the first session.

Abandon points are instrumented at every step; the anonymous user is purged after 7 days of inactivity.

## UF-2 Daily loop

1. Open app (or tap reminder) → Today. If no agenda for the local date, it is generated on demand (ARC 3.2).
2. Read the coach note; tap Start on Next up (or any Then row).
3. Exercise: Setup tab on first encounter of a skill, Do it otherwise. Optional tally.
4. Finish session → Feedback sheet (UF-3).
5. Coaching card → Back to Today. Next up advances; the day's total updates.
6. After the last session: Today shows "That's today. Tomorrow's agenda is ready at midnight." with an optional "See tomorrow" (projected, premium).

## UF-3 Feedback (three branches)

- **Yes**: Tier 1 question per measurement type (pre-filled from tally if on) → difficulty chips → optional note → Done.
- **Partly**: attempts stepper (0..planned) → successes stepper (0..attempts) → "What happened?" chips + text (primary) → difficulty chips → Done.
- **No**: attempts quick-pick (0 first; 1..5+) → if > 0, successes → "What got in the way?" chips (map to skip reasons) + text → Done.
- Done → `submitFeedback` → engine run → coaching streams into the sheet → optional follow-up chips (one question) → Back to Today.
- Offline: Done queues; the sheet closes with "Saved, will sync"; coaching appears on Today when synced.

## UF-4 Skip

From a Then row's menu or the Exercise screen: reason chips (No time / {dog} seems unwell / Something else) → item marked skipped → engine run → Today updates (health reason → light day).

## UF-5 Activation and swap

1. A slot frees (a skill graduates to maintenance) → next run activates the top deferred skill (ENG-073).
2. The coaching card after that session says: "Recall is in maintenance now, so tomorrow we add Leash walking."
3. Training Path (Dog tab) shows "Swap" on the newly activated skill for `agenda.swapWindowDays`; swap sheet lists other deferred goals with their one-line reasons; choosing one records the override and reruns the engine (ENG-074).

## UF-6 Comeback

1. First open after a gap ≥ 5 days → Today shows the comeback banner and a lighter agenda (D-039).
2. The coach note normalizes the gap; first session uses easy-win reps.
3. After one counted session confirms the level, the next day's agenda returns to normal; no message about lost streaks.

## UF-7 Escalation

- **Tier A** (S1/S2 yes, or a note flagged `human_aggression`): full-screen escalation (SAF §4): headline, one paragraph, referral block, actions "Find a professional" (opens resources) and "Continue with the basics anyway" → acknowledgment checkbox + choose in-scope goals → continue. Everything paused until then. Event logged.
- **Tier B**: card at the end of screening or in place of the coaching card: what we won't train and why, referral block, "Got it". Related skill excluded; other skills continue. Card reachable later from Safety & help.
- **False positive** from a note: "That's not what I meant" on the card removes the concern (SAF-022).

## UF-8 Paywall and checkout

1. Triggers: trial countdown (days 10–14, once per day), trial end on first open, locked item tap, second coaching of the day on free, Subscription screen.
2. Paywall: what stays, what narrows (free table), annual plan selected by default, monthly alternative, "Restore purchase" for returning subscribers, legal lines.
3. Start premium → Stripe Checkout (hosted) → return URL → Subscription screen shows active; Today unlocks on next render.
4. Manage → Stripe Customer Portal. Past due → banner with "Update payment".

## UF-9 Settings edits

- Capacity (minutes, sessions), equipment, timezone → save → "We'll adjust today's agenda" → engine run (ENG-011).
- Dog facts (DOB, household) → same.
- Tally toggle, theme, reminder time, weekly summary → save, no engine run.
- Re-run safety screening ("Something changed about {dog}") → UF-7 as applicable.

## UF-10 Account deletion

Dog tab → Owner settings → Delete account → explanation (30-day purge, subscription canceled) → type DELETE → soft delete → signed out → confirmation email.

## UF-11 Install and reminders

After the first coaching card (D-068): "Keep {dog}'s coach one tap away" → Install (browser prompt; iOS two-step instructions) → "Want a daily nudge?" → time picker → push permission. Declined → asked again after the seventh session, then never.

---
**Why**: The flows encode three Session 6 choices that are easy to lose in implementation: the complete Training Path precedes the account prompt, partial and failed sessions still produce counts and an explanation, and escalation has two severities with different consequences for the rest of training.
