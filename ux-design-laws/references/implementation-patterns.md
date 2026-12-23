# Implementation patterns

Select patterns according to the real user journey, not an arbitrary visual style. Use framework-native primitives; the examples are behavioural specifications, not a reason to replace the project's components or architecture.

## Navigation and information architecture

**Laws:** Jakob, Hick, Miller, Fitts.

- Inventory current routes, user roles, permissions and frequent tasks. Group by user intent/domain, not internal database tables. Keep active section, page title, breadcrumb where useful, and Back/history coherent.
- On desktop choose appropriate sidebar/top navigation; on narrow screens adapt it with accessible disclosure and focus management. Keep key destinations discoverable; avoid hiding important features in ambiguous icons. Match the platform's keyboard and native back behavior.
- Retain URLs, deep links, role restrictions, route params and navigation restoration. Add search only if it helps a genuine discovery task; wire actual results, empty/error states and meaningful keyboard navigation.
- Preserve fast paths for expert users. A sidebar should not expand/collapse merely to animate.

## Admin dashboards, tables and settings

**Laws:** Hick, Jakob, Von Restorff, Fitts, Aesthetic-Usability.

- Determine the top questions and actions for each role. Present actionable metrics with real periods/units and data source; avoid decorative counts and metric duplication.
- Prefer tables for structured comparison, lists for scanning and cards only when independent content benefits. Preserve search, sort, filters, pagination, selected rows, details and export. Never substitute less capable faux controls.
- Put task-level primary actions beside the task heading or near relevant data; row-level actions belong at the row. Provide accessible names on icon buttons and non-color status text. Warn and confirm impactful actions as appropriate.
- Responsive tables may scroll within a labelled container or adapt to cards when relationships and all important data remain accessible. Account for sticky headings and actions with zoom and mobile scrolling.
- Settings: group related choices, use consistent controls and save behavior. Make unsaved changes, save outcome and recovery explicit. Do not silently toggle security or consent.

## Forms, onboarding, install and migration wizards

**Laws:** Miller, Hick, Goal-Gradient, Jakob, Peak-End.

- Use real form labels, concise hints and proper input types/autocomplete where safe. Order fields by task/dependency; distinguish required/optional, use appropriate conditional disclosure without silently dropping or misvalidating persisted values.
- Decide single screen vs sections vs wizard from task complexity, dependency and interruption risk. Short forms may stay on one page. Long dependent forms can have step labels, current position and review; maintain data over Back/error/resume according to product policy.
- Never remove required compliance or identity fields, verification, approval gates, explicit consent, submission review, security checks, or the ability to choose legitimate alternatives. Preserve server validation, required names/field IDs and data contracts.
- Handle validation inline and give actionable summary for multiple errors; scroll/focus appropriately, preserve all valid entries, re-evaluate conditional fields consistently. Do not move focus on every keystroke.
- Compute step status from authoritative saved/approved state. If an operation is underway show its actual stage; show completion only after successful response and durable state verification when needed. A migration installer must not claim success because a timeout animation ended.
- Keep Back/Cancel/Resume according to real capabilities. Support failures and retries without duplicate operations. Warn when exit is unsafe; only resume or cancel work if the actual system provides this functionality.

Illustrative state mapping (adapt rather than introduce a new app state machine):
```text
not_started -> editing -> submitting -> completed (confirmed)
                               |-> awaiting_approval (server says pending)
                               |-> failed -> editing/retry
```
Map different backend states explicitly. Do not introduce a client-only status that can override server authority. For background jobs, polling or push updates should follow the existing authorised endpoint; avoid secret or sensitive status detail.

## Async interactions and performance

**Laws:** Doherty, Fitts, Peak-End.

- Separate immediate tactile/visual acknowledgment from true completion. Keep existing loading, mutation, query and cancellation mechanisms; attach real state to visible indicators.
- Prevent unintended duplicate submits; keep accessible pending status while retaining useful navigation when safe. Resolve outdated responses and race conditions with the project's established request management.
- Choose feedback by duration and scope: immediate control state; inline pending for local operation; skeleton matching known layout for initial content; indeterminate process indicator for uncertain amount; determinate progress only from real total and completed units. Avoid a fake 0–100 timer.
- For long tasks show stage, known counts and contextual status, not fabricated ETA. Preserve task position on error; include retry only if safe. Announce important changes non-intrusively; do not announce every increment.
- Improve proven bottlenecks (render blocking, repeated fetches, unnecessary work, image size, unstable layout) according to profiling; use lazy-loading or caching where safe. Never hide an actual error with optimistic animations.
- Prefer CSS/native transitions for small changes; reuse installed motion library if present. Use restrained, purposeful transitions with reduced-motion alternative; do not block input, change business timing or use animations as the only status indicator.

## Action hierarchy and design system

**Laws:** Von Restorff, Aesthetic-Usability, Jakob, Fitts.

- Map colours to meanings (surface/text, accent, error/success/info, focus), not arbitrary per-card decoration. Check contrast of text, icons, control boundaries and states against their actual adjacent surface in every supported theme.
- Use approved typography/spacing/radius/elevation tokens; create consistent reusable primitives where gaps exist. Do not impose an unrelated palette, oversize every heading, or make all content card-based. Keep line lengths, spacing, and density appropriate to the task and screen.
- Prefer clear action verbs. Choose distinct visual emphasis for primary, secondary, quiet and destructive actions; retain accessible affordance and discoverability. Multiple actions may be equally meaningful when the task calls for them.
- Use real content and appropriate imagery; avoid gratuitous illustration, badges, icons, filler text, generic promotional claims or unverified user statistics. Maintain a distinct original design.
- For responsive changes, preserve reading order, keyboard tab sequence, table relationships, touch targets, active states, content and function at small widths. Adapt layout rather than hiding required information.

## Confirmation, errors and recovery

**Laws:** Peak-End, Goal-Gradient, Von Restorff, Doherty.

- Distinguish saved draft, submitted, sent, queued, approved and complete. Match wording to actual data state. If an email/job is queued, say queued; don't claim it was delivered or finished.
- Provide references, summary and next step only where useful and supported. Make actions such as view details, download, undo or return functional; no dead buttons.
- Show meaningful error type, relevant field or step, safe next action and support route if recovery is unavailable. Do not expose stack traces, secrets, sensitive applicant data or unnecessary technical detail.
- Avoid unnecessary celebrations for routine, serious or sensitive workflows. An appropriate calm confirmation is often better than animation.
- Confirm destructive or irreversible operations with clear consequences; offer undo where the underlying operation supports it. Do not bypass safety prompts in the name of reducing clicks.
