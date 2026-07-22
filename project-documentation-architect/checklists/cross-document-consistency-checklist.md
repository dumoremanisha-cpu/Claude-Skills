# Cross-Document Consistency Checklist — Phase 5 Validation

Run this checklist after all six documents are drafted, before generating the Readiness Report. It is the authoritative definition of "consistent" for this skill. Every unchecked item is a validation failure per SKILL.md's "Validation Failures Are Not Optional" rule — stop, name the specific inconsistency, and resolve it via a targeted Phase 3 question or a direct fix, then re-run this checklist before proceeding.

Work through it as literal cross-referencing, not a vibe check — open each pair of documents side by side (mentally or literally) and trace specific named items across them.

---

## PRD ↔ Application Flow

- [ ] Every feature in PRD §6 (Features) has at least one corresponding flow in Application Flow §4 (Module Flows)
- [ ] No flow in Application Flow §4 describes a feature absent from PRD §6
- [ ] Every role in PRD §5 (User Roles) has an entry in Application Flow §5 (Role Flow)
- [ ] The Business Flow (Application Flow §3) is consistent with the Problem Statement and Vision (PRD §1–2)

## Application Flow ↔ UI/UX Design System

- [ ] Every screen named in Application Flow §8 (Screen Flow) has a corresponding entry in the UI/UX document
- [ ] No screen/component exists in the UI/UX document that isn't driven by any flow (orphaned UI)
- [ ] Application Flow §6 (Exception Flow) entries are reflected in the UI/UX document's Error States (§16) and Empty States (§15)
- [ ] Application Flow §7 (Notification Flow) triggers are reflected in the UI/UX document's Notifications section (§17), including which are in-app vs. other channels

## UI/UX Design System ↔ Backend Schema

- [ ] Every data-bearing UI element (form field, table column, detail view field) maps to a specific entity/field in the Backend Schema
- [ ] No backend entity/field exists with zero UI consumer, UNLESS it's explicitly marked as internal/system-only (audit fields, computed/cache fields, integration-internal state) — and that marking is present
- [ ] Validation rules described in UI/UX §11 (Validation) are consistent with constraints defined in Backend Schema §5 (Constraints) — client-side validation should not promise something the backend won't actually enforce, and vice versa

## Backend Schema ↔ Technology Stack

- [ ] The datastore(s) named in Backend Schema §1 match the Database section of the Technology Stack document exactly
- [ ] ORM/query patterns implied by the schema are compatible with the backend framework chosen in the Technology Stack document
- [ ] Scalability approach in Backend Schema §11 doesn't contradict the Infrastructure/Deployment sections of the Technology Stack document (e.g., schema assumes horizontal sharding but infra section describes a single managed instance with no sharding plan)
- [ ] Authentication implementation in Backend Schema §8 matches the Authentication section of the Technology Stack document exactly (same mechanism, same provider(s))

## Implementation Plan ↔ Everything

- [ ] Every module/feature from PRD §6 appears as a task grouping in the Implementation Plan
- [ ] Every entity from Backend Schema §2 appears in at least one task (schema/migration work)
- [ ] Every screen from the UI/UX document appears in at least one task (component/page build-out)
- [ ] Every integration named in the Technology Stack document appears in at least one task
- [ ] No task in the Implementation Plan references a module, entity, screen, or integration that doesn't exist in any other document

## Cross-Cutting Consistency (checked against ALL documents simultaneously)

- [ ] **Authentication** is described identically everywhere it appears: same mechanism (session/JWT/OAuth), same provider(s), same session/token model — in PRD §8 (NFRs), Application Flow (wherever login/auth flows appear), Technology Stack §5, and Backend Schema §8
- [ ] **User roles** use identical names and consistent permission sets in PRD §5, Application Flow §5, UI/UX (wherever role-conditional UI is described), and Backend Schema §9
- [ ] **API endpoints** implied by Application Flow and UI/UX documents exist in Backend Schema §7, and no endpoint in §7 is unused by any flow or screen (unless explicitly marked as system/internal/webhook-only)
- [ ] **Terminology** is consistent — the same entity/concept isn't called two different names across documents (e.g., "Workspace" in one document and "Organization" in another, referring to the same thing)
- [ ] **No direct contradictions** exist anywhere in the package (e.g., PRD states "no third-party authentication," but Technology Stack lists an OAuth provider; or PRD states single-tenant, but Backend Schema includes a `tenant_id` multi-tenancy field)
- [ ] **Assumptions are consistent** — an assumption stated in PRD §12.2 isn't silently contradicted by a firm decision made elsewhere without updating the PRD's assumption entry

---

## When a Check Fails

1. Name the specific inconsistency precisely — which two documents, which sections, what the actual contradiction or gap is.
2. Decide: is this resolvable by a direct fix (pick the more clearly-intended value and make both documents match), or does it require user input (the two plausible resolutions would lead to materially different implementations)?
3. If it requires user input, ask a single targeted clarification question — not a full new Phase 3 round — grouped with any other failed checks from this pass.
4. After the answer, update every affected document, then re-run the relevant section(s) of this checklist (not necessarily the whole thing, unless the change was foundational).
5. Only proceed to the Readiness Report once a full pass completes with no unresolved checks.
