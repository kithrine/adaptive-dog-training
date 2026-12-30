# Wireframe Specification

Status: written (Session 6). Owner: design + engineering. Per screen: regions top to bottom, components, data sources, behaviors, and states. Layout choices are in `wireframes-layouts.md`; mockups in `mockups/`. Component names refer to shadcn/ui primitives customized per `visual-design-reference.md`.

## 1. Onboarding question screen

| Region | Content | Source / behavior |
|---|---|---|
| Top bar | Back (chevron), progress bar (segment per screen, branch-aware), "Skip for now" only on optional questions | questionnaire definition |
| Question | One sentence, uses {dog} once known; optional one-line "why we ask" in muted text | questionnaire definition |
| Answer | Chip group (single or multi), or numeric quick-pick, or short text (name only), or date picker (DOB) | auto-advance 250 ms after a single-select tap; multi-select shows Continue |
| AI follow-up | Appears as a second question card below the answer when the branch is ambiguous; 2–5 chips | AI job 1 (FR-033); dismissible |
| Footer | Continue (multi-select only) | |

States: loading follow-up (skeleton card, 2.5 s max, then skip), offline (questionnaire works offline except follow-ups).

## 2. Safety screen

Same frame as §1 with: question text in regular weight, puppy-mouthing carve-out line for under-16-week dogs (SAF-014), two large buttons Yes / No stacked, "why we ask" always shown. A Yes on S1/S2 navigates to the Tier A screen (§15).

## 3. Training Path

| Region | Content | Source |
|---|---|---|
| Eyebrow + title | "Your training path" / "Here's how we'll start with {dog}" | |
| Fact chips | age, breed, owner experience, minutes/day | profile, dog |
| Starting with | numbered goal rows: skill name, one-line why | priority trace top-N, reason objects → AI job 3 phrasing or template |
| Coming soon | deferred goals with "joins as X settles" | deferred list (FR-042) |
| Commitment / Stage | two key-value rows | capacity, learning phase |
| Strategy | coach-note block, 1–2 sentences | template keyed on tier and age |
| Excluded-skills note | one line if any excluded concern, linking to Safety & help (the Tier B card itself was shown after screening, SAF-012) | SAF §4 |
| CTA | Begin Day 1 (anonymous → account screen) | |

Revisit mode (Dog tab): same screen with "Swap" links on newly activated skills and a "Change goals" link.

## 4. Create account

Title "Save {dog}'s path", subtitle "So tomorrow can adapt to today." Google button, divider, email + password, disclaimer checkbox (SAF-050 text, link to full), Continue, "Already have an account? Sign in". Errors inline. On success: link anonymous session, go to Today.

## 5. Today

| Region | Component | Source / behavior |
|---|---|---|
| Header | "Today for {dog}", date, total minutes; small badge of sessions left | agenda |
| Coach note | block with "From your coach" label, 1–3 sentences | agenda-level coaching text (AI job 3 "day note" variant or template from decisions) |
| Routine strip | compact row(s) for routine tracks with next-due hint | routine items (ENG-092) |
| Next up card | label, skill, stage name, minutes, reps; Start session button | first pending item |
| Then list | rows: checkbox circle, skill, stage name, minutes; overflow menu (Skip) | remaining items; completed rows show a sage check and move below |
| Locked rows (free) | same row with a lock glyph; tap → paywall | ENG-096 |
| Footer link | "See tomorrow" (premium) | projected agenda |
| Tab bar | Today · Progress · {Dog} | |

States: generating (skeleton + "Building today's agenda"), all done, comeback banner above the coach note, health-light day (single light item), offline (cached badge in header), free trial countdown pill (days 10–14).

## 6. Exercise

| Region | Component | Source / behavior |
|---|---|---|
| Top bar | Back, "Today · Session n of N" | |
| Title | "{Skill} · {Stage name}", "Stage n · about m min" | item |
| Params | 3 pinned tiles: distance / reps (or duration) / distraction | resolved params with units (TS-006) |
| Tabs | Setup · Do it · Trouble? | Setup default on a skill's first exercise; otherwise Do it |
| Setup tab | goal line; setup checklist (local, not persisted); common mistakes list | rendered exercise |
| Do it tab | instruction card (steps merged into "each rep" prose, 2–4 sentences, one tip line); tally module when toggle on; elapsed timer; "end on an easy rep" reminder | rendered exercise; timer client-side |
| Tally module | header with "Tally as I go" switch; two buttons Came / Didn't (min 56 px tall); pip row for planned reps; running count | local state, written to raw_answer on Finish |
| Trouble? tab | troubleshooting list; success criteria; "Stop if…" safety text; "Skip this session" link | rendered exercise |
| CTA | Finish session (sticky) | opens feedback sheet |
| Footer | safety line (SAF-051) | |

States: locked (paywall overlay with exercise name), template-rendered (identical layout), offline.

## 7. Feedback sheet

Bottom sheet, 85% height max, drag handle, dims the exercise behind.

| Step | Component | Rule |
|---|---|---|
| Finished? | segmented Yes / Partly / No | required |
| Yes → Tier 1 | by measurement type: number row 0..N (cue), band chips (interval), count stepper (management), reaction chips (exposure); pre-filled "From your tally" row with Adjust when tally on | required |
| Partly → attempts, successes | two steppers side by side; successes max = attempts | required |
| No → attempts | quick-pick 0 (first), 1..5+; successes stepper appears if > 0 | required |
| What happened? (Partly/No) | outlined block, title, helper line, quick chips (multi), text area; placeholder suggests specifics | at least one chip or text encouraged, not required |
| How did it feel? | chips Too hard / About right / Too easy | optional |
| Notes (Yes) | collapsed dashed field "Anything to add?" | optional |
| Done | primary button, sticky | submits; disabled until required fields set |

After Done the sheet content cross-fades to the coaching card (§8).

## 8. Coaching card

Inside the sheet: "From your coach" label; three short paragraphs appearing in order (acknowledge, observe, next) as the stream completes; optional follow-up question line + chips (one question, ENG §11); "Back to Today" ghost button. Escalation replacement: the card becomes the Tier B card or routes to the Tier A screen (SAF-021). Template fallback renders instantly.

## 9. Progress

| Region | Component | Source |
|---|---|---|
| Header | "{dog}'s progress", "Week n · {learning phase}" | |
| This week strip | three tiles: sessions this week, day streak (small), stages gained | agenda items |
| Working on | skill cards: name, "Stage n of N · {stage name}", stage dots (done / current / locked), status sentence; tap → Skill detail | skill_progress + status template |
| Coming soon / Maintaining | compact rows | status |
| Link | "See session journal" | |

Status sentences are templated from engine state (advance-ready, progressing, holding, simplified recently, biology-gated with age, fear-freeze, window closing) and never contain confidence numbers (PE-021).

## 10. Skill detail and Journal

Skill detail: stage list with dates entered, milestones (achieved with date, upcoming), current status sentence, "What this stage is about" (stage intro), recent sessions for the skill. Journal: reverse-chronological days; per item skill, result as the owner entered it, chips, note excerpt, coaching one-liner; milestone callouts; filter by skill.

## 11. {Dog} tab

Sections: Training path (→ §3 revisit), Goals, {dog}'s profile, Your settings (capacity, equipment, timezone, tally toggle, theme, reminders, weekly summary), Subscription, Safety & help (resources, re-screen, disclaimers, contact), Account (sign out, delete).

## 12. Paywall

Full-screen sheet: title "Keep {dog}'s coach adapting", three bullets of what premium keeps, free-vs-premium compact table, plan toggle with Annual preselected ($59.99/yr, "$5/mo") and Monthly ($9.99), Start premium, Restore purchase, legal lines, close (X) except at trial end where close returns to the narrowed Today.

## 13. Subscription

Status card (Trial: n days left / Premium renews on date / Free / Past due with Update payment), Manage (Customer Portal), plan details, cancel link to portal.

## 14. Install prompt

Card over Today after the first coaching card: title, one line of benefit, Install (triggers `beforeinstallprompt` or iOS instructions sheet with two illustrated steps), Not now. Followed by reminder opt-in card with a time picker.

## 15. Escalation Tier A screen

Full screen, no tab bar: headline "This needs more than an app.", paragraph (SAF §4), referral block (three organizations + vet line + no-endorsement line), primary "Find a professional", secondary "Continue with the basics anyway" → acknowledgment checkbox + goal list to keep → Continue. Also reachable from Safety & help.

## 16. Escalation Tier B card

Inline card: title "We won't work on {concern label} in the app", one-sentence why, referral block collapsed behind "Where to get help", "Got it". On a note-triggered card: "That's not what I meant" link (SAF-022).

## 17. Admin (desktop, /admin)

Frameworks list (skill, published version, drafts); editor page with JSON editor (schema-aware, inline errors), right pane preview (stage cards, exercise cards with placeholders resolved for a sample dog), diff tab vs published, actions Save draft / Validate / Publish; Config page same pattern with the CFG- validation list; Dogs page with "Rebuild progress" per dog (admin only).

---
**Why**: Each region names its data source so a coding agent never has to invent what a screen shows. The two places the spec is most prescriptive, the exercise screen's Do it tab and the feedback sheet's branches, are the two places the mockups changed the product: the opt-in tally and the Partly/No counts with a promoted "what happened" question.
