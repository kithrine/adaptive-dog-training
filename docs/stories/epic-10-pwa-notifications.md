# Epic 10 — PWA, Offline, Notifications

Goal: installable app, offline Today and exercise with a feedback queue, install prompt after first coaching, web push reminders, and the weekly summary. Exit: install on iPhone and Android, train in airplane mode, receive a reminder.

References: `../architecture/architecture.md` §5, `../architecture/tech-stack.md`, `../ux/user-flows.md` UF-11, `../ux/wireframe-spec.md` §14, `../ux/content-and-tone.md` §9.

## S-10-01 Manifest and service worker (M)

- Given `manifest.webmanifest` (name, icons, theme colors from tokens, display standalone) and a Serwist service worker, then the app passes Lighthouse PWA installability on Android and shows the iOS "Add to Home Screen" path (D-051).
- Given a deploy, then the service worker updates without breaking an open session (skip-waiting with a reload prompt).

Refs: NFR-001, ARC-020, D-026, D-051.

## S-10-02 Offline Today and exercise (M)

- Given today's agenda loaded once, when the device goes offline, then Today and every exercise screen render from cache with an offline badge (ARC-020, UX-029).

Refs: NFR-001, ARC-020, UX-029.

## S-10-03 Feedback queue (M)

- Given offline Done, then the submission is queued in IndexedDB with its idempotency key, the sheet closes with the offline toast, and on reconnect the queue replays in order; coaching for replayed items appears on Today (ARC-021, API-002).
- Given a replay conflict (item already completed), then the duplicate is dropped silently.

Refs: ARC-021, API-002, UX-029.

## S-10-04 Install prompt (S)

- Given the first completed session's coaching card, then the install card appears once (browser prompt on supported platforms; iOS two-step instructions), followed by the reminder opt-in; declined → again after the seventh session, then never (D-068, UX-032).

Refs: FR-142, UX-032, D-068.

## S-10-05 Web push and reminders cron (M)

- Given opt-in with a time, then the PushSubscription is stored; the 15-minute cron sends "{dog}'s session is ready…" to users whose time falls in the window and who have no completed item today; 410 responses remove the subscription (ARC 3.5, SEC-014).

Refs: FR-140, ARC 3.5, SEC-014.

## S-10-06 Weekly summary (S)

- Given opt-in, then a weekly email (Resend) with sessions completed, stages advanced, and one coaching highlight is sent per `content-and-tone.md` §9 (FR-141).

Refs: FR-141.

## S-10-07 Demo checkpoint (S)

- Given an iPhone and an Android phone, when Kit installs from the preview URL, turns on airplane mode, runs an exercise, submits feedback, reconnects, and sees the coaching card, and later receives the reminder at the chosen time, then the walkthrough completes on both devices.
