# Epic 12 — Curriculum v1 (Research Workstream)

Goal: replace the founder's v0 drafts with research-backed v1 frameworks for every MVP skill, reviewed by a credentialed positive-reinforcement trainer, imported and published, and build the evidence base the engine and the safety flow rest on. Runs before Epic 01 and to completion (D-083): implementation starts with S-01-01 after Kit reviews the research outputs; only S-12-13 (publish) waits for the import command (S-02-10) and the admin editor (Epic 08). The research scope includes advanced behavior as knowledge and unpublished supervised-track drafts (D-084); the product scope and the D-004 exclusions are unchanged. All outputs live in `content/` and the database; nothing from this epic enters git except these story definitions (D-030, D-058).

References: `../planning/roadmap.md` (curriculum workstream), `../product/safety-escalation.md` (screening and referral), private `framework-schema.md`, `progression-methodology.md`, `priority-engine.md`, `engine-config.md`, `frameworks/*.md` (scope briefs).

## S-12-00 Curriculum map and skill inventory (M)

- Given the four source families (credentialed puppy and adult-dog curricula, veterinary behavior texts, owner-complaint and shelter-surrender literature, advanced skill and sport foundations), then `content/research/curriculum-map.md` is a cited inventory of what each covers: skills and behaviors, the life stage each targets, prerequisites, and the measurement each uses, with a source for every entry.
- Given the inventory, then every candidate skill or behavior carries exactly one tag: MVP core (D-003), MVP candidate, Phase 2, or supervised only (D-004), with a one-line reason; candidates no source covers are listed as gaps.
- Given a tag that would change the MVP scope, then it is put to Kit as a recommendation with options; Kit decides, and each accepted change is a new decision-log row. The per-skill story list (S-12-02 onward) is finalised from the accepted inventory.

Refs: D-002, D-003, D-004, D-058, D-083.

## S-12-01 Research protocol (M)

- Given `content/research/README.md`, then it defines for every skill: source tiers (peer-reviewed canine learning and behavior research; textbooks and protocols from credentialed trainers and veterinary behaviorists; reputable organizations), what to extract (stages with D targets and criteria, age and biology gates, common problems and responses, owner-execution checks, contraindications), citation format, and how a claim becomes a framework field with a traceable source.
- Given the protocol, then it names what is out of scope (aversive methods, excluded concerns) and how conflicting sources are resolved (prefer evidence, then convergence among credentialed practitioners; record the disagreement).

Refs: D-008, D-030, D-058.

## S-12-02 to S-12-11 Per-skill research and v1 framework (L each)

One story per skill: recall, potty training, leash walking, sit/down/stay, jumping, barking, home-alone confidence, trick training, puppy foundations (as a group of component skills, D-035), socialization.

The list and its count are finalised after S-12-00 (D-083): the ten skills named here are the D-003 scope at the time of writing; a skill added or removed by a decision-log row takes the next free story id rather than renumbering these.

- Given the protocol, then `content/research/<skill>.md` contains the cited synthesis, stage rationale, thresholds with sources, biology gates with sources, and open questions.
- Given the synthesis, then `content/frameworks/<skill>.v1.json` validates against the framework schema (FS-001..013), has non-empty `sources`, and every exercise has the seven parts written for a first-time owner at grade 6–8.
- Given the v0 draft, then a short diff note explains what changed and why.
- Given the priority engine, then `metadata.safetyWeight`, `windowSensitivity`, and `minimumAgeWeeks` are set with a cited rationale; for socialization, the window curve breakpoints are proposed with sources for `engine-config` review.

Refs: FS-001..013, PM-, PE-, D-030.

## S-12-12 Trainer review (M)

- Given a credentialed positive-reinforcement trainer (e.g., CCPDT or IAABC certified), then each v1 framework is reviewed; comments and resolutions are recorded in `content/research/<skill>.md` under "Review"; unresolved disagreements become decision-log entries without revealing framework content.
- Given sign-off, then the launch gate in `roadmap.md` is marked met.

Refs: D-030, roadmap launch gates.

## S-12-13 Publish v1 and fixture parity (M)

Depends on: S-12-12, S-02-10 (import command), S-08-04 (diff and publish). The one Epic 12 story that runs after implementation starts (D-083).

- Given reviewed v1 files, when imported (S-02-10) and published via admin (Epic 08), then new dogs lock to v1 and existing test dogs remain on their versions (FS-021).
- Given the synthetic fixtures, then any new schema fields used by v1 (e.g., additional distraction kinds) are mirrored in the synthetic fixtures so engine tests exercise them without the curriculum.
- Given the mirror workflow, then a dry run confirms nothing from `content/` is in the public repo.

Refs: FS-021, D-058, ARC-007, ARC-008.

## S-12-14 Advanced behavior research (L)

Depends on: S-12-01. Runs before S-01-01 (D-083), independently of S-12-12 and S-12-13.

- Given the protocol (its source tiers and citation format apply to these topics as to skills), then `content/research/advanced/<topic>.md` exists for each of: reactivity, aggression by function (with bite-risk assessment), separation-related problems, fear and phobias, compulsive behavior, behavior-modification methods and their evidence, and referral criteria; each is a cited synthesis with definitions and differentials, assessment and risk factors, the evidence for each method, what belongs only with a professional, and open questions.
- Given the syntheses, then a proposed screening and referral taxonomy (concern definitions, severity tiers, screening questions, referral criteria, and which professional each case goes to) is written in generic wording as a proposal for `../product/safety-escalation.md`; Kit approves before that document changes, and the change ships as its own docs PR with a decision-log row.
- Given the syntheses, then supervised-track framework drafts live in `content/frameworks/advanced/`, marked unpublished; they are not imported or published in MVP, and nothing from them enters git.
- Given D-004 and D-008, then nothing in this story changes the excluded concerns or the positive-reinforcement-first philosophy; evidence that argues with either is recorded as an open question for Kit, not as a change.

Refs: D-004, D-008, D-054, D-055, D-084, SAF-001..023.

## S-12-15 Engine grounding (M)

Depends on: S-12-02 to S-12-11 and S-12-14. Runs before S-01-01 (D-083).

- Given the per-skill and advanced syntheses, then `content/research/engine-grounding.md` validates the progression defaults, the priority defaults, and the age windows in the private engine documents against the evidence, skill by skill and across skills, with a source for every confirmation and every disagreement.
- Given a disagreement that calls for a config default or a schema change, then a decision-log row names the key or field and the reason in words, without values; the values change in the private documents and, once it exists, the config, never in the row.
- Given a question the evidence does not settle, then it is listed with the fixture, metric, or cohort signal that would settle it later.

Refs: D-017, D-030, D-083, CFG-001, PM-, PE-, FS-.

---
**Why**: Kit asked for a "super deep, intense" research pass and for the curriculum never to be visible through GitHub. This epic is where that happens: the protocol story makes the research reproducible, the per-skill stories tie every number in a framework to a source, the review story is the launch gate, and the publish story proves the curriculum reached the database without touching git. The inventory story (S-12-00) settles what is researched before anything is; the advanced research (S-12-14) gives the screening and referral flow an evidence base without widening the product; the engine grounding (S-12-15) checks the engine's defaults against the same evidence before any code depends on them, which is why the epic runs first (D-083).
