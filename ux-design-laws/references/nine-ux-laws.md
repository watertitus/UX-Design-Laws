# Nine user-experience design laws

Apply these heuristics to improve task completion, not to optimise engagement at the expense of the user. Context, research, platform expectations and accessibility take priority over simplistic interpretations. The nine laws correspond to the supplied short design video; further conceptual reference: https://lawsofux.com/laws/ (principles paraphrased and expanded into implementation and verification guidance).

## 1. Jakob's Law — familiarity

- **Principle:** Users bring learned expectations from other products and from other screens in the current product.
- **Detect:** Inconsistent menu labels or locations, unusual back behavior, custom controls that imitate standard controls poorly, different meanings for identical icons, unfamiliar navigation without a clear reason.
- **Implement:** Reuse platform and product conventions (predictable navigation, recognizable links, meaningful labels, standard dialogs/forms); keep common patterns consistent across routes. Prefer actual semantic HTML or native controls. Retain deliberate, validated domain-specific behavior.
- **Verify:** Users can discover a common task, predict the next step, navigate back and identify the same action across affected screens; keyboard and touch semantics match expectations. No broken URLs or history.
- **Exception:** Novel interactions can be warranted by demonstrated user needs; provide clear cues and test them. Familiarity never means cloning another product's proprietary interface.

## 2. Hick's Law — decision complexity

- **Principle:** More numerous or complicated alternatives can increase decision effort.
- **Detect:** Unstructured option lists, equally prominent competing actions, verbose navigation, confusing settings, repetitive choices, overly complicated menus.
- **Implement:** Identify task-specific priority; provide a clear primary action when one exists, group equivalent options, use sensible defaults for reversible low-risk actions, search/filter large sets, disclose advanced controls as appropriate, give options meaningful labels.
- **Verify:** A realistic user can locate and choose the appropriate action without hunting; mandatory, alternate, cancel and expert operations remain visible or discoverable. Search and filter states work.
- **Exception:** Do not hide frequently used controls or required consent, remove alternatives, arbitrarily restrict choices or force artificial multi-step navigation. Dense comparison and expert tasks may need simultaneous options.

## 3. Fitts's Law — target acquisition

- **Principle:** Reaching targets depends on target size and travel distance, as well as the input context.
- **Detect:** Tiny icon hit areas, tightly spaced row actions, distant primary controls, inaccessible sticky actions or accidental activations.
- **Implement:** Enlarge actual clickable/touch area with padding/size; use spacing to prevent accidental taps. Put frequent actions near their context and consider mobile reach, safe areas and keyboard visibility. Use native elements with meaningful names. Distinguish destructive actions.
- **Verify:** Measure actual interactive bounds, not just icon size; tap/click with narrow and touch-like viewports, test keyboard and focus, ensure no overlap and no obscuring content. Use applicable accessibility criteria and platform guidance (see accessibility-standards.md).
- **Exception:** Compact desktop tables can preserve density with sufficient effective target areas, spacing and accessible alternate actions. Avoid giant controls or obstructive fixed bars for every action.

## 4. Von Restorff Effect — selective salience

- **Principle:** A distinctive item among similar items is easier to notice and may be more memorable.
- **Detect:** Every button looks primary, every statistic is highlighted, badges/colours compete, errors lack clear emphasis, important items disappear in equal-weight cards.
- **Implement:** Use relative hierarchy: typography, placement, space, contrast and restrained accent tokens; reserve prominence for key task actions and important warnings. Explain meaning in text/icons as well as colour.
- **Verify:** The priority action or warning is recognisable at a glance in both themes. Secondary actions remain accessible and warnings cannot be mistaken for success or decorative emphasis.
- **Exception:** Don't downplay emergency/security messages, exaggerate paid options, mislabel recommendations, or make destructive actions attractive at the expense of safety. Multiple primary actions can be justified in distinct sections/tasks.

## 5. Doherty Threshold — responsive interaction

- **Principle:** Short interaction cycles keep the user engaged with a task; ~400 ms is a historical rule of thumb, not an enforceable universal backend SLA.
- **Detect:** No response after click, frozen UI, unexplained spinners, layout jumps, repeated submissions, requests with no retry/error state, unnecessary animation that delays input.
- **Implement:** Make press/focus/pending state visible as soon as practical; yield to paint, reduce blocking work, avoid excessive request chains; load usable content progressively. Use reserved-layout skeletons only where useful and known, real progress when measurable, indeterminate status when not. Cache or prefetch safely. Optimistic UI is suitable only with clear provisional state and rollback for reversible low-risk actions.
- **Verify:** Measure input-to-feedback separately from request-to-confirmed-result under representative conditions; exercise slow network, errors, repeated taps and stale responses. No false success, data loss, layout jumps or repeated mutation requests.
- **Exception:** Long processes can be valid; acknowledge immediately and expose accurate status, safe cancellation/retry or return paths if supported. Do not pretend to shorten real work.

## 6. Miller's Law — working memory and chunking

- **Principle:** Working memory is limited; coherent chunks and persistent cues help users manage complexity.
- **Detect:** Long undifferentiated forms, hidden prerequisites, repeated entry, unexplained abbreviations, requiring recall of identifiers or prior steps, long lists without grouping.
- **Implement:** Group by meaningful tasks and sections; provide headings, relevant hints, recognition-friendly options, summaries, prefilling when authorised, and preserved form input. Use step sequences for genuinely dependent work or long novice workflows; keep useful context visible and make transitions reversible when allowed.
- **Verify:** Users can complete a realistic task without remembering details from previous pages, losing answers or re-entering known data unnecessarily. Validate summary, errors and Back/resume behavior.
- **Exception:** The popular seven-plus-or-minus-two formulation is not a UI maximum. Working memory varies with task and familiarity. Do not split a short form or hide simultaneous information simply to comply with a number.

## 7. Goal-Gradient Effect — truthful progress

- **Principle:** Visible proximity to a meaningful goal can encourage persistence.
- **Detect:** Onboarding with unclear remaining steps, progress resetting unexpectedly, all-or-nothing tasks, vague status, artificial completion percentages.
- **Implement:** Derive steps, statuses and prerequisites from actual domain state; label current, completed, pending, skipped, optional or blocked accurately. Show remaining work and save/resume only when implemented. For asynchronous processes use real measurable units or an indeterminate stage label.
- **Verify:** Progress matches stored progress after reload/back/retry; optional stages don't corrupt denominator; permission and sequence rules remain intact. Failed tasks remain incomplete and status cannot falsely imply success.
- **Exception:** Unknown duration or variable steps are fine; explain current stage instead of inventing time or percentages. No fake head start, gamification pressure or manipulative retention tactics.

## 8. Aesthetic-Usability Effect — perceived usability

- **Principle:** A coherent, attractive presentation can improve perception of ease; it does not prove that tasks are easier or more accessible.
- **Detect:** Inconsistent alignment, type, spacing, radius, contrast, decorative noise, visual congestion, poor mobile layouts, unmotivated gradients/shadows.
- **Implement:** Reuse tokens and typography scale, use meaningful grouping and whitespace, consistent component states, appropriate content density, brand-compatible colours and purposeful imagery. Remove filler, not information. Keep legible focus, labels and controls.
- **Verify:** Review rendered layouts with real data, long labels, narrow screens, themes and zoom. Check keyboard, contrast and task completion independently of appearance.
- **Exception:** Expert dashboards and lists can legitimately be dense. Do not conceal complexity or functional defects under visual polish; no single universal aesthetic or theme.

## 9. Peak-End Rule — key moments and completion

- **Principle:** Memorable high-impact moments (positive or negative) and endings can influence recollection of an experience.
- **Detect:** Painful handoffs, abrupt success screens, ambiguous saved/submitted state, repeated errors without recovery, unclear what happens next.
- **Implement:** Reduce the most consequential friction before adding delight. Use accurate plain-language confirmations, reference numbers/receipts if actually available, a summary or next action when useful, and recovery guidance for errors. Tailor warmth to the domain, including serious/sensitive workflows.
- **Verify:** Finish a representative journey, verify the durable result and next-step routing, reload or revisit confirmation safely, exercise failure and recovery. A success screen must not appear for a pending/failed operation.
- **Exception:** No gratuitous celebration or coercive prompts. Do not cover failures with pleasing animation or exaggerate results; the whole journey still matters.
