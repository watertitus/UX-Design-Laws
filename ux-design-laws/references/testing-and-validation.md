# Testing and validation

## Baseline and verification method

1. Identify project commands and test infrastructure; run relevant lint/typecheck/build/tests before and after edits where feasible. Record exact commands and real results; do not bypass failures.
2. Use rendered preview/browser/device when available. Capture same viewport, fixture, role, route, theme and state before and after. Compare against the original task and acceptance criteria, not a subjective screenshot alone.
3. Test affected shared components and representative consumers. Run code and inspect behavior where possible, not merely class names or visual mockups. For code-only access, distinguish source inspection from executed or rendered tests.
4. Work in an authorised development/test context with safe fixtures; no live applicant/medical/payment data, real message delivery, irreversible operations or production mutations.
5. Use applicable viewport sizes (e.g. 320/375 CSS px narrow web, 768 tablet, 1024/1440 desktop; use product's actual breakpoints and device needs). Test supported light/dark modes, zoom/reflow, long labels, empty and dense content, input with keyboard and touch/pointer, role permissions and relevant locales.
6. Exercise each relevant state: initial, populated, empty, hover/focus, disabled, pending, validation/error, retry, partial success, confirmed success, navigation back and refresh. Check loading state and focus are not hidden by sticky elements.
7. Recheck law-by-law with audit checklist. Record PASS/FAIL/N/A/UNVERIFIED for UX findings and PASS/FAIL/BLOCKED/NOT RUN/N/A for test assertions. Include evidence or reason for exceptions/limitations.

## Representative acceptance scenarios (adapt to actual functionality)

| Journey | Exercise | Acceptance |
| --- | --- | --- |
| Navigate between dashboard sections | Follow links, deep-link, Back, resize, change role in test fixtures. | Correct page/active state, discoverable navigation, existing route and permissions preserved. |
| Review a dense table | Search, filter, sort, inspect row, use keyboard and narrow screen. | Recoverable state, no lost operations or fields; effective hit areas, no accidental adjacent clicks. |
| Complete a long form | Enter required/optional/conditional values, induce errors, navigate Back, refresh or resume if supported, submit. | Correct existing validation, no silent data loss, accurate step status, server-confirmed completion. |
| Install or migrate | Simulate success/failure/pending and retry, slow response, reload, already-completed/partial state in a sandbox or test fixture. | UI reflects real backend state rather than elapsed animation, no duplicate execution, gating and rollback/error behavior preserved. |
| Perform a destructive operation | Confirm/cancel in safe test data; exercise permission checks and stale states. | Consequences clear; no operation without required confirmation or authority; no false deletion success. |
| Receive a completion screen | Verify real durable result, next action, safe refresh and failed response. | Correct status wording and working next steps, no synthetic receipt or false success. |
| Accessibility | Keyboard traversal, focus in/out of dialogs, screen reader if available, contrast and target measurement, reduced motion. | Operable and readable in supported input modes; limitations recorded. |

## Performance and usability evidence

- Define metric, scenario, device/CPU/network profile, build type, realistic fixture and number of runs before comparison. Measure representative repeated interactions with available profiling/browser tools; retain variability rather than cherry-picking one run.
- Separate click-to-visible-feedback from network/computation-to-confirmed-result, navigation/readiness and visual stability. A historical Doherty-style reference (~400 ms) is a useful prompt to minimise perceived delay, not an absolute completion SLA and not the definition of a modern web performance metric.
- Use current applicable web performance metrics and tools, verify their definitions if making standards-based claims. A loading skeleton alone is not a performance improvement. Never manufacture results when profiling is unavailable.
- When user research is available, compare task success, error frequency, time/effort, observed friction, accessibility and satisfaction with representative users. Avoid claiming psychological effects, conversion or business impact were measured unless actually tested; label expected gains as hypotheses.

## Release and reporting

- No claim of readiness if critical in-scope regressions remain, required controls stop working, sensitive data is exposed, status is deceptive, or accessibility prevents core tasks. Fix or escalate with evidence and explicitly separate blockers from pre-existing findings.
- Review diff for scope and unwanted changes in security, API, data, route, validation, integrations, brand, translations and required workflow. Check no fake interactions or data placeholders leaked into production code.
- Summarise outcome: implemented changes with file/route references; law(s) addressed and verified exceptions; preserved business rules; actual test commands/results; before/after evidence if available; remaining issues or blocked/unverified coverage. For an audit-only task provide recommendations and acceptance tests without edits.
- Do not claim a whole product is compliant based on a sample or that an agent audit substitutes for user testing or a comprehensive accessibility evaluation.
