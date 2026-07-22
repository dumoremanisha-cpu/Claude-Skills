# Discovery Question Taxonomy (Phase 1 & 2 Reference)

This is not a script. It's the taxonomy of what needs to be understood before generating documentation, organized by the nine discovery dimensions from SKILL.md Phase 1. Use it to check your own understanding for gaps (Phase 2) — most of these should be answerable from the user's initial message, reasonable inference, or a stated default, without ever being asked directly. Only promote an item to an actual clarification question if it meets the "would change the documentation" bar in the Clarification Policy.

---

## Business Problem
- What specific pain point or inefficiency does this solve?
- Who experiences this problem today, and how do they currently cope (manual process, competing tool, spreadsheet, nothing)?
- Is this a new market/product, or a replacement/improvement of something existing?
- What's the cost of the problem going unsolved (time, money, error rate, compliance exposure)?

## Users
- Who are the distinct user segments? (Often more than one: end user, admin, internal ops, external partner/API consumer)
- What's each segment's technical sophistication and context of use (desk-bound vs. mobile/field, time-pressured vs. deliberate)?
- Is there a buyer/decision-maker distinct from the day-to-day user? (Common in B2B/enterprise — changes onboarding and admin-tooling needs)
- Roughly what scale — dozens, thousands, millions of users? (Materially changes architecture and NFRs)

## Goals
- What does the business/product owner consider success?
- Is this revenue-driving, cost-reducing, retention-driving, or strategic/defensive (e.g., competitive parity)?
- Is there a specific timeline pressure (launch event, funding milestone, regulatory deadline)?

## Features
- What capabilities has the user explicitly named?
- What capabilities are implied but unstated? (E.g., "users can message each other" implies notification handling, blocking/reporting, and message history/retention — even if unmentioned)
- What's explicitly out of scope, if the user said so?
- Is there a competitor/reference product the user is benchmarking against? (Useful signal for implied feature expectations)

## Constraints
- Team size and skill set, if known (affects realistic Technology Stack and Implementation Plan choices)
- Budget sensitivity (affects infra/vendor choices — e.g., managed services vs. self-hosted)
- Timeline (affects phasing in the Implementation Plan and MoSCoW prioritization in the PRD)
- Existing systems this must coexist with, migrate from, or not disrupt

## Integrations
- Payment processing? Which provider, or no preference?
- Communication (email/SMS/push)? Which provider, or no preference?
- Identity/SSO with an existing corporate directory?
- Analytics/tracking?
- Domain-specific integrations (EHR systems for healthcare, core banking systems for fintech, LMS/SIS for education, ERP modules for enterprise)?
- AI/LLM provider, if the project has an AI component?

## Platform
- Web, mobile (iOS/Android/both), desktop, CLI, API-only, or a combination?
- If mobile: native per-platform or cross-platform?
- If multi-platform: is there a canonical "primary" platform for the first release?

## Deployment
- Cloud provider preference, or no preference (default to a reasoned choice, stated as an assumption)?
- Self-hosted/on-prem requirement (common in healthcare, banking, government, or where the user's own infra team mandates it)?
- Data residency requirements (common in banking, healthcare, EU-facing products)?

## Success Criteria
- What metric(s) will tell the user/business this worked, post-launch?
- Is there a specific target (e.g., "under 2s page load," "handle 10k concurrent users," "reduce onboarding time by half")?
- Who reviews/owns these metrics after launch?

---

## Domain-Specific Signals Worth Watching For

These are patterns in the user's own description that should raise or lower your confidence on specific NFR/compliance questions without needing to ask directly, because the domain itself implies the answer:

- **Healthcare** → PHI/HIPAA is almost certainly in scope even if unmentioned; flag this as a clarification rather than silently assuming compliance posture, since the specific regulatory scope (HIPAA vs. HITECH vs. state-level) materially changes the Backend Schema and Technology Stack.
- **Banking/Fintech** → PCI-DSS (if handling card data directly vs. via a processor), SOC 2, data residency, and audit-logging requirements are near-certain; ask specifically whether card data touches the system directly or only via a compliant processor (this single answer changes a large part of the Backend Schema and Technology Stack).
- **HRMS/Enterprise internal tools** → SSO with an existing corporate identity provider is a common near-certainty; ask which provider rather than whether SSO is needed at all.
- **E-commerce** → inventory consistency, payment provider, and tax/shipping calculation are near-certain needs even if the user only described "a store."
- **Agentic AI / MCP servers** → tool/permission scoping, rate limiting against the underlying model provider, and human-in-the-loop approval points for high-risk actions are near-certain needs; ask about the last one specifically since it's a genuine product decision with UX implications, not just an engineering default.
- **LMS** → content versioning, progress tracking granularity, and certification/completion record-keeping are near-certain needs.
- **CRM/ERP** → data import/migration from an existing system is a near-certain need for any real deployment; ask if there's an existing system to migrate from.
