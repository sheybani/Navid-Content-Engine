# NAVID Content Engine

**Product ID:** NAVID-P11  
**Release:** 0.2.0 — local-first alpha  
**Product owner:** Navid  
**Operating lifecycle:** Notice → Align → Validate → Improve → Deliver

NAVID Content Engine is a source-first content operations workspace connecting research, evidence handling, content strategy, SEO planning, drafting, repurposing, publishing workflow and performance learning.

## Product promise

Keep the path from signal to published learning connected. Preserve where claims came from, what is verified, what remains an assumption, who owns the next step and what the result taught us.

## Current alpha scope

- Browser-local source ledger with source URL, evidence note, relationship and confidence.
- Strategy brief builder.
- SEO planning tied to a brief.
- Draft editor and review states.
- Template-based repurposing.
- Manual publishing queue with explicit approval state.
- Manual performance recording and CTR calculation.
- JSON import/export and versioned workspace schema.

## Boundaries

This alpha is local-first. Workspace data is stored in the browser. It does not make external AI calls, crawl websites, publish to CMS/social accounts, sync to a cloud service or collect telemetry. Do not enter client-confidential, sensitive or regulated data.

AI/model adapters, automated ingestion, multi-user collaboration, connectors and production hosting remain gated until privacy, security, evidence quality and buyer-validation reviews are complete.

## Design direction

The interface borrows selected patterns from the NAVID website design language without becoming a portfolio-site clone:

- Signal Horizon atmosphere: restrained stars, orbital paths and layered geometry.
- Deep navy with cyan/blue accents and measured glass lighting.
- NAVID five-stage workflow used as an information architecture cue.
- Calm, high-contrast writing surfaces for research and drafting.
- Subtle reveals and hover feedback only where they improve orientation.
- Responsive layout, keyboard access and reduced-motion fallbacks.

No external fonts, remote images or additional animation framework are required.

## Repository conventions

- Repository: `Navid-Content-Engine` (current GitHub slug; do not rename without owner approval).
- Branches: `feature/<issue-id>-<short-description>`.
- Issues: `PCE-### // Verb-first title`.
- Releases: semantic version tags such as `v0.2.0`.
- Keep application release and workspace schema versions separate.
- Never commit secrets, customer data, API keys, tokens or private source material.

## DDAUS collaboration

Eddie owns technical feasibility and engineering review; Cathy owns buyer/workflow validation; Gemini provides an independent challenge; Scarlett coordinates synthesis and quality review; Navid owns product decisions and approvals.

Each assignment must have a shared outcome, one accountable owner, supporting context, evidence requirements, decision boundaries and a concise handoff. No external outreach, account changes, paid services or deployment without Navid's approval.

## Release status

0.2.0 is a visual and workflow alpha. Unit tests, syntax checks, schema meta-validation, HTML/CSS parsing, local-reference checks and HTTP smoke checks passed. Full automated browser/device testing was not run because Chromium was unavailable in the build environment.

See:
- `docs/PRODUCT-CHARTER.md`
- `docs/ARCHITECTURE.md`
- `docs/WEBSITE-DESIGN-LANGUAGE.md`
- `docs/SKILLSET-ADOPTION.md`
- `docs/DDAUS-COLLABORATION.md`
- `handoffs/AGENT-PROMPTS.md`
- `docs/RELEASE-NOTES.md`

The complete v0.2.0 runnable source package is supplied separately in the owner handoff ZIP. This repository currently holds the canonical product and operating documentation; source-tree integration is tracked separately and is not represented as complete here.
