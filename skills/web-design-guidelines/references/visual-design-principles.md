# Visual design principles

This reference expands the visual quality expectations in `SKILL.md`.

## Composition checklist

Before implementation, consider:

- What is the primary focal point?
- What should the user notice first, second, and third?
- Is the content density appropriate for the product?
- Are related controls grouped together?
- Is there a clear grid and consistent alignment?
- Are page margins, column widths, and vertical rhythm intentional?
- Is whitespace being used to create hierarchy rather than leaving accidental gaps?
- Do cards, tables, and panels have a clear purpose?
- Is the page balanced without becoming monotonous?
- Does the composition still work at narrow widths?

## Dashboard quality

A dashboard should not default to a title and three generic cards. Depending on the product, consider:

- Navigation with active states and clear grouping.
- Contextual page header and primary action.
- Meaningful KPI summaries with comparison context.
- A main visualization with a useful time range or filter.
- Supporting breakdowns or secondary visualizations.
- A table or activity feed with realistic content.
- Search, filters, tabs, and useful empty states.
- Clear information hierarchy and responsive behavior.

Do not add all of these mechanically. Include what supports the dashboard's actual purpose.

## Avoid

- Generic template layouts without product-specific reasoning.
- Excessive cards and nested bordered containers.
- Random gradients, glassmorphism, shadows, or decorative blobs.
- Emoji used as interface icons.
- Placeholder text, repeated dummy rows, and meaningless metrics.
- Inconsistent radii, spacing, colors, and typography.
- Tiny, low-contrast labels.
- Desktop-only layouts.
- Decorative controls that appear interactive but do nothing.
- Unrequested global theme changes.

## Research access method

When a reference platform blocks direct HTTP fetching, do not stop at that result. Try the interactive browser available in the development environment, especially the VS Code integrated browser when it is accessible to the agent. Navigate the site as a user would, inspect real examples, and capture screenshots if supported. Do not bypass login, CAPTCHA, paywall, or other access controls. If the browser cannot be controlled by available tools, clearly report the limitation rather than fabricating research.

