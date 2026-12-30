# Epic 09 — Billing and Freemium

Goal: trial, free tier, premium, Stripe checkout and portal, webhooks, paywall moments, and funnel events, with entitlement derived in one place. Exit: trial end on a seeded account, paywall, test-mode checkout, unlock.

References: `../product/freemium-model.md`, `../architecture/api-spec.md` §6, `../architecture/tech-stack.md`, `../ux/wireframe-spec.md` §12–13, `../ux/content-and-tone.md` §7.

## S-09-01 Stripe setup and entitlement (M)

- Given Stripe products and prices (monthly $9.99, annual $59.99) with Stripe Tax enabled, then price ids live in env (TS §3, D-053).
- Given `getEntitlement(profile, subscription, now)`, then it returns trial, premium, free, or past_due per FM §1 and is the only place these rules exist (FM-001); the engine reads it as `state.entitlement`.

Refs: FM-001, FM §4, D-048, D-053, TS-003.

## S-09-02 Checkout and portal (M)

- Given Start premium, then a Checkout Session (subscription mode, Stripe Tax, success and cancel URLs from `APP_URL`) opens; given Manage, the Customer Portal opens (API §6).
- Given return from checkout, then the Subscription screen shows the pending or active state within a few seconds of the webhook.

Refs: FR-111, API §6.

## S-09-03 Webhooks (M)

- Given `POST /api/webhooks/stripe`, then the signature is verified, events are idempotent by id, and `checkout.session.completed`, `customer.subscription.*`, and `invoice.payment_failed` upsert `subscriptions`; unknown events return 200 (SEC-011).
- Given a replayed event, then nothing changes.

Refs: SEC-011, API §6.

## S-09-04 Trial and grace (S)

- Given account creation, then `trial_ends_at = now + entitlement.trialDays`; given trial end without a subscription, the entitlement is free; given a re-created account within 90 days (trial_ledger), no new trial (FM-002, FM-003).
- Given `past_due`, then premium continues for `graceDays` with an "Update payment" banner, then free.

Refs: FM-001..003, FM §1.

## S-09-05 Paywall and locked items (M)

- Given the free tier, then Today shows the top item unlocked and the rest locked (ENG-096, FM §3), projected days hidden, and AI coaching limited by `ai.budgets.free` with template coaching beyond (D-047, D-052).
- Given the paywall moments (trial days 10–14 once per day, trial end, locked tap, second coaching of the day, settings), then the paywall renders per wireframe §12 with annual preselected, never blocks feedback or progress (FM-020..022).

Refs: FR-110, FM-010..012, FM-020..022, UX-025.

## S-09-06 Funnel events (S)

- Given the events in FM §6, then each fires with user and dog ids only, and a dashboard query computes trial → premium conversion within 30 days of trial end.

Refs: FM §6, SEC-045.

## S-09-07 Demo checkpoint (S)

- Given a seeded account with `trial_ends_at` in the past, when Kit opens Today on a phone, taps a locked item, completes test-mode checkout with a Stripe test card, returns, and sees everything unlock, then the flow completes in under five minutes and `subscriptions` shows active.
