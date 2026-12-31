# Architecture and operational risks

Use a TypeScript pnpm workspace. Keep one API and a separate bounded worker. Avoid Redis and paid infrastructure until measurements justify them.

| Directory | Responsibility |
|---|---|
|apps/web|Next.js + Tailwind, indexable public catalogue, accessible forms and sandboxed previews|
|apps/api|Fastify, validation, anonymous ownership, quotas, signed downloads, publication|
|apps/worker|pg-boss consumer, isolated Playwright Chromium runner, Sharp optimisation|
|packages/database|PostgreSQL, Drizzle migrations, transactions and retention|
|packages/template-schema, template-engine, template-components|JSON Schema, parser, safe binding, approved interactions|
|packages/form-engine, ui, shared|Forms, accessible controls and typed API contracts|
|infrastructure, tests, docs|Compose, Nginx, fixtures, operations and decisions|

## Trust and rendering

Treat templates, PR files, guest media and values as untrusted. Parse restricted HTML/CSS into an allowlisted tree. Bind typed values to text nodes or designated attributes only. No eval, raw HTML, network imports or remote fonts. Run local preview in a sandboxed cross-origin frame without app cookies. Use the same compiled tree for final renders. Approved runtime components alone provide countdown, gallery and map links. Serve invitations on a separate origin with restrictive CSP, no indexing, no referral data and no management cookies.

The queue consumer holds narrow DB credentials. Give each disposable renderer only a read-only approved bundle and validated inputs, isolated temporary output, no network, secrets or host sockets. Use a non-root sandbox, CPU, memory, pixel and wall-clock bounds. Keep browser sandbox enabled. Pin fonts and Chromium. Wait for fonts, decoded images and layout stability. Freeze motion and clock for exports. Reject overflow and missing glyphs. Test Gujarati, Devanagari and English with long names. Render PDF with print CSS and page breaks, images at declared pixels, sites responsively. Compare each to its matching preview.

## Operations

Docker Compose services include Nginx, web, API, worker and PostgreSQL on private networks. Only proxy exposes public ports. Enforce TLS, upload limits, rate limits and redacted logs. Keep DB and private files in persistent volumes outside public roots. Store local objects behind an interface. Keep site assets separate from temporary downloads. No required vendor storage.

Deploy immutable images after CI. Stage migrations against a restored copy. Back up database, versioned bundles, encryption keys separately and uploads before migration. Check readiness, render a synthetic card, test a site and revoke it. Roll back compatible app images and catalogue pointer on failure. Restore a verified snapshot in isolation for incompatible database changes and reconcile intervening writes before switching. Reapply deletion records after restore. Monitor queue latency, failed renders, disk, expiry backlog and abuse without personal content. Rehearse restore before launch.
