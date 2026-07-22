# Template: 02 — Application Flow Document

Write to `docs/architecture/02-Application-Flow.md`. This document translates the PRD's features into concrete, sequential user and system behavior. Every feature listed in the PRD (Section 6) must be traceable to at least one flow here. Every screen implied here must reappear in the UI/UX Design System document.

Use text-based flow representations (numbered steps, decision trees, or Mermaid diagrams) — pick whichever is clearest for a given flow. Mermaid is encouraged for anything with more than 2 branches; render as fenced ` ```mermaid ` blocks since most Markdown viewers (including Claude Code's) support them.

---

## Required Structure

```markdown
# Application Flow Document — [Project Name]

## 1. Navigation Map
[The overall information architecture: top-level sections/areas of the app and how a user moves between them. A simple tree or a Mermaid graph is usually clearest. Include entry points (e.g., "unauthenticated visitor lands on Marketing → Signup," "authenticated user lands on Dashboard").]

## 2. User Journeys
[For each primary user role (from PRD Section 5), the end-to-end journey from first contact to core value delivery — not every possible path, the *primary* one. E.g., for a Customer role: Discover → Sign up → Onboard → First core action → Habitual use. Written as narrative + step list, not just a diagram, so intent is clear.]

## 3. Business Flow
[The end-to-end flow of the core business process this system exists to support, independent of which screens are involved — e.g., for an e-commerce system: Browse → Cart → Checkout → Payment → Fulfillment → Delivery → Post-sale. This is the spine everything else hangs off; it should map directly to the PRD's Problem Statement and Vision.]

## 4. Module Flows
[One subsection per feature module from PRD Section 6. For each: the step-by-step flow through that module, including branch points, validation steps, and where it hands off to other modules. This is the section engineers will use most directly — be exhaustive here.]

### 4.1 [Module Name]
1. [Step]
2. [Step, with branch: if X → step 2a, if Y → step 2b]
...

## 5. Role Flow
[How the experience differs by role — what each role in PRD Section 5 sees and can do differently at each major decision point. A table is often clearest: Screen/Action | Role A | Role B | Role C.]

## 6. Exception Flow
[What happens when things go wrong, per major flow: validation failures, permission denials, expired sessions, network/timeout failures, third-party integration failures (payment declined, external API down), concurrent-edit conflicts, rate limiting. State the user-visible behavior and the system's recovery behavior for each. This section is frequently skipped by teams and is disproportionately responsible for production incidents — do not skip it.]

## 7. Notification Flow
[Every trigger that produces a notification (email, push, SMS, in-app, webhook), who receives it, what channel(s), and whether it's transactional (always sent) or preference-controlled (user can opt out). Table format recommended: Trigger Event | Recipient(s) | Channel(s) | Opt-out? | Content Summary.]

## 8. Screen Flow
[The literal sequence of screens/pages/views for each primary journey (Section 2), named consistently with what the UI/UX Design System document will use. This is the direct handoff artifact to that document — every screen named here must have a corresponding entry there.]
```

## Section-Writing Guidance

- **Business Flow is domain-shaped, not feature-shaped.** For an MCP server or API-only product, "Business Flow" might be a request lifecycle (Client connects → Authenticates → Discovers tools → Invokes tool → Receives result → Disconnects) rather than a consumer purchase funnel. Adapt the concept, keep the section.
- **Exception Flow is not optional even for "happy path" products.** At minimum cover: invalid input, auth failure, and one integration-specific failure mode relevant to this project (payment decline, AI provider timeout, third-party API outage, etc.).
- **Keep screen names identical to what you'll use in the UI/UX document** — this is checked in Phase 5 validation. Decide the naming convention here (e.g., `Dashboard`, `Settings > Billing`, `Onboarding Step 2 of 4`) and hold it constant everywhere downstream.
- **Use Mermaid for anything non-linear.** A flow with more than one decision branch is usually clearer as a diagram than as nested prose. Example:

```mermaid
flowchart TD
    A[User submits form] --> B{Valid input?}
    B -- No --> C[Show inline validation errors]
    B -- Yes --> D[Save record]
    D --> E{Third-party sync succeeds?}
    E -- No --> F[Queue retry, notify admin]
    E -- Yes --> G[Show success state]
```
