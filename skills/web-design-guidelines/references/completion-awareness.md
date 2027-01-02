# Completion Awareness

## Three distinct states

The agent must distinguish these states instead of treating "implemented" as synonymous with "done."

### 1. Unfinished

The agreed scope is not yet represented in the interface, important regions or states are missing, key controls are absent, or the implementation is visibly incomplete.

Examples:
- A requested dashboard contains only a title and a few placeholder cards.
- Important navigation or content sections are missing.
- Controls that appear interactive have no behavior and no intentional disabled state.
- The page has broken layout or major responsive failures.

Action: continue implementation.

### 2. Complete but visually weak

The requested elements are present, but the interface does not meet the visual quality bar.

Examples:
- All sections exist, but they are compressed into one corner of a large viewport.
- The hierarchy is unclear.
- The layout feels generic or accidental.
- Whitespace is excessive because the content composition is underdeveloped.
- The result does not meaningfully follow the user's reference.

Action: do not add unrelated features. Improve the composition, hierarchy, density, spacing, and visual coherence.

### 3. Complete and visually satisfactory

The agreed scope is represented, important states and interactions are present, the composition is intentional, the design system is respected, and browser validation has found no significant unresolved issue.

Action: stop and report completion.

## Scope is the stopping boundary

Do not confuse visual completeness with feature expansion.

Once the requested screen or flow is complete:
- Do not invent extra sections, widgets, navigation items, or features to make the page feel busier.
- Do not add backend functionality that was not requested.
- Do not keep changing the design simply to demonstrate activity.
- Do not broaden the product scope without asking.
- Focus remaining work on defects or quality gaps within the agreed scope.

## Quality gate

Before declaring completion, verify:

1. **Scope:** Are all requested parts present?
2. **Composition:** Is the page balanced and intentional at the target viewport?
3. **Hierarchy:** Is the most important information visually clear?
4. **Coherence:** Does the page follow the existing design system?
5. **Interactions:** Do visible controls have the agreed simulated or real behavior?
6. **Responsive:** Does the interface work at relevant screen sizes?
7. **Accessibility:** Are core semantic, keyboard, focus, and labeling expectations met?
8. **Validation:** Has the app been opened and inspected with Browser and Playwright?
9. **Regression:** Did the final refinements preserve other viewports and key interactions?

If a check cannot be performed, report the limitation honestly rather than silently treating it as passed.

## Avoid endless refinement

Visual quality is not an excuse for infinite iteration. Stop when:
- the scope is complete;
- no P0 or P1 visual issues remain;
- remaining issues are minor and do not materially reduce usability or visual quality; and
- required validation has been performed.

If a material design-direction decision remains ambiguous, ask the user rather than endlessly exploring alternatives.

## Completion report

Provide a concise handoff:
- What was completed.
- Which interactions are simulated and which are real.
- Which viewports and browser checks were performed.
- Any remaining known limitations.
- Whether the result is ready for the next implementation phase.
