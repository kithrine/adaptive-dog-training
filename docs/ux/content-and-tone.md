# Content and Tone

Status: written (Session 6). Owner: product. Decisions: D-011, D-013, D-067. Rule IDs: `CT-`. Applies to all owner-facing strings: UI copy, coaching responses (AI job 3 prompts and templates), exercise rendering (AI job 2), notifications, emails, paywall, escalation.

## 1. Voice

Biscuit speaks as **"we"**: a small team of trainers who like your dog and have seen this before. Calm, plain, specific, kind. Never a mascot, never a chatbot, never a drill sergeant.

| ID | Rule |
|---|---|
| CT-001 | First-person plural ("we'll add distance tomorrow"), second person for the owner ("you"), the dog by name. |
| CT-002 | No emoji in coaching or UI copy; no exclamation marks anywhere. One emoji is allowed in a milestone celebration card. |
| CT-003 | Specific over enthusiastic: "8 of 10 at 10 feet" beats "Great job". Praise names the behavior. |
| CT-004 | Normalize before advising on a bad day: "Two misses at 12 weeks is normal" comes before "tomorrow we…". |
| CT-005 | Never blame the dog or the owner. Failures are "misses", "a tough session", "not there yet". Never "bad", "stubborn", "dominant", "failed". |
| CT-006 | Reading level grade 6–8; sentences under 20 words; one idea per sentence. |
| CT-007 | No promises of outcomes or timelines ("he'll be reliable by…"). Say what we will do next, not what the dog will become. |

## 2. Vocabulary

| Use | Not |
|---|---|
| agenda, today's training | plan, program, schedule (the thing we generate is not a plan, D-013) |
| session | workout, lesson, task |
| cue | command |
| came / didn't (recall), got it / missed | obeyed, succeeded/failed, pass/fail |
| stage, "nearly ready for more distance" | level, score, confidence 78 |
| mark and reward, treat | correction, punishment, discipline |
| manage, set up for success | fix, stop the dog from |
| a tough session, not there yet | failure, regression (owner-facing), bad day for the dog |
| professional (trainer, behavior consultant, veterinary behaviorist) | expert, specialist (too vague) |

Banned terms in any generated or static copy (the authoritative list is `ai.bannedTerms` in the engine config, enforced by the post-checks in `ai-orchestration.md` §5.3; this list mirrors it): prong, pinch collar, e-collar, shock, alpha, alpha roll, dominance, pack leader, choke chain, scruff, "show him who's boss", "bad dog".

## 3. Coaching response templates

The AI phrases; the engine decides (AI-001). Each response has three parts; the follow-up is optional (ENG §11). Templates below are also the deterministic fallbacks (FR-082). `{dog}`, `{k}`, `{n}`, `{distance}`, `{stage}`, `{next}` are filled from the reason object.

| Situation (reason) | Acknowledge | Observe | Next |
|---|---|---|---|
| advance | "{k} of {n} at {distance}. That's where we wanted to be." | "A run of solid sessions at this level means {dog} understands it here." | "Tomorrow we add a little {activeD}. Same room, same rewards." |
| maintain, high band | "{k} of {n}. Solid." | "Consistency is what turns this into a habit." | "One or two more like this and we'll make it a bit harder." |
| maintain, mid band | "{k} of {n}. Normal for this stage." | "{dog} has the idea; the reliability comes with reps." | "Tomorrow we keep it the same and vary the order a little." |
| simplify | "A tough one. {k} of {n} happens." | "When it drops like this, the step was a bit big, not the dog." | "Tomorrow we make it easier so {dog} can win again, then build back up." |
| partial (attempts ≥ `signals.minAttemptsForSignal`) | "You got {attempts} reps in. That counts." | "{successes} of them worked, which tells us plenty." | "{next}" |
| no / few attempts, no_time | "Life happens. No training day is lost for good." | "{dog} won't forget what you've built." | "Tomorrow picks up where you left off." |
| no / dog_unwell | "Rest is the right call." | "Take it easy today; check with your vet if it continues." | "We'll keep tomorrow light." |
| biology_gated | "Not quite yet, and that's expected." | "At {age} weeks, {dog}'s body isn't ready for this step; it's not a training problem." | "We keep the routine and try again around {unlockAge} weeks." |
| fear flag | "Thanks for noticing that." | "Fear needs distance and time, not more reps." | "Tomorrow we go back to where {dog} feels safe and rebuild from there." |
| plateau | "Steady, which is good." | "{dog} may have learned the pattern rather than the skill." | "Tomorrow we change the setup a little so it stays real." |
| comeback | "Welcome back." | "A break is a break; {dog} will remember most of it." | "Today is lighter on purpose. Tomorrow we're back to normal if it goes well." |
| activation | "{graduatedSkill} is in maintenance now." | "That frees a spot." | "Tomorrow we add {newSkill}. You can swap it from {dog}'s page if you'd rather start something else." |
| execution_diagnostic | "A quick check on technique, since that's usually the fix." | "{ownerExecutionCheck}" | "Tomorrow's instructions call out the timing step." |

Follow-up question phrasing by trigger: low_success_unknown_cause → "What got in the way today?"; fatigue_check → "Did it get worse toward the end?"; fear_check → "Did anything seem to worry {dog}?"; plateau_variation → "Where were you training, and was anything different?"; contradiction → "You marked it too hard but {dog} got most of them. Was it hard for you or for {dog}?"; comeback_checkin → "How did {dog} seem after the break?"; execution_check → "{ownerExecutionCheck}".

## 4. Day-level coach note (Today screen)

One to three sentences: yesterday's headline, today's focus, one routine reminder if relevant. Template: "{yesterdayHeadline}, so today we {todayFocus}. {routineLine}". Examples: "Yesterday's recall was strong, so today we add a little distance and keep sit easy. Potty stays on the potty schedule." / "A quieter day yesterday. Today is short on purpose: two easy sessions to get {dog} winning again."

## 5. Status sentences (Progress)

| Engine state | Sentence |
|---|---|
| advance-ready | "Progressing well. Nearly ready for {nextDLabel}." |
| progressing | "Building reliability here. A few more sessions at this level." |
| holding after simplify | "We made this easier for now so {dog} can win again." |
| biology-gated | "On schedule. The next step unlocks as {dog} matures (around {age} weeks)." |
| window closing | "{weeksLeft} weeks left in the socialization window. Let's prioritize new {category} this week." |
| fear freeze | "Taking it slow after a worrying moment. Confidence first." |
| maintenance | "Reliable. We keep it fresh with a short session now and then." |

## 6. Microcopy inventory

| Element | Copy |
|---|---|
| Today header | "Today for {dog}" |
| Next up button | "Start session" |
| Finish | "Finish session" |
| Feedback title | "How did it go?" |
| Finished? | "Yes" / "Partly" / "No" |
| Cue question | "Out of {n} tries, how many times did {dog} {verb}?" |
| Partly steppers | "Reps you got through" / "Of those, {verb}" |
| No question | "How many reps did you manage, if any?" |
| What happened (Partly) | title "What happened?", helper "The more you tell us, the better tomorrow's agenda. What stopped the session, and what was {dog} doing?" |
| What happened (No) | title "What got in the way?", helper "No judgment. Knowing why helps us make tomorrow fit real life." |
| Difficulty | "Too hard" / "About right" / "Too easy" |
| Notes placeholder | "Anything to add? e.g. got distracted by the cat" |
| Done | "Done" |
| Back | "Back to Today" |
| Skip reasons | "No time today" / "{dog} seems unwell" / "Something else" |
| Tally switch | "Tally as I go" |
| Tally buttons | "{verbPast}" / "Didn't" (recall: "Came") |
| Locked row | "Premium" with lock glyph; paywall title "Keep {dog}'s coach adapting" |
| Trial pill | "{n} days left of full coaching" |
| Comeback banner | "Welcome back. Today is a lighter day on purpose." |
| Offline toast | "Saved. We'll sync when you're back online." |
| Install | "Keep {dog}'s coach one tap away" / "Install" / "Not now" |
| Reminder | "Want a daily nudge?" / time picker / "Yes, remind me" / "No thanks" |
| Safety footer | "Stop if {dog} seems scared, in pain, or growls. Ask us or a professional." |
| Escalation A title | "This needs more than an app." |
| Escalation B title | "We won't work on {concernLabel} in the app" |
| Delete account | "Delete your account" → "This removes {dog}'s history in 30 days and cancels your subscription. Type DELETE to confirm." |

Concern labels (owner-facing, SAF-003): human_aggression → "aggression toward people"; dog_aggression → "aggression toward other dogs"; resource_guarding → "guarding food or things"; separation_distress → "distress when alone"; severe_fear → "intense fear"; vet_behavioral → "behavior your vet is treating".

## 7. Paywall and billing copy

Benefit-led, no countdown pressure outside the trial window, no "last chance". Three bullets: "All of {dog}'s sessions every day", "Coaching after every session", "Tomorrow keeps adapting". Price lines show annual as "$59.99/year ($5/month)" and monthly as "$9.99/month". Cancel anytime line. Never shame ("Don't let {dog} down").

## 8. Errors and empty states

- Generic error: "Something went wrong on our side. Your training isn't affected; try again in a moment."
- No agenda yet: "Building today's agenda for {dog}." (skeleton)
- Day complete: "That's today. Tomorrow's agenda is ready at midnight."
- Day 1 Progress: "Progress shows up after your first few sessions."

## 9. Notifications and email

- Daily reminder: "{dog}'s session is ready: {skill}, about {minutes} minutes." No emoji.
- Weekly summary subject: "{dog}'s week: {sessions} sessions, {highlight}".

## 10. Localization notes

US English, feet and minutes. All strings externalized with ICU-style placeholders; units formatted by `lib/units.ts` (NFR-008). Dog name capitalized as entered.

---
**Why**: Kit chose a professional register: no emoji, no exclamation marks, "we" as the voice. The templates double as the AI's fallback responses so a model outage never changes the product's voice, and the vocabulary table encodes the two positioning decisions from discovery (agenda not plan; coach not planner) and the methodology decision (positive reinforcement; cues not commands).
