# Example Conversation 2 — Agentic AI / MCP Server (Includes a Validation Catch)

Demonstrates: a sparser initial idea requiring a larger Phase 3 round, the AI-specific question group in action, and — the part Example 1 didn't show — Phase 5 catching a real inconsistency and looping back to a targeted clarification instead of shipping flawed documents.

---

**User:**
> I want to build an MCP server that lets Claude manage our team's Jira board — create tickets, update statuses, assign people, that kind of thing.

**Assistant (Phase 1 + 2, silent):**
*(Internal reasoning)* Business problem and core capability are clear: an MCP server exposing Jira operations as tools. Platform is implicitly "MCP server, no traditional UI." What's genuinely missing and high-impact: (1) authorization model — does every Claude session act as one shared service-account identity, or does it need to act *as* the specific human user invoking it (very different auth architecture); (2) write-action risk — ticket creation is low-risk, but reassigning/closing tickets affects other people's work, so whether any action needs human confirmation before executing is a real product decision, not just an engineering default; (3) scope of Jira surface — projects/boards this applies to, since "manage our team's Jira board" could mean one board or the whole Jira instance. Low-impact and safe to assume: transport (stdio, standard for local MCP servers unless remote access is implied — nothing here suggests remote, so assume stdio and note it), response formatting conventions.

**Assistant (Phase 3):**
> A few things that'll materially change the design here:
>
> **Authorization**
> - Should the server act as a single shared Jira service account (simpler, but ticket history shows "Claude" as the actor for everyone), or should it authenticate as the specific human using it (each person connects their own Jira credentials, actions show up under their name)? I'd lean toward per-user auth since Jira audit trails matter for teams, but shared-service-account is simpler to set up — your call.
>
> **Action Risk / Approval**
> - Should any actions require confirmation before executing — e.g., closing or reassigning a ticket someone else owns — or should all exposed tools execute immediately once called? Defaulting to "immediate execution for creates/comments, confirmation-style tool design for status changes and reassignment" unless you'd rather everything be immediate.
>
> **Scope**
> - Is this scoped to one specific project/board, or should it work across your whole Jira instance? Defaulting to configurable-per-deployment (an env var naming allowed project keys) if you don't have a fixed answer.
>
> **Transport**
> - I'll assume this runs locally via stdio (standard for this kind of MCP server) rather than as a remote hosted service — flag it if you actually need remote/multi-user hosted access, since that changes the auth and infra sections substantially.

**User:**
> Per-user auth is right, we care about audit trail. Let's require confirmation for closing tickets and reassigning to someone else, but creates and comments can go straight through. Scope to our two active project keys, ENG and design. Stdio is fine, this is just for local dev use.

**Assistant:**
> That's enough to generate from. Producing the full documentation package now.

*(Phase 4 runs. Note: for a UI-less MCP server, the UI/UX Design System document is written per its template's guidance — stating no visual UI exists and covering only the sections that still apply, primarily tool-response formatting and error-message conventions.)*

**Excerpt — `03-Technology-Stack.md`, Section 5 (Authentication):**
> Per-user OAuth 2.0 (3-legged) against Jira Cloud's REST API, using Atlassian's standard OAuth flow. Each MCP client session is associated with one authenticated Jira identity; the server does not use a shared service-account token. Tokens are cached locally (see Backend Schema §8) and refreshed transparently.

**Excerpt — `05-Backend-Schema.md`, Section 7 (API Structure) — MCP tool surface:**

| Tool | Purpose | Confirmation Required | Scope |
|------|---------|------------------------|-------|
| `create_ticket` | Create a new Jira issue | No | ENG, DESIGN |
| `add_comment` | Add a comment to an issue | No | ENG, DESIGN |
| `update_status` | Transition an issue's status | No | ENG, DESIGN |
| `close_ticket` | Close/resolve an issue | **Yes** | ENG, DESIGN |
| `reassign_ticket` | Change the assignee | **Yes** | ENG, DESIGN |

*(Phase 5 — cross-validation runs.)*

**Assistant (mid-Phase 5, catching a real inconsistency):**
> Before finalizing, cross-validation surfaced a gap I need to resolve rather than paper over: the Technology Stack document specifies per-user OAuth (§5), and the Backend Schema's confirmation-required tools (`close_ticket`, `reassign_ticket`) assume a synchronous confirmation step — but I hadn't actually pinned down *where* that confirmation happens. MCP tools don't have a native "ask the user to confirm" UI the way a web app would.
>
> One quick clarification: should confirmation happen (a) via the tool returning a structured "confirm?" response that the calling Claude client re-prompts the human about before calling a separate `confirm_action` tool, or (b) should `close_ticket`/`reassign_ticket` just be designed as two-step tools requiring a `confirmed: true` parameter that the calling agent only sets after checking with its user? Option (b) is simpler to implement and is the more common MCP pattern — I'd default to it unless you want the more explicit two-tool version.

**User:**
> (b) is fine, keep it simple.

**Assistant:**
> Updating the Backend Schema's tool definitions and the Application Flow's exception/confirmation flow to reflect that, then re-running validation.

*(Backend Schema §7 updated to add a `confirmed: boolean` parameter to the two gated tools, with `confirmed: false` returning a description of the pending action instead of executing it. Application Flow's Exception Flow section updated to describe this two-step pattern explicitly. Cross-document-consistency-checklist.md re-run for just the affected sections — Backend Schema ↔ Application Flow, and Implementation Plan's task list, since a task needed updating to reference the `confirmed` parameter. Full pass now clean.)*

**Excerpt — `00-Project-Readiness-Report.md`:**
> **90% Ready for Implementation.** All six documents are complete and consistent as of this version. One design decision (confirmation pattern for gated tools) was resolved through a targeted follow-up after initial drafting surfaced a real gap — noted here for transparency rather than presented as if it were decided from the start. Recommend testing the `confirmed: false` response format against your actual MCP client's prompt-injection/re-confirmation behavior before Sprint 1, since different clients may not surface it to the human identically.

---

## What This Example Demonstrates

- The AI/agentic-specific clarification group (Authorization, Action Risk/Approval, Scope, Transport) was used directly from `prompts/clarification-question-bank.md`, adapted to the actual project rather than pasted verbatim.
- Phase 5 did real work here: it caught that "confirmation required" was stated as a requirement in one document but never actually resolved into an implementable mechanism, and — per SKILL.md's "Validation Failures Are Not Optional" rule — stopped and asked a single targeted question instead of inventing an answer or shipping the inconsistency.
- The Readiness Report was honest about the fact that one decision was resolved late, rather than smoothing that fact out of the record — this is the kind of traceability the report exists to preserve.
