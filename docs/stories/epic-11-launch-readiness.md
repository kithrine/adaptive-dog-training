# Epic 11 — Launch Readiness

Goal: observability, analytics, security verification, performance budgets, legal and marketing pages, and a launch-gate review. Exit: every gate green or explicitly waived in the decision log.

References: `../ops/observability.md`, `../ops/testing-strategy.md`, `../architecture/security-and-privacy.md` §7, `../planning/roadmap.md` launch gates.

## S-11-01 Observability (M)

- Given Sentry and structured logs with a correlation id per request, then every agenda generation, adaptation, and AI call is logged with its reason object and config version (NFR-010); alerts exist for error rate, AI fallback rate, mirror failures, cron failures, and the global AI spend ceiling (AI-053).

Refs: NFR-010, AI-053, `../ops/observability.md`.

## S-11-02 Analytics (S)

- Given PostHog, then the events in `ux-spec.md` §6 and `freemium-model.md` §6 fire with ids only; a funnel from onboarding start to first feedback exists.

Refs: UX §6, FM §6, SEC-045.

## S-11-03 Security checklist and RLS tests (M)

- Given the checklist in `security-and-privacy.md` §7, then each item is verified in staging with evidence linked in the PR: RLS tests, webhook signature and replay tests, secret scan, CSP, admin 2FA, deletion end to end, banned-term and refusal fallback tests.

Refs: SEC-001..045.

## S-11-04 Performance budgets (S)

- Given Lighthouse on a mid-range phone profile, then Today renders within 2 s p75 and regeneration within 5 s p95 in staging under seeded load; bundle budgets are enforced in CI (NFR-002, NFR-003).

Refs: NFR-002, NFR-003.

## S-11-05 Legal and marketing pages (M)

- Given `(marketing)` routes, then landing, pricing, privacy policy, and terms exist in the product voice with the disclaimers from SAF §6; the privacy policy discloses AI processing of notes (SEC-044); the landing headline follows the brief's promise ("Tell us about your dog and we'll build your first week of training in under 5 minutes").

Refs: SEC-044, SAF-050, `../planning/project-brief.md` §2.

## S-11-06 Launch gates review (S)

- Given the gates (trainer review of frameworks, US trademark search on Biscuit, safety persona tests, engine fixture suite, 30-second feedback measurement, security checklist), then each is green with evidence or waived with a decision-log entry signed by Kit; the review is the final demo checkpoint.

Refs: `../planning/roadmap.md` Phase 1 gates, D-029, D-030.
