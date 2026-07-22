# Quality Checklist — Per-Document Completeness Bar

Use this during Phase 2 (Gap Analysis, to judge whether you know enough to generate) and again before finishing each document in Phase 4 (to judge whether what you wrote actually clears the bar). It is not a script to read to the user — it is a bar to hold your own output against.

For every document, the universal test is: **could an experienced engineer unfamiliar with this conversation implement from this document alone, without pinging anyone?** Everything below is a sharper version of that one question, per document.

---

## 01 — PRD

- [ ] Vision is specific enough that two different readers would picture the same product
- [ ] Problem Statement describes a problem, not a pre-baked solution
- [ ] Business Goals are measurable or falsifiable, not vague aspirations
- [ ] Every user segment mentioned anywhere in discovery has a Target Users entry
- [ ] Every role is named once and that name is used consistently for the rest of the package
- [ ] Every feature has a priority (MoSCoW or equivalent)
- [ ] Every feature has at least one corresponding Functional Requirement
- [ ] Functional Requirements are individually testable ("the system shall...")
- [ ] Non-Functional Requirements cover performance, scalability, security, availability, and compliance — with an explicit "not applicable" note where a category genuinely doesn't apply, not silence
- [ ] Acceptance Criteria exist for every Must-have feature
- [ ] Success Metrics have target values, not just metric names
- [ ] Assumptions Made section is populated with every assumption actually relied on elsewhere in the package

## 02 — Application Flow

- [ ] Every feature in the PRD has a corresponding module flow
- [ ] Every role has a Role Flow entry showing what differs for them
- [ ] Exception Flow covers, at minimum: invalid input, auth/permission failure, and one integration-specific failure relevant to this project
- [ ] Notification Flow covers every trigger that would plausibly fire a notification given the features described (signups, state changes, failures, approvals, reminders)
- [ ] Screen Flow uses names that exactly match what the UI/UX document will use
- [ ] No flow references a feature, role, or screen that doesn't exist elsewhere in the package

## 03 — Technology Stack

- [ ] Every NFR in the PRD is satisfiable by the chosen architecture (a stated NFR the stack can't actually meet is a defect, not a footnote)
- [ ] Frontend/Backend/Database choices are named specifically (not "a modern framework")
- [ ] Authentication section matches the PRD's roles and the Backend Schema's auth implementation
- [ ] If the project has an AI/agentic/MCP component, model/provider, tool-calling architecture, and cost controls are covered
- [ ] Every choice has a stated reason in the Reasons for Technology Selection table
- [ ] Monitoring/Logging/CI-CD depth is proportionate to project scale and risk (regulated domains get more, not less)

## 04 — UI/UX Design System

- [ ] Every screen from the Application Flow's Screen Flow has coverage here
- [ ] Colors, typography, and spacing use concrete values (hex codes, sizes), not category names alone
- [ ] Loading, Empty, and Error states are each specified distinctly (not collapsed into one generic "handle gracefully" note)
- [ ] Accessibility section states a target conformance level and the concrete commitments that follow from it
- [ ] Responsive/platform behavior is specified at actual breakpoints or platform conventions, not just "it's responsive"
- [ ] Notifications section matches the Notification Flow section of the Application Flow document

## 05 — Backend Schema

- [ ] Every entity referenced anywhere in the package (PRD features, UI data elements, Flow steps) exists here
- [ ] Every entity's field table is complete enough to write a migration from directly
- [ ] Every relationship is stated explicitly with cardinality, and appears in the ER diagram
- [ ] Cascade/delete behavior is a deliberate choice per relationship, not left unstated
- [ ] Multi-tenancy (if applicable) is reflected in every relevant entity's fields
- [ ] Every endpoint implied by the UI/UX or Application Flow documents exists in the API Structure section
- [ ] Authorization matches the PRD's roles exactly, including permission scope per role
- [ ] Indexes are justified against actual query patterns, not applied blanket

## 06 — Implementation Plan

- [ ] Every module, entity, screen, and integration named anywhere in the package appears as a task somewhere here
- [ ] Tasks are sized to roughly one PR/ticket each, not epic-sized
- [ ] Dependency ordering is explicit (what must exist before what)
- [ ] Testing Strategy references the actual CI/CD tooling from the Technology Stack document
- [ ] Deployment Strategy references the actual environments/release strategy from the Technology Stack document
- [ ] Completion Criteria trace back to the PRD's Acceptance Criteria, not a fresh invented list

## Readiness Report

- [ ] Every score component is traceable to a specific check actually performed
- [ ] No 100% score coexists with an unresolved item elsewhere in the report (internal contradiction)
- [ ] Missing Items section distinguishes stated assumptions from genuinely open gaps
- [ ] Recommendations are concrete and ordered by priority, not a generic closing paragraph
