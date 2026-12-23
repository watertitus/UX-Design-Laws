# UX Design Laws

A reusable coding-agent skill for applying nine UX design principles to new and existing websites, web apps, mobile apps, dashboards, admin portals and multistep workflows.

## What it does

- Audits user journeys and identifies confirmed UX violations.
- Implements scoped, evidence-based fixes rather than merely suggesting improvements.
- Preserves branding, routes, API contracts, business rules and permissions.
- Checks accessibility, responsiveness, loading, error and completion states.
- Verifies changes and reports remaining issues and limitations.

## Nine design laws

1. Jakob's Law — familiar patterns
2. Hick's Law — clear decisions
3. Fitts's Law — reachable targets
4. Von Restorff Effect — deliberate emphasis
5. Doherty Threshold — responsive interaction
6. Miller's Law — meaningful grouping
7. Goal-Gradient Effect — truthful progress
8. Aesthetic-Usability Effect — coherent visual design
9. Peak-End Rule — meaningful completion

These are context-sensitive heuristics, not universal mandates or guarantees of usability. Accessibility and correct functionality take priority.

## Repository structure

```text
ux-design-laws/
  SKILL.md
  agents/openai.yaml
  assets/icon.svg
  references/
    nine-ux-laws.md
    implementation-patterns.md
    accessibility-standards.md
    design-audit-checklist.md
    testing-and-validation.md
```

## Installation

1. Clone or download this repository and extract its contents.
2. Copy the complete inner `ux-design-laws/` directory into the skills location supported by your coding agent, or import it using the agent's skill-installation flow.
3. Keep `SKILL.md` and its supporting folders together so that relative references resolve.
4. Verify the skill is recognised in your agent before starting a project. Agent-specific discovery paths and invocation syntax may vary.

For Codex, invoke the installed skill with `$ux-design-laws`.

## Example prompts

**Audit and fix an existing project**

> Use $ux-design-laws to audit and improve this application. Implement fixes for confirmed violations, preserve approved branding and existing functionality, and verify the changes.

**New project**

> Use $ux-design-laws throughout the design and implementation of this project. Apply all relevant laws, test the main user journeys, and document unverified cases.

**Audit only**

> Use $ux-design-laws to audit this application's onboarding and dashboard. Do not modify files; provide prioritised findings with evidence and acceptance checks.

## References

- [Nine UX laws and implementation guidance](ux-design-laws/references/nine-ux-laws.md)
- [Implementation patterns](ux-design-laws/references/implementation-patterns.md)
- [Accessibility checks](ux-design-laws/references/accessibility-standards.md)
- [Audit checklist](ux-design-laws/references/design-audit-checklist.md)
- [Testing and validation](ux-design-laws/references/testing-and-validation.md)
- [Laws of UX](https://lawsofux.com/laws/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

The skill's contents were structurally validated. It has not yet been evaluated against a live application; actual usability, accessibility and performance require project-specific testing.
