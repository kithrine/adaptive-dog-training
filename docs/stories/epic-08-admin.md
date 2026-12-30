# Epic 08 — Admin

Goal: Kit can author, validate, preview, diff, and publish framework versions and engine config without a deploy, and rebuild a dog's progress. Exit: publish framework v2 for one skill while a locked dog is unaffected.

References: `../architecture/api-spec.md` §9, `../ux/wireframe-spec.md` §17, private `framework-schema.md` §2–4, `engine-config.md` §1, §4.

## S-08-01 Admin gate (S)

- Given `/admin`, then only users in `admin_users` with the `app_admin` claim can load it; others get 404; admin accounts use OAuth with 2FA (SEC-003).
- Given admin API routes, then the same check runs on every request (API-004).

Refs: SEC-003, API-004, DM-012.

## S-08-02 Frameworks list and editor (M)

- Given the list, then each skill shows its published version and drafts; "New draft from published" copies the body with `version = latest + 1` (FS-011, FS-020).
- Given the editor, then a schema-aware JSON editor shows inline FS- errors as you type and Save draft persists (D-043).

Refs: FR-130, FS-011, FS-020, D-043.

## S-08-03 Validation and preview (M)

- Given Validate, then the full FS-001..013 result lists rule, path, message; given Preview, then stage cards (D targets, advance criteria) and exercise cards (seven parts with placeholders resolved for a sample dog) render from template substitution without AI.

Refs: FS-001..014, API `validate`, `preview`.

## S-08-04 Diff and publish (M)

- Given Diff, then the draft is compared with the published version with renamed ids highlighted (FS-022).
- Given Publish, when validation passes, then the draft becomes `published`, the previous becomes `retired`, and no `skill_progress` row changes (FS-021, ENG-014); when validation fails, nothing changes and the FS- ids are shown (FS-014).

Refs: FS-014, FS-020..024, ENG-014, D-024.

## S-08-05 Config editor (S)

- Given the config page, then the published config is editable as a draft with CFG- validation and explicit Publish; the engine uses the new version on the next run and records it (CFG-001..003, FR-131).

Refs: CFG-001..019, FR-131.

## S-08-06 Dog rebuild page (S)

- Given an admin dogs page, then "Rebuild progress" runs `rebuild_progress(dogId)` and shows a before/after diff of `skill_progress` (DM-020).

Refs: DM-020, ARC-012.

## S-08-07 Demo checkpoint (S)

- Given staging, when Kit creates a draft of recall with one distance changed, validates, previews, diffs, and publishes, then a dog locked to v1 generates the same agenda as before, and a newly onboarded dog locks to v2.
