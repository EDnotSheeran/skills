# Visual Critique and Refinement

## Required critique loop

For every substantial interface, use this loop:

1. **Build the first complete visual pass.** Include the content and controls required by the agreed scope.
2. **Run the application.** Use the real browser and Playwright.
3. **Capture screenshots.** Capture at least a representative desktop size and relevant tablet/mobile sizes.
4. **Observe before editing.** Inspect the screenshot as a designer. Do not immediately start changing code.
5. **Compare.** Compare against the user's screenshot, selected references, and the visual plan.
6. **Write a short critique.** Identify the highest-impact visual issues with concrete evidence.
7. **Prioritize.** Fix composition and hierarchy before decoration and micro-details.
8. **Implement corrections.** Preserve the design system and avoid unrelated changes.
9. **Capture again.** Verify that the changes improved the result and did not break other viewports or interactions.
10. **Apply completion awareness.** Stop when the scope is complete and the quality bar is met; do not refine indefinitely.

## Screenshot critique template

For each review pass, answer:

- **First impression:** What does the eye notice first? Is that correct for this product?
- **Composition:** Are the major regions balanced and proportionate? Is content stranded or overcrowded?
- **Hierarchy:** Can a user scan the page and understand its structure quickly?
- **Density:** Is there enough meaningful content for the page's purpose without clutter?
- **Alignment and rhythm:** Do edges, baselines, gaps, and section spacing feel consistent?
- **Typography:** Are size, weight, line length, and contrast supporting the hierarchy?
- **Component coherence:** Do shadcn components look and behave consistently with the existing theme?
- **Assets:** Are images and SVGs relevant, polished, and correctly scaled?
- **Responsive behavior:** Does the layout adapt intentionally at the tested viewport?
- **Reference fidelity:** Which important visual characteristics of the reference have not yet been reproduced?

## Prioritization

Fix issues in this order unless the evidence suggests otherwise:

**P0 — Structural:** broken layout, missing major regions, wrong page proportions, serious overflow, unusable navigation.

**P1 — Composition:** weak focal point, poor balance, content too sparse or too crowded, unclear grouping, weak hierarchy.

**P2 — Consistency:** misalignment, uneven spacing, inconsistent component sizing, typography mismatch, inconsistent states.

**P3 — Finish:** subtle borders, shadows, icon sizing, transitions, small decorative details.

Do not spend time polishing P3 while P0 or P1 issues remain.

## Reference fidelity

When the user supplies a screenshot, compare at a similar viewport and consider:
- Content width and page margins.
- Sidebar and header proportions.
- Vertical position and scale of major content groups.
- Grid structure and relative card or panel sizes.
- Typography scale and line breaks.
- Density and whitespace.
- Component treatment and visual details.

Do not claim pixel-perfect fidelity unless it has actually been measured and verified. If content differs, preserve the reference's composition while adapting content appropriately.

## Keep the design system stable

A critique is not permission to alter the theme. First try to improve layout, spacing, grouping, component choice, and content hierarchy using the existing tokens. Only propose token changes if the current system demonstrably prevents a necessary outcome.

## Evidence-based reporting

At handoff, report what was actually inspected:
- Browser route and viewport sizes.
- Screenshots captured.
- Main interactions exercised.
- Visual defects corrected.
- Known issues that remain.

Never claim a screenshot comparison, browser check, or Playwright test was performed if it was not.

## Whole-page composition pass

In addition to inspecting individual components, inspect the entire initial viewport as a single composition. Explicitly assess:
- Page grid, max-width, margins, and alignment.
- Relative scale and position of the header, primary action area, metrics, content lists, and supporting regions.
- Whether the page is top-heavy, bottom-heavy, or unbalanced horizontally.
- Whether large blank areas are intentional.
- Whether any container is disproportionately large for its content.
- Whether the first viewport has a clear focal point and coherent reading order.

Do not solve imbalance by blindly adding more cards or content. First test alternative grouping, column proportions, max-widths, and vertical placement. Capture a fresh full-viewport screenshot after changes.



## Visual consistency pass

After composition is acceptable, inspect whether all parts of the page feel like one product:
- Compare equivalent buttons, inputs, chips, cards, headings, and navigation items.
- Check shared spacing, alignment, heights, radii, borders, shadows, typography, and icon sizing.
- Review gradients and decorative effects for visual competition.
- Check whether empty, populated, loading, and error states use the same visual language.
- Remove or disable controls that have no useful purpose in the current data state.
- Fix shared component patterns rather than applying isolated CSS patches to each instance.

A page is not finished when its sections look individually attractive but inconsistent when viewed together.
