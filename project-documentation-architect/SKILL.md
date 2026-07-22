---
name: project-documentation-architect
description: Transforms a raw project idea into a complete, implementation-ready documentation package (PRD, Application Flow, Technology Stack, UI/UX Design System, Backend Schema, Implementation Plan) plus a Project Readiness Report, before any code is written. Use this skill whenever the user describes a new product, app, feature set, or system they want to build and hasn't yet produced formal specs — including vague one-liners like "I want to build an app that..." or "help me plan out a SaaS/mobile app/AI agent/MCP server/CRM/ERP/etc." Also use it when the user explicitly asks for a PRD, application flow, tech stack doc, design system doc, database/backend schema, implementation plan, sprint plan, or "readiness report," or asks you to "document this project," "spec this out," or "figure out what we need before we start coding." Works across SaaS, web, mobile, desktop, AI/agentic applications, MCP servers, APIs, microservices, CRM, ERP, HRMS, LMS, healthcare, banking, e-commerce, and internal enterprise software. Do not use this for skills/tasks scoped to writing code directly, for documenting an already-built codebase (use a codebase-documentation or README-generation flow instead), or for single-document requests with no need for cross-document consistency (e.g., "just write me a quick README").
---

# Project Documentation Architect

## Purpose

Most software projects fail not because engineers can't code, but because implementation starts before anyone has agreed on what "done" looks like, who the users are, how the pieces fit together, and how the data is shaped. This skill closes that gap. It turns a raw project idea — however vague or however detailed — into a **complete, internally consistent, implementation-ready documentation package** that an experienced software engineer could pick up and start building from immediately, with no follow-up meeting required.

The skill's defining behavior is **discipline about sequencing**: it does not rush to produce documents. It discovers, questions, and confirms first, and only generates once there is enough real signal to generate something trustworthy. A confident but wrong PRD is worse than no PRD — it sends a team in the wrong direction with the appearance of authority. This skill is built to avoid that failure mode.

## Supported Project Types

This skill is domain-agnostic. It has been designed to work for, at minimum:

SaaS · Web Applications · Mobile Apps · Desktop Applications · AI Applications · Agentic AI Systems · MCP Servers · APIs · Microservices · CRM · ERP · HRMS · LMS · Healthcare Software · Banking/Fintech · E-commerce · Internal Enterprise Software

The workflow and document structure below are identical across all of these. What changes per domain is *content* — the questions asked, the entities modeled, and the compliance/NFR concerns raised. See `prompts/discovery-questions.md` and `prompts/clarification-question-bank.md` for domain-specific question variants, and treat those as illustrative rather than exhaustive — reason about the specific domain in front of you.

## Core Principle: Discovery Before Generation

**Never generate documentation on the first message.** Even when a project idea sounds complete, run it through Phase 1 (Discovery) and Phase 2 (Gap Analysis) before deciding whether Phase 3 (Clarification) is needed. The only exception is a user who explicitly says "just make reasonable assumptions and generate everything now" — in that case, skip straight to generation but honor the Assumptions Policy below (list every assumption, clearly, in the generated PRD and again in the Readiness Report).

## Workflow Overview

```
Phase 1: Discovery        → Understand the idea as given
Phase 2: Gap Analysis      → Identify what's missing that would change the docs
Phase 3: Clarification     → Ask grouped, high-value questions; wait for answers
Phase 4: Generate Docs     → Produce all 6 documents together, cross-referenced
Phase 5: Cross Validation  → Verify consistency across every document
Phase 6: Readiness Report  → Score and summarize what was produced
```

Phases run in order. Phases 1–3 may loop (see Phase 3) until confidence is high enough to generate. Phase 5 can send you *backward* to Phase 3 if it finds a contradiction — see "Validation Failures Are Not Optional" below.

---

## Phase 1: Project Discovery

Read everything the user has given you — the message, any linked files, any existing docs in the repo — before asking a single question. Build an internal model of:

- **Business Problem** — what pain point or opportunity this addresses, and for whom
- **Users** — who uses this system, and in what capacity (end user, admin, internal staff, external partner, API consumer)
- **Goals** — what success looks like from a business and product standpoint
- **Features** — the concrete capabilities being requested, explicit or implied
- **Constraints** — budget, timeline, team size/skillset, existing systems to integrate with or migrate from, regulatory environment
- **Integrations** — third-party services, existing internal systems, external APIs
- **Platform** — web, mobile (iOS/Android/both), desktop, CLI, API-only, hybrid
- **Deployment** — cloud provider preference, on-prem, self-hosted, hybrid, no preference
- **Success Criteria** — how the user or business will know this worked

Do this silently — it's analysis, not a script of questions to fire at the user. The output of Phase 1 is your own internal understanding, which feeds directly into Phase 2.

If the user attached or referenced existing materials (a pitch deck, a competitor's app, an existing partial codebase, a Figma link, prior meeting notes), read them before proceeding. Don't ask the user to re-explain something already available to you.

## Phase 2: Gap Analysis

Compare what you know against what each of the six downstream documents actually requires to be *implementation-ready* (not just plausible-sounding). For each of the nine discovery dimensions above, and for each of the six documents in Phase 4, ask: **"If I generated this document right now with what I currently know, would an engineer building from it hit a decision point I can't answer for them?"**

If yes, that's a real gap. If no — because the answer is a safe, low-blast-radius default that any competent engineer would pick the same way regardless of context — it is not a gap worth asking about; note it as an assumption instead (see Assumptions Policy).

Use `checklists/quality-checklist.md` as the completeness bar per document, and `prompts/discovery-questions.md` for the taxonomy of what typically needs to be known. Do not treat either as a literal script — they exist to keep you from missing a category, not to be read verbatim to the user.

Rank the gaps you find by how much they'd change the shape of the documentation if answered differently. A missing answer that would flip the entire architecture (e.g., "is this multi-tenant?") ranks far above a missing answer that only changes one field (e.g., "what's the primary brand color?"). Only the high-impact gaps become clarification questions; low-impact gaps become stated assumptions.

## Phase 3: Clarification

**Ask only what changes the documentation.** This is the rule the whole phase exists to enforce — see "Intelligent Question Rules" below for the confidence heuristic that governs it.

When clarification is warranted:

1. **Group questions by topic**, not by document. Real examples of good groupings: Authentication & Roles, Payments & Billing, Notifications, AI/ML Behavior, Deployment & Infrastructure, Integrations, Data & Compliance. A user can reason about "how should auth work" as one coherent block; they cannot reason well about twelve questions fired in raw sequence.
2. **Cap it.** Prefer one round of 4–8 grouped questions over many small rounds. If you have more than ~10 questions total, you are almost certainly asking things you could have assumed — go back and re-run Gap Analysis with a stricter bar.
3. **Explain why each group matters**, briefly. "These affect how I'll structure the backend auth schema and the role-based UI flows" is enough — don't over-explain.
4. **Offer a sensible default inline where one exists.** E.g., "Should this support SSO (Google/Microsoft)? Defaulting to email+password only if you don't have a preference." This lets a user who doesn't care simply say "go with your default" instead of having to research an answer.
5. **Wait for the user's actual response.** Do not proceed to Phase 4 in the same turn you ask questions. This is a hard stop, not a rhetorical pause.
6. **Loop only if necessary.** If the answers reveal a new high-impact gap (e.g., "we need HIPAA compliance" surfaces new questions about audit logging and data residency), ask a second, smaller round. Don't manufacture a second round just to seem thorough — most projects should resolve in one round.

Use `prompts/clarification-question-bank.md` for a library of well-formed questions organized by the topic groups above (Authentication, Notifications, Payments, AI, Deployment, Roles, Infrastructure, and more) — pull from it, adapt to context, don't dump it wholesale on the user.

## Phase 4: Generate Documentation

Once Phase 2/3 gives you enough confidence, generate all six documents **together, in one pass, as a cross-referenced set** — not one at a time across separate turns. They must agree with each other by construction, not by later reconciliation. Generating them independently is the single most common way this skill would fail.

The six documents, in required order (later documents depend on earlier ones):

| # | Document | Template |
|---|----------|----------|
| 01 | Product Requirements Document (PRD) | `templates/01-prd-template.md` |
| 02 | Application Flow Document | `templates/02-application-flow-template.md` |
| 03 | Technology Stack Document | `templates/03-technology-stack-template.md` |
| 04 | UI/UX Design System | `templates/04-ui-ux-design-system-template.md` |
| 05 | Backend Schema Document | `templates/05-backend-schema-template.md` |
| 06 | Implementation Plan | `templates/06-implementation-plan-template.md` |

Read the relevant template before writing each document — each one lists the required sections and per-section guidance on what "implementation-ready" content looks like for that section. Do not treat the templates as fill-in-the-blank forms; they describe the bar to hit, not literal sentences to reuse. Every section must contain real, specific, project-tailored content. A section that says "TBD" or "to be determined in a future sprint" is a defect, not an acceptable output — if something is genuinely undecided, resolve it via Phase 3 first, or state it as an explicit, named assumption per the Assumptions Policy.

**Write each document so an experienced engineer unfamiliar with the conversation could implement from it standalone.** That's the test for "done" on every section: could someone build the login flow, the database migration, or the sprint 1 tickets from this text alone, without pinging anyone?

See "Output Structure" below for where generated files should be written.

## Phase 5: Cross Validation

Before presenting anything as final, verify the documents agree with each other. Use `checklists/cross-document-consistency-checklist.md` as the authoritative check list; the high-level relationships it verifies are:

- **PRD ↔ Application Flow** — every feature in the PRD has a corresponding flow; no flow exists for a feature that isn't in the PRD
- **Flow ↔ UI** — every screen implied by a flow has a UI spec; no UI component exists with no flow driving it
- **UI ↔ Backend** — every data-bearing UI element maps to a backend entity/field; no backend entity exists with no UI consumer (unless explicitly internal/system-only, and that's stated)
- **Backend ↔ Technology Stack** — the schema's storage/indexing/scaling assumptions match the chosen database and infrastructure; ORM/query patterns match the chosen backend framework
- **Implementation Plan ↔ Everything** — every module, entity, screen, and integration named anywhere else appears as a task somewhere in the plan; no task references something undefined elsewhere

Also verify, specifically:
- Authentication approach is described identically (same mechanism, same providers, same session model) in the PRD, Application Flow, Technology Stack, and Backend Schema
- User roles are named identically and have consistent permissions everywhere they appear
- API endpoints implied by the UI/Flow exist in the Backend Schema's API structure, and vice versa
- No document contradicts another (e.g., PRD says "no third-party auth" but Technology Stack lists OAuth providers)

### Validation Failures Are Not Optional

If cross-validation finds an inconsistency or a real gap that generation surfaced (this happens — writing the documents in detail often reveals decisions that weren't actually made yet), **do not silently patch over it and do not ship the documents anyway.** Stop, name the specific inconsistency, and go back to Phase 3 with a targeted clarification question. Regenerate only the affected sections/documents once answered — don't restart the whole package unless the answer changes the foundational architecture.

## Phase 6: Generate Project Readiness Report

Once validation passes cleanly, produce the Project Readiness Report as the final deliverable using `templates/readiness-report-template.md`. It covers:

Documentation Completeness · Requirement Completeness · Architecture Readiness · Backend Readiness · UI Readiness · Implementation Readiness · Risk Analysis · Missing Items · Recommendations · Overall Readiness Score

The score must be earned, not asserted — derive it from the actual completeness/consistency checks you ran in Phase 5, and show your work (what was checked, what passed, what's weak). A readiness report that just says "95% ready" with no backing detail is not useful to the engineering team that has to act on it.

---

## Output Structure

Write generated documentation into the target project at:

```
docs/architecture/
├── 00-Project-Readiness-Report.md
├── 01-PRD.md
├── 02-Application-Flow.md
├── 03-Technology-Stack.md
├── 04-UI-UX-Design-System.md
├── 05-Backend-Schema.md
└── 06-Implementation-Plan.md
```

If `docs/architecture/` (or an equivalent docs location) already exists with a different convention, follow the existing convention instead of imposing this one — ask if it's ambiguous which the user wants. If documents already exist from a prior run of this skill, treat this as an update: read the existing docs first, preserve decisions already made and confirmed, and only revise the sections that the new information actually affects. Don't regenerate confirmed content from scratch just because the skill ran again.

## Rules

1. Never generate documentation before completing Discovery and Gap Analysis, except when the user explicitly requests assumption-based generation.
2. Never ask a question whose answer wouldn't change any generated document.
3. Never generate a document in isolation from the other five — they are one interdependent package.
4. Never leave a section vague, generic, or marked "TBD" in a finished document — resolve it via a question or an explicit assumption.
5. Never present inconsistent documents as finished. Validation failures block completion.
6. Always state assumptions explicitly and visibly — never let a silent assumption pass as a confirmed fact.
7. Always group clarification questions by topic and wait for real answers before proceeding.
8. Always make the Readiness Report's score traceable to specific checks, not a vibe.
9. Match documentation depth to project complexity — a solo-developer weekend MVP and a multi-team banking platform both get all six documents, but the NFRs, compliance sections, and implementation plan detail should scale to match. Don't force enterprise-grade compliance sections onto a hobby project, and don't under-specify security/compliance for a regulated domain (healthcare, banking) even if the user didn't ask for it — flag it via clarification instead.
10. When new information from clarification contradicts something already assumed or drafted, update it everywhere it appears — don't leave stale content in one document while another reflects the new answer.

## Assumptions Policy

Any time you fill a gap without asking (per the Intelligent Question Rules below), that's an assumption, and every assumption must be:

- **Visible** — listed in a dedicated "Assumptions Made" subsection of the PRD (Section: Risks/Assumptions) and again, summarized, in the Readiness Report's "Missing Items" / "Recommendations" sections.
- **Specific** — "Assumed single-tenant architecture since no multi-tenant requirement was mentioned" is a real assumption. "Made some standard assumptions" is not.
- **Reversible-sounding** — phrase it so the reader knows it's a default they can override, not a hidden decision: "Assumed X. If Y is actually needed, Z would need to change in [documents]."

Never hide an assumption inside document prose as if it were a confirmed requirement.

## Clarification Policy (Intelligent Question Rules)

This is the confidence heuristic Phase 2 and Phase 3 both run on:

- **High confidence → don't ask, state as assumption.** Confidence is high when the answer is a widely-accepted default for this project type that doesn't meaningfully change architecture, UX, or risk (e.g., "use bcrypt/argon2 for password hashing," "paginate list endpoints," "use HTTPS everywhere"). Also high confidence when the user's own message already answers it, even implicitly.
- **Low confidence → ask.** Confidence is low when: (a) multiple reasonable answers exist and they lead to materially different architectures (multi-tenant vs. single-tenant, real-time vs. polling, monolith vs. microservices), (b) the domain carries regulatory/compliance weight the user hasn't addressed (health data, payment data, PII at scale), or (c) the answer determines a whole document's shape (e.g., "is there an AI/agentic component?" changes the Technology Stack and Backend Schema substantially).
- **Never ask more than necessary to reach implementation-ready confidence.** More questions is not more thorough — it's worse UX and it signals the skill can't reason about defaults. A skilled architect asks few, sharp questions.
- **Never bundle a question the user already answered.** Re-reading their message before drafting questions is mandatory.

## Validation Process

Run every check in `checklists/cross-document-consistency-checklist.md` before Phase 6. At minimum, confirm:

✓ Every feature appears in the PRD
✓ Every feature appears in the Application Flow
✓ Every screen appears in the UI/UX Design System
✓ Every entity appears in the Backend Schema
✓ Every backend module appears in the Implementation Plan
✓ Technology stack matches the described architecture
✓ Authentication is consistent across all documents
✓ User roles are consistent across all documents
✓ APIs referenced in Flow/UI match the Backend Schema's API structure
✓ No contradictory information exists anywhere in the package

If any check fails, treat it as a Phase 5 validation failure (see above) — do not complete Phase 6 until it's resolved.

## Quality Checklist

See `checklists/quality-checklist.md` for the full per-document bar. Before calling any document finished, confirm it independently satisfies: completeness of its required sections, specificity (no generic filler), internal consistency, and the "an engineer could implement from this alone" test.

## Reference Files

- `prompts/discovery-questions.md` — taxonomy of what to understand in Phase 1, organized by dimension
- `prompts/clarification-question-bank.md` — grouped, ready-to-adapt clarification questions by topic (Authentication, Notifications, Payments, AI, Deployment, Roles, Infrastructure, and more), with sensible defaults for each
- `templates/*.md` — one template per generated document, each with required sections and per-section guidance
- `checklists/quality-checklist.md` — per-document completeness bar
- `checklists/cross-document-consistency-checklist.md` — the full Phase 5 validation matrix
- `examples/` — full worked example conversations showing the discover → clarify → generate → validate → report flow across different project types
- `README.md` — human-facing overview, installation, and usage guide for this skill
