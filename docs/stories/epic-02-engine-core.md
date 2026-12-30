# Epic 02 — Framework Schema and Engine Core

Goal: the typed framework and config documents with validation, and the engine skeleton behind its final interface implementing the core rules, proven by the Puppy A / Puppy B fixtures, plus the command that imports frameworks from `content/`. Exit: a test report where Puppy A advances and Puppy B simplifies, and one framework imported from `content/frameworks/`.

References (private): `../../packages/core/docs/framework-schema.md`, `../../packages/core/docs/engine-config.md`, `../../packages/core/docs/adaptive-engine-spec.md`, `../../packages/core/docs/progression-methodology.md`, `../../packages/core/docs/priority-engine.md`.

## S-02-01 Framework schema and validation (M)

As the maintainer I want the framework document as a Zod schema with the FS- publish rules so that a bad framework cannot reach a dog.

- Given the TypeScript shape in `framework-schema.md` §1, then `packages/core/src/frameworks/schema.ts` exports `FrameworkSchema` and types.
- Given `validateFramework(doc)`, when a document violates any of FS-001..013, then the result lists each violated rule id, JSON path, and message; when valid, it returns `ok`.
- Given the recall example in `framework-schema.md` §5, then it validates.
- Given a synthetic fixture framework per measurement type (cue, interval, management, exposure) in `src/__fixtures__/frameworks/`, then all validate. These fixtures are invented, not the curriculum (D-058).

Refs: FS-001..014, D-023, D-040.

## S-02-02 Engine config schema and defaults (S)

As the maintainer I want the engine config as a Zod schema with the defaults table as `engine.default.json` so that no number lives in code.

- Given `engine-config.md` §2–3 and §6–8, then `packages/core/src/config/schema.ts` and `engine.default.json` match, including `ai`, `entitlement`, and `signals.minAttemptsForSignal`.
- Given CFG-010..019, when a config violates one, then validation names it.
- Given the engine code, then a lint rule or test fails on numeric literals in `packages/core/src/engine/**` except `0`, `1`, `100`, and array indexes.

Refs: CFG-001..019, D-017.

## S-02-03 Engine state and output types (S)

As the maintainer I want `EngineState`, `EngineOutput`, `ReasonObject`, and `generateAgenda(state, config, now)` defined so that every later rule has a place to live.

- Given `adaptive-engine-spec.md` §1, then the types exist with `reasonSchemaVersion` and the `trace` array.
- Given the same state, config, and `now`, when `generateAgenda` runs twice, then the outputs are deeply equal (ENG-001, ENG-002).
- Given a state referencing a framework version not present in `state.frameworks`, then the engine throws a typed error (ENG-003).

Refs: ENG-001..004, ENG-100.

## S-02-04 Signal processing: cue and management (M)

As the engine I want raw feedback converted to normalized success signals so that progression can reason about them.

- Given a cue-skill session with `successes` and `attempts`, then the signal is `successes/attempts`, precision `counted`, with `partial` flagged when the label is not `yes`.
- Given attempts below `signals.minAttemptsForSignal`, then no success signal is produced and the session becomes a skip with its reason chips (ENG-020a, ENG-020c).
- Given a management-count session, then the framework's `scoreMap` produces the signal; given an interval band, the band value is used with precision `banded`.
- Given `noteSignals` missing, then processing succeeds with no signals (ENG-023).

Refs: ENG-020..024, D-033, D-062.

## S-02-05 Core progression rules (M)

As the engine I want advance, maintain, and simplify over the recent window so that tomorrow differs for Puppy A and Puppy B.

- Given a recent window per ENG §6.1 and tier thresholds from config, then `advance` requires window size ≥ `minSessions`, success ≥ threshold, and no gate; `simplify` requires the last `simplifySessions` below `simplifyBelow`; otherwise `maintain` (ENG-041, ENG-042, ENG-044). Confidence gating is added in Epic 05; until then `advanceConfidence` is treated as satisfied and the trace says so.
- Given an advance from the final stage, then status becomes `active_maintenance` (ENG-043).
- Given an advance into a stage with a different `environmentClass`, then D's start at that stage's baseline (PM-012).
- Given each decision, then the reason object carries rule id, inputs, and stage from/to.

Refs: ENG-040..044, PM-020..025.

## S-02-06 Simple priority and selection (M)

As the engine I want a first priority ranking (safety, user goal, weakness, decay) and slot selection so that the agenda picks the right skills; window and overload terms are added in Epic 05 and read as zero until then.

- Given active and deferred skills, then each gets a priority with per-term contributions in the trace (ENG-060).
- Given the tier's advancing cap, then at most that many advancing skills are selected, in priority order (ENG-070); routine tracks are always included (ENG-072).
- Given a free slot and a deferred skill, then at most one activates per day with reason `activated_slot_freed` (ENG-073).

Refs: ENG-060, ENG-070..073, PE-001..005.

## S-02-07 Exercise selection and agenda assembly (M)

As the engine I want deterministic exercise rotation and a day assembled into sessions under capacity so that the owner gets a concrete, bounded agenda.

- Given a stage's exercises and owner equipment, then the candidate set is filtered and falls back to `fallbackExerciseId` (ENG-080); rotation and ping-pong indexes derive from counted sessions (ENG-081, ENG-082).
- Given `owner.sessionsPerDay`, `minutesPerDay`, and config limits, then sessions are assembled in the order of ENG-091 with one skill per session by default and the routine strip separate (ENG-090, ENG-092).
- Given a three-day horizon, then days 2–3 are produced as `projected` (ENG-094).
- Given started or completed items in today's existing agenda, then they are preserved unchanged on regeneration (ENG-093).

Refs: ENG-080..083, ENG-090..095, PM-040..049.

## S-02-08 Reason objects and trace (S)

As the coaching layer I want every item and decision to carry a complete reason object so that text can be generated without re-deciding.

- Given any `EngineOutput`, then every agenda item and decision has a reason object matching ENG §10 and `reasonSchemaVersion = 1`.
- Given the trace, then rule ids fire in the documented order and the priority ranking with terms is present.

Refs: ENG-004, ENG-100, ENG-101, D-022.

## S-02-09 Fixtures: Puppy A and Puppy B (M)

As the maintainer I want fixture dogs and expected outputs so that the progression methodology's worked example is executable.

- Given fixture state for Puppy A (recall well above the advance threshold over the window) and Puppy B (well below it), when the engine runs, then A's reason is advance (ENG-042) and B's is simplify (ENG-041), and tomorrow's agendas match `progression-methodology.md` §8 in skills, stage, and D changes.
- Given the fixtures directory, then it documents how to add a scenario (state, config overrides, expected output, snapshot) in a README.
- Given `pnpm core:coverage`, then the script exists in this story: it parses rule ids from `packages/core/docs/*.md`, compares them with `// @rule` tags, and reads `packages/core/expected-uncovered.json`, which this story seeds with every id not yet covered so the gate is green from day one and only shrinks (TEST-001).

Refs: PM §8, NFR-004, ARC-011, TEST-001.

## S-02-10 Content import command (M)

As the curriculum owner I want `pnpm core:import <file>` to validate a framework JSON from `content/frameworks/` and create a draft `framework_versions` row so that the curriculum reaches the database without entering git.

- Given a valid file, when imported against local or staging Supabase with the service role, then a draft version with `version = latest + 1` exists and the command prints the version id.
- Given an invalid file, then the command exits non-zero listing FS- violations and writes nothing.
- Given the repo, then `content/*` remains gitignored and the command refuses paths outside `content/frameworks/` unless `--allow-any-path` is passed (test fixtures use it).

Refs: D-058, ARC-008, DM §7, FS-011.

## S-02-11 Demo checkpoint (S)

- Given `pnpm --filter @biscuit/core test`, then the report shows Puppy A advancing and Puppy B simplifying with their reason objects printed.
- Given one framework JSON placed in `content/frameworks/` by Kit (or the synthetic fixture with `--allow-any-path`), when imported to staging, then it appears as a draft in the database and nothing new appears in git status.
