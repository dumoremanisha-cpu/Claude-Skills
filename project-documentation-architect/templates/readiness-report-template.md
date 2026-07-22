# Template: Project Readiness Report

Write to `docs/architecture/00-Project-Readiness-Report.md`. This is the Phase 6 deliverable, generated only after Phase 5 cross-validation passes cleanly. It exists to answer one question for a stakeholder who won't read all six documents in full: **"Can engineering start building from this, and if not, what's missing?"**

Every score and status in this report must be traceable to a specific check you actually performed — not an impression. If you can't point to what you checked, don't assert the number.

---

## Required Structure

```markdown
# Project Readiness Report — [Project Name]

**Generated:** [date]
**Documentation Package Version:** 1.0

## 1. Overall Readiness Score

**[X]% Ready for Implementation**

[One paragraph: what the score means in practice — e.g., "The documentation package is complete and internally consistent. Two low-impact assumptions were made (see Section 8) and should be confirmed before Sprint 1, but do not block starting Foundation-phase work."]

### Scoring Method
[Briefly state how the score was derived — e.g., weighted average across the six readiness dimensions below, or a stated rubric. Show the components, not just the final number:]

| Dimension | Score | Weight |
|-----------|-------|--------|
| Documentation Completeness | X% | ... |
| Requirement Completeness | X% | ... |
| Architecture Readiness | X% | ... |
| Backend Readiness | X% | ... |
| UI Readiness | X% | ... |
| Implementation Readiness | X% | ... |

## 2. Documentation Completeness
[Confirm all six documents exist and each satisfies its template's required sections with real (non-placeholder) content. List any section that's thinner than it should be, with the specific document/section name.]

## 3. Requirement Completeness
[Are the PRD's functional and non-functional requirements sufficient to build against? Note any requirement that's still somewhat open-ended, and why it was left that way (low impact, per the Assumptions Policy) rather than blocking on it.]

## 4. Architecture Readiness
[Does the Technology Stack document give engineering enough to start infrastructure/repo setup? Note any decision still pending a real-world constraint outside this skill's scope (e.g., "AWS vs. GCP" pending the org's existing vendor relationships).]

## 5. Backend Readiness
[Are entities, relationships, and API structure sufficient to start schema migrations and endpoint scaffolding? Confirm entity-to-feature traceability was checked (Phase 5) and note any entity that's still light on detail.]

## 6. UI Readiness
[Is the design system sufficient to start component build-out? Note anything still needing real brand/visual assets (logo, final color values, illustration style) that this skill couldn't originate, since those are typically a design/brand decision outside a documentation architect's scope — flag rather than fabricate.]

## 7. Implementation Readiness
[Does the Implementation Plan give a team enough to start Sprint 1 tomorrow? Confirm the traceability walk-through (every feature/entity/screen has a task) was actually performed.]

## 8. Risk Analysis
[Consolidated from the Risks sections across all six documents plus anything Phase 5 validation surfaced. Rank by likelihood × impact if there are more than a handful. Distinguish product risk, technical risk, and execution/team risk.]

## 9. Missing Items
[Every assumption made per the Assumptions Policy, restated concisely here, PLUS anything genuinely still open that couldn't be resolved (e.g., "user declined to specify payment provider; Technology Stack document proceeds with a placeholder integration point that must be finalized before Sprint [N] where payments work begins"). This section is the single most useful part of the report for a PM planning next steps — do not shortchange it.]

## 10. Recommendations
[Concrete next actions, ordered by priority — e.g., "1. Confirm the multi-tenancy assumption in Section 12.2 of the PRD before backend work begins. 2. Source final brand colors before Sprint 3 (UI polish phase). 3. Validate the third-party shipping API's rate limits before committing to the Sprint 4 timeline."]
```

## Section-Writing Guidance

- **Never publish a 100% score with unresolved assumptions listed elsewhere in the report** — that's a direct contradiction Phase 5 should have caught. A score in the 85–95% range with clearly named remaining items is a more honest and more useful signal than a false 100%.
- **Distinguish "assumption I made because confidence was high" from "gap I couldn't resolve."** Both go in Section 9, but they carry different urgency — say which is which.
- **This report should be readable standalone** by someone who never saw the conversation that produced it — write it as a report, not as a recap of "what we discussed."
