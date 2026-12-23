# UX Specification

Status: written (Session 6). Owner: product + design. Decisions: D-013, D-014, D-036, D-038, D-060 to D-069. Requirement IDs: `UX-`. Companion docs: `user-flows.md`, `wireframe-spec.md`, `wireframes-layouts.md`, `visual-design-reference.md`, `content-and-tone.md`, and the chosen mockups in `mockups/`.

## 1. Principles

| ID | Principle |
|---|---|
| UX-001 | **One question, answered daily**: every screen exists to help the owner know what to do with their dog today and why. Features that do not serve that are not in MVP. |
| UX-002 | **Coach, not planner**: the system always says why. Every recommendation shown comes with the engine's reason in plain language (D-022). |
| UX-003 | **Hands full**: the exercise and feedback surfaces are designed for one thumb, a leash in the other hand, and a puppy at the feet. 44 px targets, bottom-anchored actions, no typing required to complete a session. |
| UX-004 | **Under 30 seconds to log**: required feedback is two taps and one answer (D-012, FR-072). |
| UX-005 | **Narrow, never block**: the free tier, offline mode, and AI outages narrow the experience; they never stop training or feedback (FM-021, AI-002). |
| UX-006 | **No numbers that judge**: no confidence scores, no percent grades on the dog; counts the owner entered are shown back, nothing derived (D-019). |
| UX-007 | **Calm on bad days**: low ratings, skips, gaps, and escalations get the warmest, plainest copy in the product (`content-and-tone.md`). |

## 2. Information architecture

```
Onboarding (anonymous)            App (authenticated)
├─ Welcome                         ├─ Today  ──────────── Exercise ── Feedback sheet ── Coaching card
├─ Dog basics                      │                     └─ Projected days (preview)
├─ Owner & time                    ├─ Progress ────────── Skill detail ── Journal
├─ Safety screening (7)            └─ {Dog} ───────────── Training Path ── Goals (swap/add)
├─ Goals                                                  ├─ Dog profile ── Owner settings
├─ Training Path (full)                                   ├─ Subscription (paywall, portal)
└─ Create account → Day 1                                 └─ Safety & help (escalation resources)
Overlays: paywall, escalation (Tier A screen / Tier B card), comeback banner, install prompt, offline banner
Admin (desktop): framework editor, config editor, dog rebuild
```

| ID | Rule |
|---|---|
| UX-010 | Three bottom tabs: Today, Progress, {Dog} (the dog's name). Today is the default and the only tab that shows a badge (sessions left today). |
| UX-011 | Goals, profile, subscription, and safety resources live under the {Dog} tab; there is no separate Goals tab (D-060 rationale). |
| UX-012 | Onboarding runs in an anonymous session; the complete Training Path is visible before any account prompt (D-066). |

## 3. Screen inventory

| Screen | Purpose | Entry | Primary action | Key states |
|---|---|---|---|---|
| Welcome | Set expectations: "Tell us about {dog} and we'll build the first week in under 5 minutes." | first visit | Start | returning user → sign in link |
| Onboarding question | One question, chips or short input, progress bar | sequence | select → auto-advance | back, AI follow-up inline, resumable |
| Safety screen | One yes/no screening question with "why we ask" | after dog basics | Yes / No | Tier A → escalation screen; Tier B → card at end |
| Training Path | The first wow: what we'll start with and why | end of onboarding; Dog tab later | Begin Day 1 (→ sign-up if anonymous) | deferred goals block; excluded concerns note |
| Create account | Save the path | Begin Day 1 while anonymous | Email + password or Google | error, existing email → sign in |
| Today | Daily agenda | app open; tab | Start session (Next up) | empty (all done), comeback, health-light day, locked items (free), offline cached, generating |
| Exercise | Run one exercise | Start / row tap | Finish session | tabs Setup / Do it / Trouble?; tally on/off; timer; locked (paywall) |
| Feedback sheet | Capture result | Finish | Done | Yes / Partly / No variants; tally pre-filled; offline queued |
| Coaching card | Reaction and what changes | after Done | Back to Today; follow-up chips | streaming, template fallback, escalation replacement |
| Projected days | Preview tomorrow and the day after | Today → "See tomorrow" | none | labeled "may change"; hidden on free |
| Progress | Where each skill stands | tab | tap skill | this-week strip; cards; deferred list; empty (day 1) |
| Skill detail | Stage history, milestones, status | Progress card | none | milestone celebration |
| Journal | Session history | Progress link | none | infinite scroll, filters by skill |
| Training Path (revisit) | Current priorities and deferred goals | Dog tab | Swap a newly activated skill (within window) | swap sheet |
| Goals | Add or remove goals | Dog tab | Save (→ engine run) | excluded skills absent; cap note |
| Dog profile / Owner settings | Edit facts, capacity, equipment, reminders, tally toggle, theme | Dog tab | Save | re-run notice when priority-affecting |
| Subscription | Plan, status, manage | Dog tab; paywall | Subscribe / Manage | trial countdown; past due |
| Paywall | Convert | trial end; locked item; coaching cap; settings | Start premium (annual default) | monthly alternative; restore |
| Safety & help | Resources, re-screen, disclaimers | Dog tab; escalation | links | |
| Escalation Tier A | Full pause with referral | screening or note | Find a professional / Continue basics (acknowledge) | acknowledgment checkbox |
| Escalation Tier B card | Skill excluded notice | screening end; in place of coaching | Got it | |
| Install prompt | Home-screen install + reminder opt-in | after first coaching card | Install / Not now | iOS instructions |
| Admin: framework editor | Edit/validate/publish framework versions | /admin | Publish | validation errors, diff, preview |
| Admin: config editor | Edit/validate/publish engine config | /admin | Publish | validation errors |

## 4. Interaction rules

| ID | Rule |
|---|---|
| UX-020 | Today: the Next up card is the engine's first item; tapping any "Then" row starts that session instead (any order, D-038). Started items are pinned until finished or skipped. |
| UX-021 | Exercise: parameters (distance, reps, duration, distraction) are read-only and pinned; the Do it tab is the default; Setup is the default only for the first exercise of a new skill. |
| UX-022 | Tally: a toggle in the Do it tab header ("Tally as I go"), remembered in `profiles.tally_mode`, default off. When on, two buttons (Came / Didn't) and a pip row; when the tally count is below the planned reps at Finish, the sheet pre-fills and asks to confirm. |
| UX-023 | Feedback sheet: Yes shows the framework's Tier 1 question; Partly and No show attempts (0 allowed), successes (if attempts > 0), and the "what happened" block with chips and free text as the primary question (D-062). Difficulty chips appear in all three. |
| UX-024 | Coaching card: replaces the form in the same sheet; parts render as they complete (acknowledge, observe, next); the optional follow-up question appears below as chips; "Back to Today" is always visible. If AI is unavailable, the template response renders instantly with no visual difference except no streaming. |
| UX-025 | Locked items (free tier) show skill, stage name, and minutes; tapping opens the paywall with that exercise named (FM-010). |
| UX-026 | Comeback: a banner on Today ("Welcome back. Today is a lighter day on purpose.") with no streak loss messaging (D-039). |
| UX-027 | Activation: when a deferred skill is activated, the coaching card says so and the Training Path shows a "Swap" link for `agenda.swapWindowDays` (D-037). |
| UX-028 | Skip: available from a session row's overflow menu and from the Exercise screen; asks for a reason chip; no confirmation dialog. |
| UX-029 | Offline: Today, Exercise, and the feedback sheet work from cache; Done queues with a "Saved, will sync" toast; the coaching card shows "We'll have your coach's notes when you're back online." |
| UX-030 | Escalation: Tier A is a full-screen takeover that cannot be dismissed without choosing an action; Tier B is an inline card dismissible with "Got it" and reachable later from Safety & help (SAF §4). |
| UX-031 | Projected days are labeled "may change based on today" and never show Start buttons. |
| UX-032 | Install prompt: shown once after the first completed session's coaching card, again after the seventh if declined, never more (D-068). |

## 5. Accessibility and ergonomics

| ID | Rule |
|---|---|
| UX-040 | WCAG 2.1 AA contrast; all interactive targets ≥ 44 × 44 px; primary actions within thumb reach (bottom 40% of the screen). |
| UX-041 | Full keyboard and screen-reader support for every flow; the tally buttons announce running totals. |
| UX-042 | Respect `prefers-reduced-motion`; streaming text has no blinking cursor when reduced motion is on. |
| UX-043 | Text scales with system font size up to 200% without clipping the feedback sheet. |
| UX-044 | Light and dark themes from the same tokens (D-069). |

## 6. Analytics events (PostHog)

`onboarding_started`, `onboarding_step {id}`, `safety_screen_positive {tier}`, `training_path_viewed`, `account_created {method}`, `today_viewed {items, locked}`, `session_started {skill, stage}`, `tally_toggled {on}`, `feedback_submitted {completed, attempts, source, duration_ms}`, `coaching_viewed {source: ai|template}`, `followup_answered {trigger}`, `skip {reason}`, `skill_activated`, `skill_swapped`, `comeback_shown {gap_days}`, `install_prompt {action}`, `reminder_opt_in {on}`, plus the funnel events in `../product/freemium-model.md` §6. No free text and no PII in any event.

## 7. Traceability

| Requirement | Screen |
|---|---|
| FR-030..035 | Onboarding question, Safety screen |
| FR-040..042 | Training Path |
| FR-050..058 | Today, Projected days, Skip |
| FR-060..063 | Exercise |
| FR-070..077 | Feedback sheet, Coaching card |
| FR-080..082 | Coaching card |
| FR-100..101 | Progress, Skill detail, Journal |
| FR-110..111 | Paywall, Subscription |
| FR-120 | Escalation Tier A / B, Safety & help |
| FR-130..131 | Admin |
| FR-140..142 | Install prompt, Settings |

---
**Why**: The chat's PM insisted the home screen be "today's training" and that the first wow moment is "this app gets my dog." Session 6 tested those as mockups: the chosen Today screen leads with a coaching note and a single Next up card; the exercise screen is built for a hand that is holding treats; the feedback sheet captures real counts even from partial sessions because Kit pointed out that a bare "No" teaches nobody anything; and the Training Path is shown in full before any email because forcing an email before results is where Kit personally abandons products.
