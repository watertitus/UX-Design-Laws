# Design audit checklist

Use at the start and end of an audit. Scope to actual requested tasks. Distinguish observed defects from hypotheses. For a whole-product audit reconcile user-visible entry points with route registries, variants and roles; record untested screens, not assumed coverage.

## Inventory

Record route/component, user role, task, primary action, entry and exit, required business gates, relevant viewport/theme, data dependencies, and applicable states. Use realistic privacy-safe fixtures. For new projects make a proposed inventory; for existing projects compare baseline and result.

## Evaluate all nine

| ID / Law | Evidence to inspect | Pass condition when applicable |
| --- | --- | --- |
| UX01 Jakob | Navigation labels, locations, component semantics, active/back behavior, cross-route consistency. | Familiar and consistent patterns with clear cues for justified exceptions. |
| UX02 Hick | Action prominence, menu grouping, choice count/complexity, search/filter and advanced options. | Users can find the right choice without unnecessary decision friction; other needed choices remain discoverable. |
| UX03 Fitts | Interactive DOM/native hit areas, spacing, sticky bars, touch/keyboard paths. | Reachable, measurable, non-overlapping targets; no accidental or inaccessible actions. |
| UX04 Von Restorff | CTA hierarchy, alerts, selection, semantic colours and competing decoration. | Important action/status identifiable with restrained contrast and non-colour cues. |
| UX05 Doherty | Slow interactions, pending/error/empty, layout stability, duplicate actions. | Timely truthful acknowledgment, stable comprehensible states, safe recovery and confirmed completion. |
| UX06 Miller | Forms, long lists, cross-step recall, repeated entry, labels, summaries. | Meaningful grouping and context without information loss or forced arbitrary step counts. |
| UX07 Goal-gradient | Stepper, milestones, counts, underlying states, optional stages, reload. | Accurate current/remaining work, actual state across reload/retry, no artificial progress. |
| UX08 Aesthetic-usability | Typography, layout, tokens, visual noise, theme, content overflow. | Clear, coherent, brand-consistent design with access and usability independently checked. |
| UX09 Peak-end | Highest-friction moments, error recovery, receipt/confirmation, downstream routing. | Actual result understood, actionable next steps and appropriate recovery. |

Mark each row PASS, FAIL, N/A (reason), or UNVERIFIED (missing evidence) for each relevant journey. Avoid treating every law as requiring a UI feature: a static information page need not have a progress bar or a completion screen.

## Cross-cutting checks

- Accessibility: semantics, labels, keyboard/focus, touch, contrast, status, reflow, reduced motion.
- Functionality: API/data contracts, role gates, validation, required steps, state persistence and redirects.
- Content: no fabricated data, identity, testimonials or claims; no redundant instructions, decoration or broken controls.
- Responsive: long labels, empty states, real dense data, themes, zoom, orientation, touch targets.
- Ethics: no deceptive defaults, hide-the-cancel, manufactured urgency, progress inflation or compromised consent.

## Finding record

Use one record per distinct issue, tag multiple laws when relevant:
```text
ID:
Route/component | role | task | viewport/state:
Law(s):
Evidence (before screenshot/test/code location/metric):
User impact and confidence:
Priority:
Proposed or implemented change:
Protected behavior / regression risk:
Acceptance test:
Status and evidence after:
```

Prioritise:
- **P0:** blocked critical task, unsafe/misleading state, access/security/compliance issue or data loss. Stop before claiming readiness; preserve state and request any necessary approval for business changes.
- **P1:** core journey friction, unusable touch/keyboard path, important accessibility failure, confusing validation or status.
- **P2:** secondary journey, consistency, performance/polish and token issues with demonstrable impact.
- **P3:** optional experimentation; validate with research if useful.
Group fixes by shared source; use an incremental plan and verify the riskiest paths first. Never invent a numerical usability/compliance score.
