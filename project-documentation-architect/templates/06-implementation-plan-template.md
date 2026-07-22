# Template: 06 — Implementation Plan

Write to `docs/architecture/06-Implementation-Plan.md`. This is where everything in the other five documents becomes sequenced, assignable work. Every module, entity, screen, and integration named anywhere in the package must appear as a task somewhere here — this is the specific check Phase 5 runs between "Implementation ↔ Everything."

---

## Required Structure

```markdown
# Implementation Plan — [Project Name]

## 1. Development Phases
[High-level phases (not sprints yet) — typically: Foundation (auth, core data model, CI/CD skeleton) → Core Features (the Must-have features from PRD) → Secondary Features (Should-have) → Polish & Hardening (NFRs, accessibility, performance) → Launch Prep. Adjust phase names/count to fit the project's actual shape; this is a default skeleton, not a mandate.]

## 2. Sprint Plan
[Break each phase into sprints (state the sprint length assumed, e.g., 2 weeks) with a goal per sprint and the major deliverables. If the user hasn't specified team size/velocity, state that assumption explicitly and note that sprint count is indicative, not a committed schedule.]

### Sprint 1: [Goal]
**Deliverables:** ...
**Depends on:** ...

[Repeat per sprint.]

## 3. Dependencies
[Cross-cutting dependency map — what must exist before what. Useful as a Mermaid graph for anything non-trivial. Include external dependencies too (e.g., "payment integration blocked on merchant account approval," "AI feature blocked on model access approval").]

```mermaid
graph LR
    A[Auth & Roles] --> B[Core Data Model]
    B --> C[Feature: Orders]
    B --> D[Feature: Inventory]
    C --> E[Payments Integration]
```

## 4. Tasks
[Per sprint or per module (pick the grouping that matches Section 2), a concrete task list. Each task should be small enough to be a single PR/ticket — "Implement order creation" is too broad; "Implement POST /api/v1/orders endpoint with validation and inventory check" is right-sized. Reference the specific entity/endpoint/screen from Documents 02/04/05 so the traceability is explicit, not implied.]

## 5. Deliverables
[Per phase, what's demoable/shippable at the end — the tangible artifact a stakeholder could look at, not just "code merged."]

## 6. Acceptance Criteria
[Per phase or major deliverable, the criteria that must hold before moving to the next phase — should trace back to the PRD's Acceptance Criteria (Section 9) rather than inventing new ones.]

## 7. Testing Strategy
[Test levels used (unit, integration, e2e, manual QA), coverage expectations, what's automated vs. manual, and any domain-specific testing needs (load testing for high-traffic features, security testing for auth/payment flows, accessibility testing matched to the UI/UX document's Section 13 commitment). State which CI gate (from the Technology Stack document's CI/CD section) each test level runs in.]

## 8. Deployment Strategy
[How and when code reaches each environment, matched to the Technology Stack document's Deployment section — e.g., merge-to-main auto-deploys to staging, tagged release deploys to prod with manual approval. Include a rollback plan reference.]

## 9. Completion Criteria
[The definition of "done" for the project/release as a whole — every Must-have feature's acceptance criteria met, NFRs verified (not just implemented — verified, e.g., "load tested to target throughput"), no open Critical/High severity defects, documentation package (this one) kept in sync with what was actually built.]
```

## Section-Writing Guidance

- **This document is the traceability backstop.** Before finishing it, walk the other five documents section by section and confirm every feature, module, entity, screen, endpoint, and integration has a home in a task somewhere here. This walk-through is exactly what Phase 5's "Implementation ↔ Everything" check verifies — do it as you write, not just at the end.
- **Sprint/timeline numbers are inherently speculative** — always caveat them relative to unknown team velocity unless the user gave you real team size/experience data. Prefer relative sequencing (what must come before what) over absolute dates unless dates were actually discussed.
- **Testing and Deployment sections must be consistent with the Technology Stack document**, not reinvented — reference its CI/CD and Deployment sections rather than restating different tooling.
