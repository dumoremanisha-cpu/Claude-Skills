# Template: 03 — Technology Stack Document

Write to `docs/architecture/03-Technology-Stack.md`. This document must satisfy every Non-Functional Requirement in the PRD (Section 8) and support every flow in the Application Flow document. Every technology choice needs a stated reason — "reasons for technology selection" is a required element, not optional color commentary, because it's what lets a team push back intelligently or revisit the decision later with context intact.

---

## Required Structure

```markdown
# Technology Stack Document — [Project Name]

## 1. Architecture Overview
[The system's overall architecture style — monolith, modular monolith, microservices, serverless, event-driven, client-server, edge-first, etc. — and why, given the scale, team size, and NFRs from the PRD. Include a high-level architecture diagram (Mermaid `graph` or `flowchart`) showing major components and how they communicate.]

## 2. Frontend
[Framework/library, language, state management approach, build tooling, key libraries. For mobile: native vs. cross-platform (React Native/Flutter/etc.) and why. For desktop: Electron/Tauri/native and why. If there is no frontend (e.g., pure API/MCP server), state that explicitly and explain what consumes the API instead.]

## 3. Backend
[Language, framework, API style (REST/GraphQL/gRPC/JSON-RPC/MCP protocol/etc.), and how it's structured (see also Backend Schema doc for folder/API structure detail — this section covers *choice*, that document covers *shape*).]

## 4. Database
[Primary datastore(s) — relational, document, key-value, graph, vector — and why, given the data shape implied by the PRD's features. If multiple datastores are used (polyglot persistence), justify each one's role separately (e.g., "Postgres for transactional data; Redis for session cache; a vector store for embeddings" — and *why* each).]

## 5. Authentication
[Auth mechanism (session-based, JWT, OAuth2/OIDC), identity provider(s) if any (Auth0, Clerk, Firebase Auth, Cognito, custom), MFA approach if applicable, and how this maps to the roles defined in the PRD. Must be worded identically to how auth is described in the PRD, Application Flow, and Backend Schema.]

## 6. Storage
[File/object/media storage approach — cloud object storage (S3/GCS/Azure Blob), CDN strategy, upload handling, and any size/type constraints implied by the features.]

## 7. Infrastructure
[Hosting model (cloud provider, specific services, or self-hosted/on-prem), compute model (VMs, containers, serverless functions, managed platform), networking basics (VPC, load balancing) at the level of detail that matters for implementation planning — not a full infra runbook.]

## 8. Deployment
[Environments (dev/staging/prod or equivalent), deployment mechanism, release strategy (blue-green, rolling, canary, simple redeploy — pick what fits the project's risk profile), rollback approach.]

## 9. Monitoring
[What's observed in production and how — APM tool, uptime monitoring, error tracking, key metrics/dashboards. Scale this to project size: a solo MVP might just need error tracking + uptime pings; a banking platform needs much more.]

## 10. Logging
[Logging approach — structured vs. unstructured, log aggregation tool/service, retention policy, and anything sensitive that must NOT be logged (PII, secrets, payment data) — this last point matters disproportionately in regulated domains.]

## 11. CI/CD
[Pipeline tooling, what triggers builds/deploys, required checks before merge/deploy (tests, lint, security scan), and how this connects to the Deployment section above.]

## 12. Reasons for Technology Selection
[A table mapping each major choice above to the specific reason it was chosen for *this* project — not generic praise of the technology. Should reference back to specific NFRs, constraints, team context, or integration requirements from the PRD/discovery conversation.]

| Choice | Alternative(s) Considered | Reason Selected |
|--------|---------------------------|------------------|
| ... | ... | ... |
```

## Section-Writing Guidance

- **Every choice must trace back to a stated constraint, NFR, or explicit user preference** — not just "this is popular" or "this is what I'd normally pick." If the user specified a stack (e.g., "we're a Next.js/Postgres shop"), honor it and note that it was a given constraint rather than a chosen one.
- **Scale the document to the project.** A weekend MVP's Infrastructure section might be one paragraph ("Deploy frontend to Vercel, backend+DB to Railway, no separate staging environment needed at this scale"). A banking platform's needs real depth on network segmentation, encryption in transit/at rest, and audit infrastructure. Don't force either shape onto the wrong project.
- **AI/Agentic/MCP-specific additions**: when the project has an AI or agentic component, this document must also cover: the LLM provider(s) and model(s) chosen and why, prompt/context management approach, tool/function-calling architecture, evaluation/guardrail approach, and cost-control measures (rate limiting, token budgets, caching). For MCP servers specifically, cover transport (stdio/SSE/HTTP), the tool/resource/prompt surface being exposed, and auth model for MCP clients.
- **Don't let this document silently redefine the database** — if the Backend Schema document later needs a different datastore than what's declared here (e.g., realizes it needs a graph store for relationship queries), that's a Phase 5 validation failure requiring a targeted update to both documents, not a silent divergence.
