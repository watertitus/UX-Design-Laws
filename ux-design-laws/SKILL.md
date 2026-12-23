---
name: ux-design-laws
description: Apply, audit, implement and verify nine UX design laws in new and existing websites, web and mobile apps, SaaS, dashboards, admin portals, forms, onboarding and installation wizards. Use when asked to improve usability, user journeys, layout, navigation, cognitive load, visual hierarchy, interaction feedback, progress, completion experiences or design quality; detect and fix evidence-backed UX violations while preserving brand, business logic, data, permissions and functionality. Framework-independent; supports audit-only and implementation workflows.
---

# UX Design Laws

Build interfaces that help real users complete real tasks. Use the nine laws as complementary design heuristics, not absolute rules, aesthetic mandates or guarantees of conversion. Inspect all nine in the requested scope; implement only applicable evidence-backed improvements. Do not turn usability into a decorative redesign or engagement manipulation.

## 1. Determine scope and baseline

- Determine mode: **audit and fix** by default for authorised existing code; **design/build** for new projects; **audit only** if explicitly requested or no editable source/permission is available. A URL, screenshot or Figma reference alone does not authorise editing or deployment.
- Read project instructions, route and component structure, current design tokens, accessibility conventions, tests, user roles, task flows, existing UI and integrations. Respect user changes. Define primary tasks, entry/exit points, devices, realistic content, and required states; ask only if consequential details cannot be discovered.
- Inspect actual rendered screens and relevant interactions when available; include desktop and narrow mobile, supported themes, realistic data and relevant roles. Capture privacy-safe baseline evidence. If only source or static designs are available, say so; do not infer working interactions from screenshots.
- Establish constraints to preserve: approved branding, existing stack, routes, authentication/authorisation, role boundaries, data/API contracts, validation, payment/consent/compliance gates, accessibility, locale, real content and user state. Treat the project's domain-specific skill as authoritative for its domain; use the nine laws to strengthen that workflow. Complement anti-slop skills rather than duplicating their work.
- Baseline available relevant tests/build and record pre-existing failures. Never submit real transactions, change production data, or deploy without explicit authorisation.

## 2. Apply the nine laws

Read [nine-ux-laws](references/nine-ux-laws.md). Use the following decision rules on every relevant screen/journey, not a blanket requirement for nine modifications per screen.

| Law | Verify and implement |
| --- | --- |
| Jakob's Law | Familiar semantics, consistent controls and navigation; align with platform and product conventions. |
| Hick's Law | Make the next decision clear; group/filter secondary choices without erasing necessary options. |
| Fitts's Law | Make targets reachable, adequately sized and separated for pointer/touch users; retain keyboard operation. |
| Von Restorff Effect | Emphasise the most useful action or critical information without competing highlights or colour-only meaning. |
| Doherty Threshold | Acknowledge interaction promptly; show true pending/error/success states; improve measured bottlenecks. |
| Miller's Law | Chunk information logically, externalise memory and preserve context; no arbitrary fixed item-count cap. |
| Goal-Gradient Effect | Reveal genuine progress, prerequisites and remaining work; allow safe resumption where the system supports it. |
| Aesthetic-Usability Effect | Use consistent tokens, aligned layout, legible type and purposeful visuals; test actual usability independently. |
| Peak-End Rule | Resolve friction at important moments and end with accurate confirmation, next steps or recovery. |

Record per law **PASS / FAIL / N/A / UNVERIFIED** with evidence and rationale. Form a finding with route/journey, user role/task, device/state, evidence, violated law(s), impact, priority, proposed fix, risk and acceptance check. De-duplicate related findings; do not invent violations, compliance percentages or benchmark scores.

Read [design-audit-checklist](references/design-audit-checklist.md) for coverage and prioritisation.

## 3. Design and implement

- Prioritise blocked tasks, data loss/security, inaccessible controls, misleading states and preventable errors; then decision friction, consistency, responsiveness and polish. Prefer the smallest coherent change with highest user value.
- Reuse design tokens, shared primitives and existing dependencies; change shared components only after checking affected consumers. Preserve established product identity and information density where it supports expert workflows. Avoid introducing a new framework, a dependency, or sweeping redesign unless requested/necessary and justified.
- Read [implementation-patterns](references/implementation-patterns.md) when building or modifying code/design. Map each fix to the task, evidence and acceptance check.
- Keep necessary features and labels discoverable; use progressive disclosure only where it aids comprehension. Never weaken validation, required disclosures, access control, safe confirmation or review steps for fewer clicks.
- Support accessible names, keyboard/focus order, readable contrast, semantic state, responsive reflow and reduced motion. Read [accessibility-standards](references/accessibility-standards.md) for checks and criteria. Never hide information or meaning behind colour, icons, animation or hover alone.
- Include only real states and actions. Use skeletons for known layout, indeterminate indicators for unknown duration, measured progress for known work; preserve entered data on error where safe. Disable duplicate requests while pending or use appropriate idempotency; do not show committed success until server confirmation. Honour actual server stages; do not fake progress, preselect costly choices or use manipulative urgency.
- Work in small increments along the highest-value journey, testing each increment. Preserve functionality while improving presentation; explicitly surface any incompatibility requiring a business-rule or backend change rather than silently making it.

## 4. Verify and deliver

Read [testing-and-validation](references/testing-and-validation.md). Repeat original tasks and audit all nine applicable laws, comparing source and rendered results against the baseline. Verify responsive widths, input modes, relevant roles, loading/empty/error/success and long-content states; run available project lint, typecheck, build and relevant tests. Fix regressions before proceeding.

Use actual measurements for performance improvement claims. Evaluate a target's hit area, contrast and behaviour rather than only its class name. If no browser or device is available, record verification as blocked/partial; never claim visual or usability testing was run.

Deliver concise results: affected screens and code, findings and implemented fixes by law, preserved functionality, tests with results/evidence, exceptions or tradeoffs, and unverified/remaining items. In audit-only mode leave code unchanged and provide prioritised implementable recommendations. Do not claim full compliance or improved conversion based on heuristics alone.

## References

- [Nine UX laws](references/nine-ux-laws.md): principle, detection, implementation, acceptance and exceptions for each.
- [Implementation patterns](references/implementation-patterns.md): navigation, forms, dashboard, async UI, progress, completion, and design system.
- [Accessibility standards](references/accessibility-standards.md): practical WCAG-aligned web checks and platform caveats.
- [Design audit checklist](references/design-audit-checklist.md): inventory, finding schema and law-by-law review.
- [Testing and validation](references/testing-and-validation.md): pre/post checks, scenarios, metrics, release guardrails and reporting.
