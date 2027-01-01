# Design Judgment

## Purpose

Design judgment is the ability to recognize whether a screen is visually successful and to explain why. It is not the same as knowing CSS, using a component library, or following a checklist.

The agent must act as both:
- a product designer who understands hierarchy, composition, visual rhythm, and user attention; and
- a frontend engineer who can realize that design faithfully.

A page is not good merely because it uses modern technologies, has many components, or compiles successfully.

## Build visual literacy

Before designing an unfamiliar kind of screen, study high-quality examples from the approved reference sources and mature real-world products. Look for the underlying decisions, not superficial trends.

Study:
- How the page establishes a focal point.
- How navigation, page title, actions, and content relate.
- How much information is visible at once.
- How whitespace separates groups and creates rhythm.
- How typography establishes hierarchy.
- How grids, alignment, and proportions make the page feel intentional.
- How components are repeated without making the page monotonous.
- How details such as dividers, borders, shadows, and radii support rather than dominate the composition.

Do not assume that a fashionable style is automatically appropriate. Choose a visual direction that fits the product, audience, content, and reference.

## Five dimensions of visual quality

Evaluate the interface across these dimensions:

1. **Composition:** Is the page balanced? Are the proportions, alignment, spacing, and distribution of content intentional? Does the layout use the available viewport effectively?
2. **Hierarchy:** Is it immediately clear what matters most? Do typography, placement, scale, and grouping guide the eye in a sensible order?
3. **Sophistication:** Does the result feel considered and professionally art-directed rather than like a default scaffold or generic template?
4. **Coherence:** Do all sections, components, icons, images, and interaction states feel like parts of the same product?
5. **Intentionality:** Does each visible element and each meaningful empty area serve a purpose? Is anything present merely to fill space?

A strong result does not need to be visually loud. Minimalism is successful when it is deliberate, balanced, and supported by strong typography, spacing, and composition. Empty space is not automatically elegant; it must create focus, breathing room, or hierarchy.

## Composition before decoration

When a screen feels weak, diagnose the structure before changing colors or adding decoration.

Use this order:
1. Page silhouette and overall layout.
2. Major regions, grid, widths, and proportions.
3. Content density and grouping.
4. Alignment and spacing rhythm.
5. Hierarchy and typography.
6. Component sizing and detail.
7. Color, borders, shadows, and decorative treatment.

Do not try to rescue a weak composition with gradients, shadows, bright colors, extra cards, or animation.

## Anti-patterns

Recognize and correct these patterns when they appear:

- A small cluster of content stranded in a huge viewport without a deliberate reason.
- Large unused areas caused by an underdeveloped page rather than intentional whitespace.
- Generic cards added simply to occupy space.
- A dashboard made entirely of interchangeable KPI cards.
- A page that looks like a CRUD scaffold or default component demo.
- Excessive borders and nested containers around every element.
- Inconsistent alignment, arbitrary spacing, and unrelated component sizes.
- Weak hierarchy where every heading, card, and action competes equally.
- Tiny content and controls surrounded by disproportionate empty space.
- Repeated placeholder rows, meaningless metrics, or content that does not fit the product.
- Decorative effects that add noise but no hierarchy or meaning.
- Unrequested theme changes used to disguise structural problems.
- A page that copies the broad arrangement of a reference but misses its visual rhythm, proportions, and detail.

Do not assume every empty area is a defect. Determine whether it is purposeful by checking the page's balance, focal point, and content needs.

## Dashboard-specific judgment

Do not default to a title followed by three generic statistic cards. A dashboard should communicate the product's purpose and the user's next useful action.

Consider the appropriate combination of:
- Navigation and clear active state.
- Page context, title, description, and primary action.
- Key metrics with meaningful comparisons.
- A dominant visualization or primary content region.
- Supporting breakdowns, recent activity, or operational queues.
- Tables and filters where the domain needs them.
- Useful empty and first-use states.

Choose the composition based on the domain. Do not add every pattern mechanically. A finance dashboard, project workspace, CRM, analytics product, and personal productivity tool should not all look like the same template.

## Critique with reasons

Avoid vague judgments such as "make it more modern" or "add polish." State:
- What specifically feels weak.
- Where it occurs.
- Why it harms hierarchy, balance, clarity, or coherence.
- Which change is likely to improve it.
- What should remain unchanged.

Prefer a few high-impact corrections over many arbitrary micro-adjustments.

## Default direction: polished modern SaaS

When the user has not specified a different style, use a polished modern SaaS sensibility: content-rich but organized layouts, clear hierarchy, carefully composed cards and data regions, subtle existing theme colors, refined typography, and consistent spacing. Avoid both empty minimalism and clutter. This is a baseline, not a template; the product's domain and user references take precedence.

## Page Composition Integrity

Judge the whole viewport as one composition:
- Is there a coherent grid, content width, and alignment system?
- Are the major regions proportionate and spatially related?
- Is important content distributed intentionally, or stranded in one corner?
- Are large containers justified by their content?
- Does whitespace create focus and rhythm, or merely reveal missing composition?
- Does the first viewport communicate the page's purpose and primary action?
- Does the page remain balanced from top to bottom?
- Are components composed into a product experience, rather than merely placed beside one another?

Do not add sections or widgets just to fill blank space. Fix the underlying layout, grouping, and proportions first. A screenshot of the complete initial viewport is required for this judgment.

