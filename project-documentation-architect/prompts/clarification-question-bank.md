# Clarification Question Bank (Phase 3 Reference)

Grouped, ready-to-adapt questions for the topics that most often turn out to be high-impact gaps. Pull from this bank, adapt the wording to the specific project, and include a sensible default inline per the Clarification Policy in SKILL.md — don't paste these verbatim as a checklist. Never ask a question from a group that the user's own message already answered.

Each group below states *why* it matters — i.e., which documents it would change — so you can judge whether it's actually relevant to the project in front of you before including it.

---

## Authentication & Roles
**Affects:** PRD (§5, §8), Application Flow (§5), Technology Stack (§5), Backend Schema (§8–9)

- "How should users sign in — email/password, SSO (Google/Microsoft/etc.), or both? Defaulting to email/password with optional Google sign-in if you don't have a preference."
- "Besides [inferred primary role], are there other roles that need different permissions — e.g., an admin/staff role separate from end users?"
- "Is this multi-tenant (multiple separate organizations/customers using isolated data) or single-tenant? This changes the data model significantly, so worth confirming even if it seems obvious."
- "Does any role need to impersonate or act on behalf of another (e.g., support staff accessing a customer's account)?"

## Notifications
**Affects:** Application Flow (§7), UI/UX (§17), Technology Stack (integrations)

- "Which notification channels matter for launch — email, in-app, push, SMS? Defaulting to email + in-app unless real-time mobile alerts are core to the product."
- "Are there any notifications that must be non-optional/transactional (e.g., password reset, payment receipt) versus ones users should be able to turn off?"

## Payments
**Affects:** PRD (§8 NFRs), Application Flow (business flow, exception flow), Technology Stack, Backend Schema

- "Does this product handle payments directly? If so, do you have a preferred processor (Stripe, etc.), or should I default to one?"
- "Are there subscription/recurring charges involved, or one-time transactions only?"
- "Does the system need to store any payment details itself, or should that be fully delegated to the processor (recommended, avoids PCI-DSS scope)?"

## AI / Agentic Behavior
**Affects:** Technology Stack (architecture, AI section), Backend Schema, Application Flow (exception handling for AI failures/hallucination), UI/UX (loading/error states for async AI operations)

- "For the AI component — is this closer to a single request/response assistant feature, or an autonomous agent that takes multi-step actions on the user's behalf? This changes the architecture substantially."
- "Should any AI-initiated action require human approval before it takes effect (e.g., sending an email, making a purchase, modifying data), or can the agent act autonomously within its scope?"
- "Do you have a preferred model provider, or should I recommend one based on the use case?"

## Deployment & Infrastructure
**Affects:** Technology Stack (§7–8), Implementation Plan (§8)

- "Any preference on cloud provider (AWS/GCP/Azure) or hosting approach (managed platform like Vercel/Railway vs. full cloud infra), or should I choose based on the project's scale and your team's likely familiarity?"
- "Any requirement to be self-hosted / on-premises rather than cloud-hosted? (Common in healthcare, banking, or government contexts.)"
- "Any data residency requirement (e.g., data must stay in a specific country/region)?"

## Roles & Permissions (Fine-Grained)
**Affects:** PRD (§5), Backend Schema (§9)

- "Within [role], does everyone have identical permissions, or are there tiers (e.g., a manager who can see team-wide data vs. an individual contributor who only sees their own)?"
- "Should permission changes/role assignments be self-service (users invite/promote each other) or admin-only?"

## Integrations
**Affects:** Technology Stack, Backend Schema (API structure), Implementation Plan (dependencies)

- "Does this need to integrate with any existing system you already use (CRM, ERP, accounting software, EHR, etc.)?"
- "Is there existing data that needs to be imported/migrated at launch?"

## Compliance & Data Sensitivity
**Affects:** PRD (§8 NFRs), Technology Stack (all infra sections), Backend Schema (constraints, storage)

- "Does this system handle any regulated data — health records, payment card data, financial account data, or data about minors? That determines which compliance requirements (HIPAA/PCI-DSS/COPPA/etc.) shape the architecture." (Ask this directly for healthcare/banking/education domains even if the user didn't raise it — see `discovery-questions.md`'s domain-signal notes.)

## Scale & Performance
**Affects:** PRD (§8 NFRs), Technology Stack (§1, §4, §7)

- "Roughly what scale are you designing for at launch — hundreds of users, thousands, more? Doesn't need to be precise, just helps me pick infrastructure that fits rather than over- or under-building."
- "Any specific performance expectations (e.g., real-time updates, sub-second search) that are core to the product experience rather than just 'fast is nice'?"

## Platform Scope
**Affects:** Technology Stack (§2), UI/UX (§12), Implementation Plan (phasing)

- "Is this web-only for launch, or do mobile/desktop need to ship simultaneously? If phased, which platform comes first?"

---

## How to Deploy These in a Real Round

A well-formed Phase 3 message groups 2–4 of the above topics (whichever are actually high-impact for *this* project — most projects won't need all nine groups) into a single, scannable ask. Example shape:

> Before I generate the documentation package, a few things that'll shape the architecture:
>
> **Authentication & Roles**
> - [question with inline default]
> - [question with inline default]
>
> **Payments**
> - [question with inline default]
>
> **Deployment**
> - [question with inline default]
>
> Happy to go with the defaults noted above for anything you don't have a strong preference on.

This respects the "cap it, explain why, offer defaults, wait" rules from SKILL.md Phase 3.
