# Example Conversation 1 — Internal SaaS Tool (Full Happy Path)

Demonstrates the complete Phase 1–6 flow on a moderately-specified idea: enough information to skip most of Phase 3, but not enough to skip it entirely. Shows how a single, tight round of grouped clarification questions looks in practice, and how the six documents reference each other.

---

**User:**
> I want to build an internal tool for our company where employees submit expense reports and their manager approves or rejects them. Once approved, finance processes the reimbursement. We're a ~200 person company, everyone uses Google Workspace already. Want it to be a web app.

**Assistant (Phase 1 + 2, silent):**
*(Internal reasoning — not shown to the user)* Business problem, users, and core flow are clear: employee submits, manager approves/rejects, finance processes. Platform (web) is given. Company size (~200) gives a scale signal — no need for heavy scalability engineering. Google Workspace usage is a strong signal for SSO. Gaps that would actually change the documentation: reimbursement mechanics (how does "processed" actually happen — manual bank transfer marked complete, or an integration with payroll/accounting software?), receipt/attachment handling (expense reports almost always need receipt images — unstated but near-certain), multi-currency (not mentioned — assume single-currency unless this is a multinational company), and approval edge cases (what if the manager is also the employee, or there's no manager on file). Low-impact items (button colors, exact field labels) don't need asking — default and state as assumptions.

**Assistant (Phase 3 — grouped questions, then waits):**
> Before I put together the full documentation package, a few things that'll shape the architecture and flows:
>
> **Authentication**
> - Since everyone's already on Google Workspace, I'll default to Google SSO as the only sign-in method (no separate password system) unless you want email/password as a fallback too.
>
> **Reimbursement Mechanics**
> - When finance "processes" a reimbursement, does that mean marking it complete after a manual bank transfer, or is there an existing payroll/accounting system (e.g., QuickBooks, ADP, NetSuite) this should integrate with?
> - Do expense reports need receipt/attachment uploads? I'll assume yes (near-universal for this kind of tool) unless you say otherwise.
>
> **Approval Edge Cases**
> - What happens if a submitter's manager is unavailable or unassigned — does it escalate to someone (their manager's manager, an HR/finance role), or just block?
>
> **Currency/Scope**
> - Single currency (assuming USD) and single-country operation, or does this need to support multiple currencies/entities?
>
> Happy to default on anything you don't have a strong opinion on.

**User:**
> Google SSO only, correct. No accounting system to integrate with yet — finance will just mark it "paid" manually for now, maybe integrate with QuickBooks later. Yes receipts needed. If no manager assigned, escalate to an HR admin role. Single currency, USD only, single country.

**Assistant:**
> Got it — that's everything I need. Generating the full documentation package now.

*(Phase 4 runs — all six documents generated together. Below are representative excerpts, not the full documents, to illustrate cross-referencing in practice.)*

**Excerpt — `01-PRD.md`, Section 5 (User Roles):**

| Role | Description | Key Permissions |
|------|-------------|------------------|
| Employee | Any staff member who submits expense reports | Create/edit own reports (while pending), view own report history |
| Manager | Approves/rejects reports for their direct reports | View & decide on reports submitted by their reports |
| HR Admin | Fallback approver; handles unassigned-manager escalations | View & decide on any escalated report, reassign manager mappings |
| Finance | Marks approved reports as paid | View all approved reports, mark as paid, export for manual processing |

**Excerpt — `05-Backend-Schema.md`, Section 2 (Entities) — note the field directly reflecting the escalation decision:**

### 2.4 ExpenseReport
| Field | Type | Nullable | Default | Notes |
|-------|------|----------|---------|-------|
| id | UUID | No | generated | Primary key |
| submitter_id | UUID (FK → User) | No | — | |
| approver_id | UUID (FK → User) | Yes | — | Null if escalated to HR Admin queue rather than a specific manager |
| status | enum | No | `pending` | `pending`, `approved`, `rejected`, `paid` |
| escalated | boolean | No | false | True if submitter had no manager on file at submission time |
| ... | ... | ... | ... | ... |

**Excerpt — `02-Application-Flow.md`, Section 6 (Exception Flow):**

> **No manager assigned:** On submission, if `submitter.manager_id` is null, the report is auto-routed to the HR Admin queue instead of a manager's queue, `escalated` is set true, and the submitter sees "Routed to HR for approval (no manager on file)" instead of a manager's name. Matches Backend Schema §2.4.

*(Phase 5 — cross-validation runs. In this case it passes cleanly: role names match everywhere, the escalation behavior discussed in Phase 3 is reflected consistently in the Backend Schema field, the Application Flow's exception handling, and the PRD's role permissions.)*

**Excerpt — `00-Project-Readiness-Report.md`:**

> **92% Ready for Implementation.** All six documents are complete and internally consistent. Two assumptions were made (QuickBooks integration deferred to a documented Future Scope item; USD/single-country scope) — both were explicitly confirmed by you during discovery, so they're recorded as confirmed decisions, not open risks. Recommend confirming final approval SLA (how long before an unapproved report reminds/escalates) before Sprint 2, since it wasn't discussed and was defaulted to "no automatic time-based escalation" in the Application Flow.

---

## What This Example Demonstrates

- Phase 3 asked exactly four grouped topics, each with an inline default, and genuinely waited for a real answer before generating anything.
- A single answer ("escalate to HR Admin") propagated into the PRD's role table, the Backend Schema's field design, and the Application Flow's exception handling — this is what "generate as one cross-referenced set" produces in practice, versus writing six documents independently and hoping they line up.
- The Readiness Report didn't claim 100% — it surfaced one thing (approval SLA) that was defaulted rather than confirmed, which is exactly the kind of item Section 9 (Missing Items) exists to catch.
