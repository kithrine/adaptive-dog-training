# Epic 03 — Onboarding and Training Path

Goal: an anonymous owner answers a branching questionnaire with safety screening, picks goals, sees the complete Training Path, and creates an account to begin Day 1. Exit: complete onboarding on a phone and create the account.

References: `../ux/user-flows.md` UF-1 and UF-7, `../ux/wireframe-spec.md` §1–4, §15–16, `../product/safety-escalation.md`, `../product/prd.md` §3.2–3.5.

## S-03-01 Anonymous session and resumable state (S)

As a new owner I want to start without an account and come back later so that an interruption does not lose my answers.

- Given a first visit to Welcome, when I tap Start, then an anonymous session exists and `profiles.onboarding_state` tracks the current step.
- Given I close the browser mid-questionnaire, when I return on the same device, then I resume at the same step with prior answers intact (FR-035).
- Given an anonymous user inactive for 7 days, then the purge job removes it (DM §9).

Refs: FR-005, FR-035, D-066.

## S-03-02 Questionnaire definition and runner (L)

As the maintainer I want the questionnaire as a versioned TypeScript definition with branching, rendered by one generic question screen, so that changes are data edits.

- Given `questionnaire.ts` (version 1) with questions, answer types (single, multi, number pick, text, date), and branch predicates on prior answers (age band, goals, concerns, experience, time), then the runner renders one question per screen with a branch-aware progress bar (UX wireframe §1).
- Given a single-select tap, then the runner auto-advances after 250 ms; multi-select shows Continue; Back always works.
- Given the full path for a 12-week puppy with four goals, then the screen count is between 12 and 18 and the flow completes in under five minutes in a timed walkthrough (FR-034).
- Given answers, then they persist to `assessments.answers` keyed by question id with the definition version.

Refs: FR-030, FR-034, D-065.

## S-03-03 Dog and owner screens (M)

As a new owner I want to enter my dog's basics and my own capacity so that the path fits both of us.

- Given dog basics, then name, breed search (with mixed/unknown), DOB or approximate age (stored as estimated DOB, FR-011), sex, spay/neuter, acquired date, training history, and household flags are captured (FR-010).
- Given owner questions, then experience, minutes per day, sessions per day, and equipment chips are captured and the owner tier prior is derived (FR-020, FR-021).

Refs: FR-010, FR-011, FR-020, FR-021.

## S-03-04 Safety screening and escalation (L)

As the product I want the seven screening questions and the two escalation tiers so that excluded cases are routed, not trained.

- Given screens S1–S7 in order with "why we ask" and the puppy-mouthing carve-out under 16 weeks (SAF-014), then a Yes on S1 or S2 immediately shows the Tier A screen; a Yes on S3–S7 is recorded and the Tier B card shows after screening (SAF-011, SAF-012).
- Given Tier A, then training is paused (`dogs.excluded_concerns` set, `dog_events.escalation_shown` logged) until the owner either opens resources or acknowledges with the SAF-030 checkbox and chooses in-scope goals.
- Given Tier B, then the related skills are excluded from goal selection and from the engine's candidate set (SAF-001, SAF-002), and the card is reachable later from Safety & help (SAF-032).
- Given the referral block, then it shows the three organizations, the vet line, and the no-endorsement line (SAF-040).
- Given the anti-persona test cases, then each produces the documented tier, exclusion, and event.

Refs: FR-031, SAF-001..014, SAF-030..041, SEC-030, SEC-031, D-054, D-055.

## S-03-05 Goals selection (S)

As a new owner I want to pick what to work on from the system's skills so that the engine knows my priorities.

- Given the goals screen, then skills are grouped Foundations / Common challenges / Fun, excluded skills are absent, and I can select any number and then rank my top two as primary (FR-032).
- Given selections, then `dog_goals` rows exist with rank primary or secondary.

Refs: FR-032, D-003.

## S-03-06 Branch questions and baselines (M)

As the engine I want age- and goal-specific answers and management-track baselines so that the first agenda is specific.

- Given selected management skills (potty, jumping, barking), then baseline questions capture current frequency (e.g., accidents per day, jumps per greeting) and store them for the framework's baseline (`measurement.tier1.baselineDays`).
- Given an ambiguous branch flagged in the definition, then the AI follow-up (Epic 06) is requested; until Epic 06 ships, the branch falls back to a static clarifying question.

Refs: FR-030, FR-033.

## S-03-07 First engine run and Training Path (M)

As a new owner I want to see how we will start with my dog and why before I commit so that I trust the recommendations.

- Given completed answers, when the engine runs for the first time, then framework versions are locked into `skill_progress` (D-024), today's agenda exists, and the Training Path screen renders from the priority trace: fact chips, "Starting with" goals with one-line reasons, "Coming soon" deferred goals, commitment, stage, strategy note (FR-040, FR-042, D-063).
- Given engine-recommended skills the owner did not select (e.g., socialization), then they appear with their reason and `dog_goals.source = recommended`.
- Given a loading period, then the "Building {dog}'s path" state shows facts, not a fake progress bar.
- Given the anonymous user, then the full path is shown with no blur or gate (D-066).

Refs: FR-040..042, ENG-060, PE-002, D-014, D-066.

## S-03-08 Account creation and linking (M)

As a new owner I want to save my dog's path by creating an account so that tomorrow can adapt to today.

- Given Begin Day 1 while anonymous, then the Create account screen (email + password or Google) with the disclaimer checkbox (SAF-050) appears; on success the anonymous session is linked, the disclaimer acceptance is logged with version, and I land on Today without an engine rerun.
- Given an email already registered, then I am offered sign-in and, on success, asked whether to replace the account's dog with the new one or discard the new one (one dog per account in MVP, FR-004).

Refs: FR-001, FR-005, SAF-050, SEC-032, D-066.

## S-03-09 Demo checkpoint (S)

- Given the preview URL on a phone, when Kit completes onboarding as "Sarah with Bailey" (12-week Lab, first-time, 20 min/day, goals potty, recall, leash, sit) and separately as the Tier A anti-persona, then the first reaches the Training Path with socialization recommended and sit deferred, creates the account, and lands on Today; the second sees the Tier A screen and can continue only after acknowledgment.
