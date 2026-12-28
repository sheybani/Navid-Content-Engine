# Architecture Baseline — v0.2.0

## Current alpha

A static browser application with local workspace persistence and JSON import/export. No backend, account system, remote model endpoint, telemetry or publishing connector is enabled.

## Trust boundaries

- All user-entered and imported content is untrusted data.
- A source URL does not prove the claims written beside it.
- Imported JSON must be treated as untrusted input.
- Never embed secrets or private credentials in browser code.
- Do not send customer or client material to an AI provider without an approved data-flow, provider and consent decision.

## Future model

Keep UI, workspace domain model, persistence and external adapters separate. Add each adapter behind a narrow, typed contract. Apply a privacy/security gate before any model, crawler, CMS or social connection.

## Evidence model evolution

The alpha source ledger is intentionally simple. Before production, evaluate a normalized graph:

- Claim: one independently reviewable assertion.
- Evidence source: original URL or controlled document reference, title, author/publisher and dates where available.
- Evidence link: supports, contradicts, contextualizes or is unrelated to a claim.
- Assessment: reviewer, confidence, rationale, limitations and checked-at timestamp.

Do not convert “source exists” into “claim verified”.

## Recommended next engineering work

1. Compare actual workspace data with the Draft 2020-12 schema.
2. Add runtime schema validation for import and export.
3. Add safe text rendering and sanitization rules for imported or generated content.
4. Add append-only decision/audit events only when a clear user need exists.
5. Evaluate local-first persistence, backup/export and data-loss recovery.
6. Threat-model future source ingestion, prompt injection, model calls, logging and connectors.
7. Keep deployment and multi-user tenancy as separate, explicit decisions.
