# Epic 12 — Curriculum v1 (Research Workstream)

Goal: replace the founder's v0 drafts with research-backed v1 frameworks for every MVP skill, reviewed by a credentialed positive-reinforcement trainer, imported and published. Runs in parallel from Epic 02. All outputs live in `content/` and the database; nothing from this epic enters git except these story definitions (D-030, D-058).

References: `../planning/roadmap.md` (curriculum workstream), private `framework-schema.md`, `progression-methodology.md`, `priority-engine.md`, `frameworks/*.md` (scope briefs).

## S-12-01 Research protocol (M)

- Given `content/research/README.md`, then it defines for every skill: source tiers (peer-reviewed canine learning and behavior research; textbooks and protocols from credentialed trainers and veterinary behaviorists; reputable organizations), what to extract (stages with D targets and criteria, age and biology gates, common problems and responses, owner-execution checks, contraindications), citation format, and how a claim becomes a framework field with a traceable source.
- Given the protocol, then it names what is out of scope (aversive methods, excluded concerns) and how conflicting sources are resolved (prefer evidence, then convergence among credentialed practitioners; record the disagreement).

Refs: D-008, D-030, D-058.

## S-12-02 to S-12-11 Per-skill research and v1 framework (L each)

One story per skill: recall, potty training, leash walking, sit/down/stay, jumping, barking, home-alone confidence, trick training, puppy foundations (as a group of component skills, D-035), socialization.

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

- Given reviewed v1 files, when imported (S-02-10) and published via admin (Epic 08), then new dogs lock to v1 and existing test dogs remain on their versions (FS-021).
- Given the synthetic fixtures, then any new schema fields used by v1 (e.g., additional distraction kinds) are mirrored in the synthetic fixtures so engine tests exercise them without the curriculum.
- Given the mirror workflow, then a dry run confirms nothing from `content/` is in the public repo.

Refs: FS-021, D-058, ARC-007, ARC-008.

---
**Why**: Kit asked for a "super deep, intense" research pass and for the curriculum never to be visible through GitHub. This epic is where that happens: the protocol story makes the research reproducible, the per-skill stories tie every number in a framework to a source, the review story is the launch gate, and the last story proves the curriculum reached the database without touching git.
