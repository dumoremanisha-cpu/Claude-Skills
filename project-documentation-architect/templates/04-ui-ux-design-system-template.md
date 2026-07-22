# Template: 04 — UI/UX Design System

Write to `docs/architecture/04-UI-UX-Design-System.md`. Every screen named in the Application Flow document must have a corresponding entry here. Every data-bearing element described here must map to a backend entity/field in the Backend Schema document — that mapping is what Phase 5 validation checks between these two documents.

For non-visual products (headless APIs, MCP servers with no UI), state that explicitly at the top of the document, cover only the sections that still apply (e.g., error/notification conventions for API responses, CLI output formatting if relevant), and skip the rest rather than inventing a UI that doesn't exist.

---

## Required Structure

```markdown
# UI/UX Design System — [Project Name]

## 1. Design Principles
[3-6 principles that will guide every UI decision, specific to this product — not generic ("clean and modern"). E.g., "Optimize for one-handed mobile use during warehouse picking" or "Every screen must be usable by someone under time pressure in a clinical setting — minimize clicks to the critical action." Principles should be falsifiable: a reviewer should be able to look at a screen and say whether it upholds a given principle.]

## 2. Typography
[Font family/families, a defined type scale (e.g., H1–H6, body, caption, label) with size/weight/line-height per level, and usage rules (what each level is for).]

## 3. Colors
[A defined palette: primary, secondary, neutral/grayscale, and semantic colors (success, warning, error, info), each with a hex/token value and its usage rule. Include light/dark mode values if applicable. Reference contrast/accessibility requirements from Section 13.]

## 4. Spacing
[The spacing scale/grid (e.g., 4px or 8px base unit with a defined multiplier scale) and rules for its application (padding, margin, gap conventions).]

## 5. Buttons
[Variants (primary, secondary, tertiary/ghost, destructive), states (default, hover, active, disabled, loading), and sizing options. Specify what triggers each variant's use.]

## 6. Inputs
[Field types used (text, select, date, file upload, etc.), states (default, focus, filled, disabled, error), label/placeholder/helper-text conventions.]

## 7. Cards
[Structure and usage — when content is presented as a card vs. a table row vs. a list item, and the card's anatomy (header/body/footer/actions).]

## 8. Dialogs
[Modal/dialog usage rules — when a modal is appropriate vs. a full page vs. a drawer/sheet, sizing conventions, and confirmation-dialog rules for destructive actions.]

## 9. Tables
[Conventions for tabular data — sorting, filtering, pagination vs. infinite scroll, row actions, bulk actions, empty/loading states specific to tables, responsive behavior on narrow viewports.]

## 10. Forms
[Layout conventions (single vs. multi-column), grouping/section conventions, multi-step form patterns if used, save/autosave behavior, and how forms connect to Section 11 (Validation).]

## 11. Validation
[Client-side vs. server-side validation split, timing (on blur, on submit, live), error message tone/placement conventions, and how validation errors surface for async/server-side failures.]

## 12. Responsive Design
[Breakpoints used, and the layout strategy at each (not just "it resizes" — specify what actually changes: nav collapses to a hamburger below X px, table becomes stacked cards below Y px, etc.). For mobile-native apps, cover platform-specific conventions (iOS vs. Android) instead of web breakpoints.]

## 13. Accessibility
[Target conformance level (e.g., WCAG 2.1 AA), and the specific commitments that follow from it: keyboard navigability, focus management, color contrast minimums, screen-reader labeling conventions (ARIA usage), reduced-motion support. Scale rigor to domain — healthcare/government/enterprise contexts should default to AA minimum even if not explicitly requested; flag this as a clarification if the domain suggests it but the user hasn't confirmed.]

## 14. Loading States
[What the user sees during data fetches/mutations at each relevant scale — skeleton screens vs. spinners vs. inline indicators, and the rule for which to use when (e.g., skeletons for initial page load, inline spinners for in-place actions).]

## 15. Empty States
[What's shown when a list/dashboard/search has no data — and specifically, whether it differs between "no data yet" (onboarding opportunity, often with a call-to-action) vs. "no results for this filter" (should suggest adjusting the filter, not the same message as zero-data).]

## 16. Error States
[Presentation for recoverable errors (inline, retry available) vs. unrecoverable errors (full-page/blocking, e.g., 404/500-equivalent) vs. permission errors, matched to the Exception Flow section of the Application Flow document.]

## 17. Notifications
[In-app notification/toast conventions — placement, duration, dismissibility, severity levels (success/info/warning/error) and their visual treatment. Must align with the Notification Flow section of the Application Flow document for which events actually trigger a notification.]
```

## Section-Writing Guidance

- **Every screen from the Application Flow's Screen Flow section needs a home here** — either its own subsection under a "Key Screens" appendix you add if useful, or clearly covered by the component-level sections above. Don't leave a named screen undiscussed.
- **Be concrete with values**, not just categories: real hex codes or token names, real pixel/rem values, real breakpoints. "Use a consistent color palette" is not implementable; "Primary `#2563EB`, Success `#16A34A`, Error `#DC2626`" is.
- **Empty/Error/Loading states are frequently the most under-specified part of real designs** and disproportionately affect perceived quality — do not shortchange these three sections relative to Buttons/Inputs, which teams usually get right anyway without help.
