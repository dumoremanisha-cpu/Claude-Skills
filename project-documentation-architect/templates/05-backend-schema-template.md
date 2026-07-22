# Template: 05 — Backend Schema Document

Write to `docs/architecture/05-Backend-Schema.md`. This is the document engineers will keep open while writing migrations and API handlers — precision matters more here than in any other document. Every entity must trace back to something in the PRD's features or the UI/UX document's data-bearing elements. Every API endpoint implied by the Application Flow or UI/UX document must appear here.

---

## Required Structure

```markdown
# Backend Schema Document — [Project Name]

## 1. Database Design Overview
[Datastore(s) in use (matching the Technology Stack document exactly), overall modeling approach (normalized relational, document-oriented, event-sourced, etc.), and any project-specific design decisions (e.g., multi-tenancy strategy — shared schema with tenant_id vs. schema-per-tenant vs. database-per-tenant — and why).]

## 2. Entities
[One subsection per entity/table/collection. For each: purpose (one sentence), and a field table.]

### 2.1 [EntityName]
[One-sentence purpose.]

| Field | Type | Nullable | Default | Notes |
|-------|------|----------|---------|-------|
| id | UUID / bigint / ObjectId | No | generated | Primary key |
| ... | ... | ... | ... | ... |
| created_at | timestamp | No | now() | |
| updated_at | timestamp | No | now() | |

[Repeat per entity. Every entity referenced anywhere else in the documentation package must appear here — this is checked in Phase 5.]

## 3. Relationships
[Entity-relationship summary — one-to-many, many-to-many (with join table name), one-to-one — stated explicitly per pair, plus an ER diagram (Mermaid `erDiagram`) for the full schema.]

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered as"
```

## 4. Indexes
[Per entity, which fields are indexed and why (query pattern being optimized) — foreign keys, frequently-filtered/sorted fields, unique constraints implemented as unique indexes, full-text/search indexes if applicable. Don't index everything by default; justify each one against an actual query pattern from the Application Flow.]

## 5. Constraints
[Data integrity rules beyond basic types: uniqueness, check constraints, required combinations, referential integrity/cascade behavior on delete (restrict/cascade/set null — chosen deliberately per relationship, not defaulted blindly), and any business-rule-level constraints enforced at the DB layer vs. application layer (state which layer owns each).]

## 6. Folder Structure
[The backend codebase's directory layout, to the depth that matters for someone starting implementation (typically 2-3 levels) — matching the framework/language chosen in the Technology Stack document's conventions.]

```
src/
├── modules/
│   ├── auth/
│   ├── users/
│   └── ...
├── shared/
├── config/
└── ...
```

## 7. API Structure
[Every endpoint needed to support the Application Flow and UI/UX documents, grouped by resource/module. Table format: Method | Path | Purpose | Auth Required | Roles Allowed. If GraphQL: equivalent structure for queries/mutations/subscriptions. If MCP: the tools/resources/prompts exposed, their input/output schemas, and invocation semantics.]

| Method | Path | Purpose | Auth | Roles |
|--------|------|---------|------|-------|
| POST | /api/v1/... | ... | Required | ... |

## 8. Authentication
[Implementation-level detail matching the Technology Stack document's choice: token type and claims, session storage, refresh flow, token expiry, and where auth is enforced (middleware/guard layer).]

## 9. Authorization
[How role/permission checks are implemented — RBAC table, policy-based, attribute-based — and where enforcement lives (per-endpoint, per-resource, row-level security in the DB). Must match the roles and permissions defined in PRD Section 5 exactly.]

## 10. Naming Standards
[Conventions for table/field names, endpoint paths, and any project-specific vocabulary — stated once here so they're consistent across every migration and handler an engineer writes.]

## 11. Scalability
[How this schema/API design holds up under the growth trajectory implied by the PRD's NFRs — sharding/partitioning strategy if relevant, read replica strategy, caching layer and what it caches, N+1 query risks in the modeled relationships and how they're mitigated, and any deliberately deferred scaling concerns (state them, don't hide them).]
```

## Section-Writing Guidance

- **Field tables must be complete enough to write a migration from directly** — every field, its type, nullability, and default. Don't abbreviate with "...and other standard fields."
- **State cascade/delete behavior deliberately.** "What happens to a user's orders when the user is deleted" is a real product decision (soft-delete? cascade? restrict?), not a database implementation detail to leave to whoever writes the migration.
- **API Structure is the literal contract the frontend will be built against** — endpoint names and shapes here should be final enough that frontend and backend engineers could work in parallel from this document without talking to each other mid-sprint.
- **Multi-tenancy, if applicable, must be decided explicitly and reflected in every entity's field table** (e.g., a `tenant_id` /`organization_id` column) — this is exactly the kind of high-impact fork the Clarification Policy says to ask about rather than assume, because retrofitting it later is expensive.
