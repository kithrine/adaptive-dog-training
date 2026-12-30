# Epic 06 — AI Layer

Goal: the four AI jobs behind one contract with structured output, post-checks, budgets, streaming coaching, pre-rendered exercises, note interpretation with safety routing, deterministic fallbacks, and a golden eval. Exit: coaching streams on a phone; a fault-injection demo shows every fallback.

References (private): `../../packages/core/docs/ai-orchestration.md`, `../../packages/core/docs/engine-config.md` §6; public `../architecture/tech-stack.md`, `../ux/content-and-tone.md`.

## S-06-01 runAiJob contract (M)

- Given `runAiJob(job, payload, opts)`, then it resolves the model from `ai.models[job]` via the AI Gateway, uses structured output with the job's Zod schema, effort low, `max_tokens` and timeout from `ai.limits[job]`, one retry on transient errors, and returns `{ result, source, callId }` (AI-010..013).
- Given a refusal, schema failure, post-check failure, timeout, or exhausted budget, then the result comes from the job's fallback with `status = fallback` and the cause recorded (AI-013).
- Given lint, then any direct AI SDK import outside `packages/core/src/ai/run-job.ts` fails (TS-004).

Refs: AI-001..006, AI-010..015, TS-004.

## S-06-02 Prompt layering and caching (S)

- Given a prompt, then L1 (global role, guardrails, output contract) and L2 (framework guidance for the skill version) are static and precede the volatile payload with cache breakpoints (AI-014, AI-040, AI-041).
- Given `ai_calls`, then `cache_read_input_tokens` is recorded and a hit rate below `ai.cacheHitAlertBelow` over a day raises an alert (AI-042).
- Given prompt files `packages/core/src/ai/prompts/<job>/v1.md`, then `ai.promptVersions` selects them and `ai_calls.prompt_version` records them (AI-015).

Refs: AI-014, AI-015, AI-040..042.

## S-06-03 Exercise rendering job (M)

- Given today's agenda generation, then each item's exercise is rendered by the fast model and cached on `agenda_items.rendered` keyed by prompt version, template id, params hash, and dog name (D-045); projected days render only on preview (AI-023).
- Given a rendered output, then AI-030 passes: same counts of steps, setup items, mistakes, troubleshooting; every parameter value with unit appears verbatim; no banned terms; otherwise the template substitution is used.
- Given the property test, then every exercise of every published framework renders for a sample dog and passes AI-030 (AI-071).

Refs: FR-062, FR-063, AI-030, AI-071, D-045.

## S-06-04 Coaching job, streaming (L)

- Given a persisted reason object after `submitFeedback`, then `GET /api/coaching/{itemId}` streams the structured coaching object (acknowledge, observe, next, optional follow-up) from the strong model, with first token under 1.5 s p75, and the UI renders parts as they complete (AI-020..022, UX-024, D-046).
- Given the output, then AI-031 passes: the echoed action matches the reason object; the follow-up carries the engine's trigger id; no banned terms; no numeric confidence.
- Given AI unavailability or budget exhaustion, then the template card from `content-and-tone.md` §3 renders instantly with no visual difference except no streaming (FR-082).
- Given the day note on Today, then it is produced by the same job's "day note" variant at nightly generation and cached on the agenda, with the §4 template as fallback.

Refs: FR-080..082, AI-020..022, AI-031, D-046.

## S-06-05 Note interpretation job (M)

- Given a Tier 2 note or Tier 3 free text, then the fast model returns `noteSignals` per ENG-023 with confidences within `ai.limits.noteInterpretation.timeoutMs` before the engine run; on timeout the engine runs without signals and the result is stored late (AI-021).
- Given text describing biting, aggression, guarding with growling or snapping, self-injury when alone, or severe fear, then `safety` is set and the escalation routing replaces coaching (AI-032, AI-061, SAF-020, SAF-021).
- Given reason chips, then they map to signals deterministically without a call (ENG-020c) and the free text is interpreted additionally.

Refs: FR-074, ENG-023, AI-032, AI-061, SAF-020..022.

## S-06-06 Questionnaire follow-up job (S)

- Given a branch flagged ambiguous, then the strong model returns one question with 2–5 chip options mapped to known fields (AI-033); on failure the static clarifying question from Epic 03 is used.
- Given a branch, then at most two follow-ups are asked (FR-033).

Refs: FR-033, AI-033.

## S-06-07 Budgets and ai_calls (M)

- Given every call, then an `ai_calls` row records purpose, model, prompt version, tokens, cost, latency, status (AI-006).
- Given `ai.budgets[tier]`, then per-job counts and USD per local day are enforced; exceeding degrades in the order of AI-051 and never blocks the user (AI-050, NFR-005).
- Given `ai.globalDailyUsd`, then exceeding switches all jobs to fallback and pages the operator (AI-053).

Refs: AI-006, AI-050..053, NFR-005, D-047.

## S-06-08 Fallbacks and fault injection (M)

- Given a test harness that injects timeout, refusal, malformed output, post-check failure, and budget exhaustion for each job, then each produces the fallback path with `status = fallback` and no user-visible error (AI-072, AI-002).
- Given the preview environment, then a hidden admin switch forces fallback mode for demos.

Refs: AI-002, AI-013, AI-072.

## S-06-09 Golden eval (M)

- Given ≥ 50 cases of (reason object, feedback, guidance) with expected properties, then an eval script runs them against the coaching job and reports pass rate per property; CI runs it on prompt-version changes (AI-070).
- Given banned-term and tone checks (no emoji, no exclamation marks, CT-002), then they are part of the eval.

Refs: AI-070, CT-001..007.

## S-06-10 Demo checkpoint (S)

- Given the preview URL on a phone, when Kit submits feedback on two sessions, then coaching streams in within two seconds and reads in the product voice; when Kit flips the fallback switch and submits a third, then the template card appears instantly; when Kit types "he growled and snapped at my son" in a note, then the Tier A escalation screen appears instead of coaching.
