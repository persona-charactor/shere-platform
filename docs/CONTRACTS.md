# Proposed storage and HTTP contract

UUID primary keys unless composite, UTC timestamps, unique constraints in the database. Validate schemas on server and client. Never use a public slug as write authority.

| Relation | Key fields and constraints |
|---|---|
|contributors|github_id unique, login, verified_at. Derive links from GitHub identity|
|categories, templates|unique slug each, templates.category_id FK, current_version_id FK scoped to same template, state|
|template_versions|template_id FK, semver, schema_version, manifest JSONB, digest, commit_sha, release_id FK. Unique template_id + semver, immutable|
|template_contributors, template_assets|version_id FK + contributor_id FK or asset path as composite key, role or digest, rights reference|
|template_releases, publication_events|unique source SHA, artifact digest, status, published_at and append-only transition history|
|guest_sessions, uploads|session token digest and expiry, uploads.owner_id FK, object_key unique, media_type, bytes, expiry|
|generations, generation_inputs|owner_id, version_id FK, format, state, idempotency_key unique per owner, request digest. Encrypted inputs keyed by generation_id FK|
|render_jobs, generated_files|generation_id FK, attempt, lease, status, unique logical job, unique object key, checksum, expiry|
|published_sites|public_id unique, management_digest unique, generation_id FK, revision, state, expires_at|
|audit_logs|event, opaque reference, time, result. Exclude content and secrets|

Create generation and enqueue transactionally or via outbox. Enforce queued → running → succeeded or failed, bounded retries and atomic completion. Replayed key with different payload returns 409. Preserve published versions. On edit stage a replacement, compare revision and switch atomically. Delete unreferenced uploads and temporary outputs. Expired sites stop serving immediately. Recheck references and renewal under lock before purging.

## HTTP under /api/v1

- GET /categories, /templates?category=&language=&format=&cursor=, /templates/{slug}, /templates/{slug}/fields, /templates/{slug}/demo and /contributors/{login}. Return stable version and formats. Cache only public metadata.
- POST /uploads accepts multipart images. Check signatures, dimensions and decoded limits, re-encode and strip metadata. Return opaque upload ID. POST /previews accepts versionId, format, values and uploadIds for isolated fallback. Prefer local previews.
- POST /generations with same body plus Idempotency-Key returns 202 with id and status URL. GET /generations/{id}, GET /generations/{id}/files and DELETE /generations/{id} require owner session. Return short-lived links only. Do not delete assets in use.
- POST /sites accepts owned completed website generationId. Return public URL and a management link once. GET /i/{publicId} on invitation origin is read-only. Use independent random public and management values. Keep secret in URL fragment on management origin, exchange via POST /management/sessions, clear fragment and set scoped secure HttpOnly SameSite session. Store only token digest. No analytics on exchange page.
- PATCH /sites/{id} with values and revision, POST /sites/{id}/renew, POST /sites/{id}/unpublish and DELETE /sites/{id} require matching management authority and CSRF checks. Support revocation. Reject stale revisions and prevent expired-site resurrection after purge.
- Return structured error code, field errors and request ID. Use 404 for inaccessible objects, 413 for size, 422 validation, 429 with retry guidance. Never echo secrets. No community submission routes.
