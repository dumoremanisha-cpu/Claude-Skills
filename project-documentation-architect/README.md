# Project Documentation Architect

A Claude Code skill that turns a raw project idea into a complete, implementation-ready documentation package — before any code is written. Part of the Claude Engineering Kit (CEK).

## What It Does

Give it a project idea — anything from a one-line pitch to a detailed brief — and it will:

1. **Understand** what you've told it (business problem, users, goals, features, constraints, integrations, platform, deployment, success criteria)
2. **Identify gaps** that would actually change the resulting documentation — not every conceivable unknown, just the ones that matter
3. **Ask grouped, targeted questions** for the real gaps, with sensible defaults offered inline, and **wait for your answers**
4. **Generate six cross-referenced documents** as one consistent package
5. **Validate** that every document agrees with every other document — roles, auth, entities, screens, and APIs all have to line up
6. **Report** an honest, evidence-based readiness score with what's still open

It will not dump six documents on you after a single message. That's by design — see [Why It Doesn't Generate Immediately](#why-it-doesnt-generate-immediately).

## The Six Documents

| # | Document | What It Covers |
|---|----------|-----------------|
| 01 | Product Requirements Document | Vision, goals, users, features, functional/non-functional requirements, acceptance criteria, success metrics |
| 02 | Application Flow Document | Navigation, user journeys, business/module/role flows, exception handling, notifications, screen sequences |
| 03 | Technology Stack Document | Architecture, frontend/backend/database choices, auth, infra, deployment, monitoring, CI/CD — with reasons for each choice |
| 04 | UI/UX Design System | Design principles, typography, colors, spacing, components, validation, responsive/accessibility rules, all interaction states |
| 05 | Backend Schema Document | Entities, relationships, indexes, constraints, folder structure, API structure, auth/authz, naming standards, scalability |
| 06 | Implementation Plan | Phases, sprints, dependencies, tasks, deliverables, acceptance criteria, testing/deployment strategy, completion criteria |

Plus a **Project Readiness Report** — the final deliverable that scores documentation, requirement, architecture, backend, UI, and implementation readiness, and lists risks, missing items, and next steps.

## Supported Project Types

SaaS · Web Applications · Mobile Apps · Desktop Applications · AI Applications · Agentic AI Systems · MCP Servers · APIs · Microservices · CRM · ERP · HRMS · LMS · Healthcare · Banking/Fintech · E-commerce · Internal Enterprise Software

The six-document structure and the workflow phases are the same across all of these — what adapts is the content: which questions get asked, which entities get modeled, and which compliance/NFR concerns get raised for the domain in question.

## Installation

Drop this folder into your project (or user-level) skills directory:

```
.claude/
└── skills/
    └── project-documentation-architect/   ← this folder
```

Claude Code discovers skills automatically from `.claude/skills/`. No further configuration is needed — the skill triggers based on its description whenever you describe a new project or explicitly ask for a PRD, architecture docs, or a readiness report.

## Usage

Just describe what you want to build, in as much or as little detail as you have:

```
I want to build a [SaaS product / mobile app / MCP server / internal tool] that [does X for Y users]...
```

Or invoke it more directly:

```
Use the Project Documentation Architect skill to spec out [idea].
```

The skill will:
- Ask you a focused round (or occasionally two) of grouped questions if there are real gaps — expect this even for a fairly detailed brief
- Tell you up front if it's proceeding on stated assumptions instead of asking (and list them, always)
- Write all six documents plus the readiness report into `docs/architecture/` in your project
- Flag and resolve any inconsistency it finds between documents *before* calling anything done, not after

**If you already know exactly what you want and don't want to be asked anything**, say so explicitly — e.g., "just make reasonable assumptions and generate everything now." The skill will comply, but assumptions will still be listed clearly in both the PRD and the Readiness Report; nothing gets silently decided.

**To update an existing documentation package** (new requirements, pivoted scope, a decision that changed), just describe what changed. The skill reads what's already in `docs/architecture/`, treats prior confirmed decisions as still valid, and only revises what the new information actually affects — it won't regenerate from scratch.

## Folder Structure

```
project-documentation-architect/
├── SKILL.md                                   # Core workflow definition (read this first)
├── README.md                                  # This file
├── examples/
│   ├── example-1-saas-expense-tool.md          # Full happy-path walkthrough
│   └── example-2-agentic-mcp-server.md          # Walkthrough including a validation catch/loop-back
├── templates/
│   ├── 01-prd-template.md
│   ├── 02-application-flow-template.md
│   ├── 03-technology-stack-template.md
│   ├── 04-ui-ux-design-system-template.md
│   ├── 05-backend-schema-template.md
│   ├── 06-implementation-plan-template.md
│   └── readiness-report-template.md
├── checklists/
│   ├── quality-checklist.md                    # Per-document completeness bar
│   └── cross-document-consistency-checklist.md # Phase 5 validation matrix
└── prompts/
    ├── discovery-questions.md                  # Taxonomy for Phase 1/2 (not a script)
    └── clarification-question-bank.md          # Grouped questions with defaults for Phase 3
```

## Why It Doesn't Generate Immediately

A confident, complete-looking PRD written on partial information is more dangerous than no PRD at all — it gives a team false certainty and sends engineering time in a direction that has to be unwound later. The cost of one well-grouped round of clarifying questions is a few minutes; the cost of a wrong architectural assumption discovered in week three of implementation is much higher. This skill is built to spend the cheap minutes up front so the expensive weeks don't happen.

It's also built to *not* overdo this: see the Clarification Policy in `SKILL.md` — the goal is the fewest questions that actually change the outcome, not exhaustive interrogation. Read `examples/example-1-saas-expense-tool.md` for what a well-calibrated single round looks like, and `examples/example-2-agentic-mcp-server.md` for what happens when a real inconsistency is caught during validation rather than shipped.

## Best Practices

- **Give it what you have, even if it's messy.** A half-formed idea, a competitor you're benchmarking against, an existing partial codebase, a Figma link — all of it sharpens Phase 1/2 and reduces how much needs to be asked.
- **Answer clarification rounds in one pass if you can.** The skill is designed to need at most one or two rounds; if you answer completely, it won't ask again unless your answers reveal a genuinely new high-impact gap (this does happen, and is a feature, not a bug — see Example 2).
- **Read the Assumptions sections.** Every document's Risks/Assumptions area and the Readiness Report's Missing Items section are where anything not explicitly confirmed gets surfaced. Treat a readiness score under ~90% as "confirm these specific items before Sprint 1," not as a grade to feel bad about.
- **Use the Readiness Report as a pre-kickoff gate**, not just a summary — its Recommendations section is written to be actionable directly.
- **For an existing project**, point the skill at what's already documented (or already built) before describing new work — it will read existing `docs/architecture/` content and treat this as an update, not a fresh start.

## Extension Guide

This skill is designed to be extended without breaking its core guarantees:

- **Adding a domain's specific concerns** (e.g., a new regulated industry): add a new bullet under "Domain-Specific Signals Worth Watching For" in `prompts/discovery-questions.md`, and a corresponding question group in `prompts/clarification-question-bank.md` if it needs direct clarification rather than safe inference.
- **Adding a seventh document type** (e.g., a dedicated Security & Compliance document for a regulated-industry variant of this skill): add a template file following the pattern in `templates/`, add it to the table in `SKILL.md` Phase 4, and add its cross-references to `checklists/cross-document-consistency-checklist.md` — every new document needs at least one stated relationship to an existing one, or it'll drift out of sync silently.
- **Changing the output location convention**: edit the "Output Structure" section of `SKILL.md`. Everything else in the skill references documents by name/section, not by path, so this is a low-risk change.
- **Tightening or loosening the question-asking behavior**: edit the Clarification Policy section of `SKILL.md` directly — it's the single source of truth for the confidence heuristic that both Phase 2 and Phase 3 run on. Don't duplicate this logic elsewhere.

## Testing Instructions

To verify the skill is working as intended after installing it or after making changes:

1. **Sparse-input test** — give it a one-sentence idea (see Example 2's opening message for a template) and confirm it asks a focused, grouped round of questions rather than generating immediately or asking an overwhelming list.
2. **Detailed-input test** — give it a fully-specified idea (most of the nine Phase 1 dimensions pre-answered) and confirm it asks few or no questions, proceeding largely on stated assumptions where genuinely low-impact.
3. **Consistency test** — after generation, spot-check one cross-document relationship yourself (e.g., grep the generated docs for a role name and confirm it's spelled identically everywhere) to confirm Phase 5 actually ran rather than being skipped.
4. **Assumption-forcing test** — explicitly say "just generate with reasonable assumptions" and confirm it skips clarification but still lists assumptions clearly in both the PRD and the Readiness Report.
5. **Update test** — after a first generation, describe a change to one requirement and confirm the skill updates only the affected documents/sections rather than regenerating the whole package from scratch.
6. **Domain breadth test** — try at least one non-SaaS project type (an MCP server, a healthcare tool, an e-commerce platform) and confirm the generated Technology Stack and PRD NFR sections reflect domain-appropriate concerns (e.g., HIPAA gets raised for healthcare) without you having to prompt for it directly.

If you want a more rigorous, scored evaluation loop (running multiple test prompts with and without the skill and comparing outputs), use Claude Code's `skill-creator` skill against this skill's path — it's designed to work with exactly that kind of iterative testing.
