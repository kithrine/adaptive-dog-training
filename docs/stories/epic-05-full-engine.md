# Epic 05 — Full Adaptive Engine

Goal: every rule in the engine spec implemented behind the interface from Epic 02, with fixture coverage per rule, config versions publishable from admin, and progress rebuildable from history. Exit: a fixture report covering every ENG rule and a scripted scenario walkthrough on a seeded dog.

References (private): `../../packages/core/docs/adaptive-engine-spec.md`, `../../packages/core/docs/engine-config.md`, `../../packages/core/docs/priority-engine.md`, `../../packages/core/docs/progression-methodology.md`; public `../architecture/data-model.md` §5.

## S-05-01 Confidence (M)

- Given window data, then confidence is computed per ENG §6.2 with the config weights (latency weight 0 in MVP, D-034) and stored with components.
- Given advance conditions met on success but confidence below `advanceConfidence`, then the decision is `maintain` with reason input `confidence` (ENG-042, PE-020).
- Given the Puppy A / Puppy C example in `priority-engine.md` §4, then the fixture reproduces the §4 worked example within rounding.

Refs: ENG-042, PE-020..022, D-019, D-034.

## S-05-02 Biology gates (S)

- Given a stage with `minimumAgeWeeks` above the dog's age or unmet prerequisites, then advance into it is blocked with reason `biology_gated`, and coaching hooks label the failure biological (ENG-030, PM-030).
- Given a routine track gated at its next stage, then its current-stage routine items continue (PE-003).

Refs: ENG-030, PE-003, PM-030, FR-091.

## S-05-03 Secondary signals (L)

- Given the conditions in ENG-032..038 (fatigue, fear, plateau, environment regression, health, adolescence, comeback detection), then the corresponding flags are set with config thresholds and the precedence `health > fear > fatigue > comeback > plateau` is applied in later steps.
- Given a fear flag, then advancement freezes for `fearFreezeDays` and exercise selection uses the highest-confidence environment at reduced D (ENG-033, ENG-081).
- Given a plateau flag, then novel variants are selected first before any advance (ENG-034, ENG-081).
- Given the first sessions in a new environment, then they are excluded from simplify evaluation (ENG-035).

Refs: ENG-032..038, PM-031..036, FR-092.

## S-05-04 Owner tiers and revision (M)

- Given a tier, then threshold, minSessions, cap, D step, and coaching depth come from config (ENG-050).
- Given promotion conditions (ENG-051), then `ownerTierUpdate` is emitted and `profiles.owner_tier` updated; given diagnostic conditions (ENG-052), then `execution_diagnostic` is flagged and never demotes.
- Given difficulty taps, then ENG-053 adjustments apply within stage ranges (ENG-083).

Refs: ENG-050..053, PE-010..012, D-018.

## S-05-05 Full priority formula and windows (M)

- Given config weights and framework metadata, then all six terms compute per ENG §7.2, with the socialization window multiplier from `windows.socialization.curve` and adolescence boosts (PE-030, PE-031).
- Given the four scenarios in `priority-engine.md` §1, then fixtures reproduce the documented rankings.
- Given graduated skills, then only safety and decay contribute (ENG-061).

Refs: ENG-060, ENG-061, PE-001, PE-030, PE-031.

## S-05-06 Selection caps, groups, activation, swap (M)

- Given maintenance slots and frequency, then maintenance skills are scheduled per ENG-071; given safety-critical advancing skills, then they appear daily (ENG-076).
- Given a skill group (Puppy Foundations), then at most `groupMaxConcurrent` components advance at once and the UI label groups them (ENG-075, D-035).
- Given activation, then the coaching hook announces it and a swap within `swapWindowDays` records an owner override honored on the next run (ENG-073, ENG-074, D-037).
- Given status transitions (ENG §7.4), then `active_maintenance` becomes `graduated` after `maintenanceWeeks` with confidence at threshold.

Refs: ENG-070..076, D-035, D-037.

## S-05-07 Comeback mode (S)

- Given a gap ≥ `comeback.gapDays`, then the first day uses `minutesFactor`, easy-win openers, reduced D, and all skills freeze for advancement until one counted session confirms the level; given a gap ≥ `regressDays`, advancing skills above stage 1 drop one stage (ENG-078, ENG-079).
- Given the comeback flag, then Today shows the banner and the coaching uses the comeback template (UX-026, CT §3).

Refs: ENG-038, ENG-078, ENG-079, FR-058, D-039.

## S-05-08 Capacity trimming and entitlement locking (S)

- Given planned minutes above capacity, then items are dropped in the order of ENG §7.5 with reason `capacity_trimmed`, never routine items.
- Given entitlement `free`, then items beyond `entitlement.freeDailyItems` are marked `locked` (ENG-096) and Today renders them per UX-025; the engine never reads billing details (FR-110).

Refs: ENG §7.5, ENG-096, FM-010..012.

## S-05-09 rebuild_progress and audit cron (M)

- Given `rebuild_progress(dogId)`, when run, then `skill_progress` is recomputed by replaying counted items through the engine's step functions using each item's locked framework version and recorded config version, without touching history or agendas (DM-020, DM-021).
- Given the nightly audit cron, then a sample of dogs is rebuilt and compared; divergence alerts (DM-022).

Refs: DM-020..022, ARC-012, D-042.

## S-05-10 Config versions and admin publish (M)

- Given `engine_config_versions`, then exactly one is published; the engine loads it per run and records it on the agenda (CFG-001, CFG-002).
- Given an admin edit, then a draft is created, validated against CFG-010..019, and published explicitly; invalid configs fail closed (CFG-003, CFG-015).
- Given local and test environments, then `engine.default.json` equals the initial published version (CFG-004).

Refs: CFG-001..019, FR-131.

## S-05-11 Fixture coverage for every rule (L)

- Given the list of `ENG-`, `PM-`, and `PE-` rule ids, then a fixture scenario exists per id and a coverage report lists any id without one; CI fails on gaps.
- Given version locking, then a scenario publishes a new framework version and asserts a locked dog's output is unchanged (ENG-014, FS-021).
- Given determinism, then a property test runs 200 random states twice and asserts deep equality (ENG-002).

Refs: ENG §12, NFR-004, ARC-011.

## S-05-12 Demo checkpoint (S)

- Given the coverage report in CI and a seeded dog on the preview URL, when Kit follows the script (a fear note freezes recall; a 6-day gap triggers comeback; graduating potty activates leash and offers a swap; a config change to `tiers.first_time.threshold` alters tomorrow without a deploy), then each behavior is visible on the phone and explained in the coaching card.
