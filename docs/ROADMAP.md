# Gemini phase prompts

Use the standing instructions in GEMINI.md with one phase below. Each prompt includes its acceptance and test requirements. Inspect prerequisites before starting, preserve passing gates and report any blocker without silently skipping work.

## Phase 0 · Architecture

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 0. Verify current evidence first. Compare product, decisions, contracts and repository permissions. Record licence choices, open risks and remote state.
>
> **Testing** — Trace every owner decision to a workflow step and verify both root checks.
>
> **Acceptance** — No ambiguous scope is presented as approved. No application changes.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 1 · Foundation

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 1. Verify current evidence first. Create a pnpm TypeScript workspace with web, API, worker, shared config, Compose PostgreSQL, example env and health checks. Add locked installs, lint, typecheck, unit and build CI.
>
> **Testing** — Boot clean and restart with persistent data. Exercise unavailable DB and missing configuration.
>
> **Acceptance** — One documented local startup, green builds and no secrets in images.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 2 · Template specification

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 2. Verify current evidence first. Implement versioned strict JSON Schema, typed slots, HTML/CSS parser allowlists and offline validator CLI. Publish synthetic fixtures and local preview instructions.
>
> **Testing** — Cover unknown keys, missing assets, duplicate IDs, unsafe markup, traversal, oversize media and multilingual data.
>
> **Acceptance** — Invalid designs fail with actionable paths. Valid fixtures work without application changes.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 3 · Rendering proof

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 3. Verify current evidence first. Compile the fixtures once, isolate Chromium, pin fonts and create deterministic site, PNG and PDF paths. Set resource budgets and timeouts.
>
> **Testing** — Compare fixed-clock screenshots, image pixels, PDF page count and embedded glyphs. Check denied network access and cleanup after timeout.
>
> **Acceptance** — All three outputs match corresponding approved fixtures without clipping or visible download credits.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 4 · Database

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 4. Verify current evidence first. Build Drizzle migrations and constraints from CONTRACTS. Add encryption boundaries, job lifecycle, indexes and retention queries.
>
> **Testing** — Migrate from empty and prior snapshot. Exercise duplicates, rollback, concurrent edits, orphan prevention and restoration.
>
> **Acceptance** — Pinned versions survive updates and duplicate requests create one logical job.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 5 · Catalogue

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 5. Verify current evidence first. Implement read APIs and transactional import of local release fixtures with cursor pagination and filters. Document OpenAPI examples.
>
> **Testing** — Test stale cursors, unknown slugs, duplicate releases, digest failure and version rollback.
>
> **Acceptance** — Only approved active designs appear. Previous catalogue survives failed import.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 6 · Discovery

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 6. Verify current evidence first. Implement responsive gallery, categories, detail pages and sandboxed demo with creator links and format badges.
>
> **Testing** — Exercise narrow phones, desktop, keyboard, reduced motion, empty results and inaccessible demos.
>
> **Acceptance** — Guest can select a design from a live example without logging in.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 7 · Forms

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 7. Verify current evidence first. Generate accessible controls from the schema with localised labels, upload validation, repeaters, time zones and matching server validation.
>
> **Testing** — Test synthetic wedding and Holi forms, missing values, invalid dates, oversized photos and regional input methods.
>
> **Acceptance** — Only declared questions appear. New schema-compliant fields need no page edits.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 8 · Personalisation

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 8. Verify current evidence first. Bind typed answers into isolated preview, preserve inputs on corrections and add overflow feedback. Keep previews private.
>
> **Testing** — Test special characters, long names, script shaping, photo replacement and frame isolation.
>
> **Acceptance** — Preview and exported layout agree for each supported format. No implicit publication.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 9 · Downloads

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 9. Verify current evidence first. Add transactional queue, bounded worker retries, export links, quota handling and expiry cleanup.
>
> **Testing** — Exercise duplicate clicks, worker crash, expired links, cross-guest access and temporary file cleanup.
>
> **Acceptance** — One authorised result per request. No visible credit on images or PDFs. No active site files lost.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 10 · Publishing

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 10. Verify current evidence first. Add explicit website publication, separate management origin, revision checks, editing, free renewal, expiry, unpublish and deletion.
>
> **Testing** — Simulate day 89 and 90, concurrent renewal and purge, revoked links, stale edits and recipient-only access.
>
> **Acceptance** — Public link never grants control. Sites show credits and retain pinned versions.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 11 · GitHub releases

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 11. Verify current evidence first. Integrate pinned validator on fork PRs and a separate protected-main rebuild. Verify authors and rights, publish bundles and synchronise the registry. Replace bootstrap template block only with stronger coverage.
>
> **Testing** — Use a disposable release destination to test untrusted PR permissions, failed bundle, replay and rollback.
>
> **Acceptance** — Reviewed template appears without platform deployment. Failure preserves prior version.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 12 · Attribution

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 12. Verify current evidence first. Build contributor pages using verified numeric GitHub IDs, coauthors, source links and licence notices.
>
> **Testing** — Test login rename, multiple creators, inactive account and credit surfaces across all outputs.
>
> **Acceptance** — Original designers remain visible on platform and websites. Downloads remain clean.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 13 · Internationalisation

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 13. Verify current evidence first. Expand script coverage, accessible labels, localised dates, font subsets and fallbacks. Keep earlier regional tests mandatory.
>
> **Testing** — Compare Gujarati, Hindi and English across web, PNG and PDF including mixed-script wrapping.
>
> **Acceptance** — No missing glyphs or broken input flows in supported locales.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 14 · Security

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 14. Verify current evidence first. Review trust boundaries, consent, abuse handling, CSP, CSRF, rate limits, redaction and deletion. Add dependency and container checks.
>
> **Testing** — Run defensive regression fixtures for ownership, isolated workers, malformed media and sensitive logs.
>
> **Acceptance** — Document findings and remediation. No unresolved critical privacy or access issue.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 15 · Performance and SEO

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 15. Verify current evidence first. Set measured budgets on target hardware, cache public assets, create catalogue metadata and sitemap, enforce noindex on invitations.
>
> **Testing** — Load test synthetic requests in staging and inspect sitemap, queues, memory and p95 latency.
>
> **Acceptance** — Publish measurements and limits. Private content absent from discovery and shared caches.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 16 · Deployment

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 16. Verify current evidence first. Prepare production Compose, TLS proxy, health checks, backups, alerting, migration and rollback runbooks. Rehearse on staging only.
>
> **Testing** — Restore to clean environment, rotate test secrets, simulate worker loss and roll back a release.
>
> **Acceptance** — Documented recovery evidence and capacity report. Live deployment requires separate instruction.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.

## Phase 17 · Launch

> Gemini, read GEMINI.md, docs/PROGRESS.md and the contracts. Work only on phase 17. Verify current evidence first. Prepare contributor quickstart, licensed example collection, support and takedown process, release notes and readiness report.
>
> **Testing** — Walk a new contributor through a fork PR and a guest through all outputs on mobile and desktop.
>
> **Acceptance** — Every advertised format verified. Report remaining gaps and hold launch if gates fail.
>
> Update tests, affected docs and the progress entry. Summarise evidence, changed paths, rollback and PASS/PARTIAL/FAIL. Stop before the next phase.
