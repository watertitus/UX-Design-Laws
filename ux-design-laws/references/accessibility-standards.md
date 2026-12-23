# Accessibility and inclusive design

For web work, target applicable WCAG 2.2 Level AA criteria unless the project specifies a stronger or different applicable standard. The rules below are a practical subset, not a conformance declaration. Primary source: W3C Web Content Accessibility Guidelines 2.2, https://www.w3.org/TR/WCAG22/ . Consult the full criteria, definitions, exceptions and current platform guidance when exact conformance is required. Native apps also need platform-specific accessibility APIs and current platform touch guidance rather than applying CSS pixels literally.

| Check | Practical acceptance |
| --- | --- |
| Text contrast (1.4.3) | Measure actual foreground/background combinations; generally 4.5:1 for ordinary text, 3:1 for qualifying large text, subject to WCAG exceptions. Test theme and state variations. |
| Non-text contrast (1.4.11) | Check meaningful visual UI and graphical indicators for the applicable 3:1 contrast requirement, including input states and essential boundaries. |
| Colour (1.4.1) | Use text, symbols with labels or other perceivable cues alongside colour for errors, success, statuses and selection. |
| Text resize and reflow (1.4.4, 1.4.10) | Support text resizing to 200% and vertical-reading reflow at 320 CSS px width where applicable; preserve functionality/content and allow necessary two-dimensional content to scroll within appropriate regions. |
| Keyboard and focus (2.1.1, 2.1.2, 2.4.3, 2.4.7, 2.4.11) | Operate actions via keyboard, logical focus order, visible indication, no trap, no entire obscuring of focused controls under sticky bars or dialogs. Restore dialog focus appropriately. |
| Pointer targets (2.5.8 AA) | Check a 24 x 24 CSS px effective hit area or permitted criterion exception (e.g. sufficient spacing, equivalent, inline, unmodified user-agent or essential presentation). For touch-heavy UI aim for 44 x 44 CSS px where practical; 44 x 44 is an enhanced AAA criterion (2.5.5), not a universal AA requirement. |
| Gestures and dragging (2.5.1, 2.5.7) | Supply single-pointer operation for complex gestures or drag interactions when applicable, unless essential or another criterion exception applies. |
| Semantics and labels (1.3.1, 2.4.6, 3.3.2, 4.1.2) | Use semantic headings, landmarks and controls; associate labels and errors programmatically. An accessible name, current role/state and keyboard behaviour must match visual affordance. |
| Errors and prevention (3.3.1, 3.3.3, 3.3.4) | Identify errors, provide corrections when known and safe; preserve appropriate checks, review, confirmation or reversibility for legal/financial/deletion-type actions. |
| Status feedback (4.1.3) | Make meaningful asynchronous status available to assistive tech without needlessly moving focus. Use semantic status/live regions thoughtfully; avoid noisy announcements. |
| Motion (good practice; 2.2.2, 2.3.1, 2.3.3 where applicable) | Honour reduced-motion settings, avoid flashing and distracting motion, provide pause controls as required. Disabling nonessential interaction animation is the enhanced AAA criterion 2.3.3. |

## Implementation checks

- Start with native controls; prefer real buttons for actions and real links for navigation. Use ARIA to supplement semantics when necessary, not as a substitute for operability.
- Labels must remain visible or reliably available when fields contain text; placeholders alone are not sufficient. Icon-only actions need accessible names; icons should not duplicate announcements.
- Ensure keyboard focus is visually distinct from hover. Avoid using positive tabindex to patch a broken order or globally removing focus outlines.
- For dialogs use correct modal semantics, appropriate focus entry and containment, Escape/close behaviour according to context, and return focus. Do not trap users in non-modal content.
- Mark pending states in an accessible non-disruptive way. For determinate progress, give a meaningful label and real value; indeterminate progress should not promise a numeric value.
- Respect reduced motion and allow task completion with animation disabled; loading, errors and success remain understandable without movement.
- Test real content with contrast tool/accessible tree if available, keyboard-only navigation, zoom/reflow, at least one screen-reader flow if available, and device-appropriate touch controls. Automated tools are useful for detection only. Record what was tested; do not certify full WCAG conformity without a comprehensive conformance evaluation.
