# Template: 01 — Product Requirements Document (PRD)

Write to `docs/architecture/01-PRD.md`. This is the foundation document — every other document derives from it, so ambiguity here propagates everywhere. Resolve ambiguity before writing this file, not after.

Fill every section below with project-specific content. Where a sub-bullet says "guidance," that's instruction for you, the writer — remove it from the final output. Nothing in the finished document should read like a form.

---

## Required Structure

```markdown
# Product Requirements Document — [Project Name]

**Version:** 1.0
**Status:** Draft / Confirmed
**Last Updated:** [date]

## 1. Vision
[1-3 paragraphs: what this product is, in plain language, and the world it creates if it succeeds. Not a feature list — a statement of intent. Should be specific enough that two people reading it would picture the same product.]

## 2. Problem Statement
[The concrete problem being solved, who has it today, and how they cope without this product. Include the cost of the problem — time, money, error rate, missed opportunity — if known or reasonably inferable. Avoid solution-shaped problem statements ("users need a dashboard" is a solution; "users can't tell which of their 40 client accounts need attention this week" is a problem.)]

## 3. Business Goals
[Numbered list. Business-level outcomes, not features — e.g., "Reduce average support ticket resolution time by 30%," "Enable a self-serve signup path to cut sales-assisted onboarding cost." Each goal should be measurable or at least falsifiable.]

## 4. Target Users
[For each distinct user segment: who they are, their context of use (device, environment, time pressure, technical skill), and their primary motivation for using this product. Distinguish end users from buyers/admins if different — the person who evaluates/purchases software is often not the person who uses it daily.]

## 5. User Roles
[Table: Role | Description | Key Permissions Summary. This must exactly match the roles used in the Application Flow, UI/UX, and Backend Schema documents — role names are load-bearing identifiers, not prose, so pick them once here and reuse verbatim everywhere else.]

| Role | Description | Key Permissions |
|------|-------------|------------------|
| ... | ... | ... |

## 6. Features
[Grouped by area/module, not a flat list. For each feature: a short name, a one-sentence description, and its priority (Must-have / Should-have / Could-have / Won't-have-this-release — MoSCoW). Every feature listed here must reappear in the Application Flow as a flow and, if it has a UI, in the UI/UX document — that traceability is checked in Phase 5.]

### 6.1 [Module/Area Name]
- **[Feature name]** (Must-have): [description]
- ...

## 7. Functional Requirements
[Numbered, testable statements of system behavior, grouped by feature area, in the form "The system shall...". These are the contract between product intent and engineering implementation — write them so a QA engineer could write a test case directly from each one.]

FR-1. The system shall ...
FR-2. The system shall ...

## 8. Non-Functional Requirements
[Cover at minimum: Performance (response time/throughput targets), Scalability (expected load, growth trajectory), Security (auth strength, data protection, relevant standards), Availability/Reliability (uptime target, backup/recovery expectations), Compliance (GDPR, HIPAA, PCI-DSS, SOC 2, etc. — state explicitly if none apply and why), Usability/Accessibility (target WCAG level if applicable), Internationalization/Localization if relevant. Every NFR here must be reflected in the Technology Stack document's architecture choices — an NFR that the tech stack can't actually satisfy is a validation failure.]

## 9. Acceptance Criteria
[Per major feature or epic, in Given/When/Then form or an equivalent clear checklist. This is what separates "the feature exists" from "the feature is done." Should be concrete enough to gate a release.]

## 10. Success Metrics
[The specific, measurable indicators that will be tracked post-launch to know whether the Business Goals (Section 3) were actually achieved. Include target values and measurement method/source where known ("Activation rate ≥ 40% within 7 days, measured via analytics event `onboarding_completed`").]

## 11. Future Scope
[Explicitly out-of-scope-for-this-release features that were discussed or are natural next steps. Naming these prevents scope creep during implementation and gives the Implementation Plan a place to note "designed to allow X later" without building it now.]

## 12. Risks & Assumptions
[Two subsections:]

### 12.1 Risks
[Product, technical, market, or execution risks with a brief mitigation note for each.]

### 12.2 Assumptions Made
[Every assumption made during documentation per the Assumptions Policy in SKILL.md — stated specifically, with what would need to change if the assumption is wrong. This section must not be empty in any real project; if you truly made zero assumptions, that itself is worth a one-line note confirming everything was explicitly confirmed by the user.]
```

## Section-Writing Guidance

- **Vision vs. Problem Statement**: writers commonly conflate these. Vision is aspirational and product-shaped; Problem Statement is diagnostic and user-shaped. Keep them distinct.
- **Features vs. Functional Requirements**: Features are what the product *has*; Functional Requirements are what the system *does*, precisely enough to test. A feature "Recurring invoices" might expand into 4–6 functional requirements covering creation, scheduling, failure handling, and cancellation.
- **Role names are contracts.** Once you write "Org Admin" here, do not later call it "Administrator" or "Account Owner" in another document — Phase 5 validation checks this literally.
- **Don't pad NFRs with boilerplate.** "The system shall be secure" is not an NFR. "All API endpoints require a valid JWT; passwords hashed with argon2id; PII encrypted at rest using AES-256" is.
