# Visual Consistency Audit

## Why this matters

A page may have a reasonable layout but still feel unfinished because its components do not share a coherent visual language. Audit the screen as one product, not as independent components.

## Cross-component consistency

Review the complete screenshot and compare:

### Geometry
- Are content edges aligned to a shared grid?
- Do sections use consistent horizontal margins and gutters?
- Are similar cards and panels proportioned consistently?
- Are control heights and corner radii consistent?
- Are spacing values drawn from a small, repeatable scale?

### Surface treatment
- Are borders consistent in weight and contrast?
- Are shadows used with restraint and consistently?
- Do similar surfaces use compatible backgrounds?
- Are there too many nested bordered boxes?
- Does the page rely on a single visual language rather than mixing unrelated styles?

### Typography
- Is there a clear type scale?
- Are page title, section title, card title, body, label, and metadata roles distinguishable?
- Are small labels still readable?
- Are font weights and line heights consistent for equivalent roles?

### Controls and icons
- Do buttons of the same variant look and behave alike?
- Are input, select, chip, tab, and toolbar heights coherent?
- Are icon family, stroke, size, and alignment consistent?
- Are interactive states (hover, focus, active, disabled) designed systematically?

### Color and decoration
- Does the existing theme remain intact?
- Are gradients and accent colors purposeful and restrained?
- Does decoration support the focal point, or compete with it?
- Are colors used consistently for the same meaning?

## State-aware design

The layout must reflect the actual state of the data.

For an empty collection:
- Explain what belongs here.
- Provide one obvious primary action.
- Use an illustration only when it adds clarity or personality.
- Keep the empty-state region proportionate to the content and viewport.
- Avoid huge empty bordered containers with a small centered message.
- Hide or disable controls that have no useful function until content exists.
- Do not display populated-state metrics or filters with invented relevance.

For populated, loading, and error states, preserve the same layout language while changing only what the state requires.

## Screenshot audit method

1. Capture the full initial viewport.
2. Identify three to five repeated component types (for example: buttons, cards, section headings, inputs, navigation items).
3. Compare equivalent instances side by side.
4. Note inconsistencies in geometry, typography, surface, and icon treatment.
5. Fix shared component styles or tokens where appropriate, without changing the global theme unnecessarily.
6. Capture another screenshot and verify the page feels like one coherent system.

## Example diagnosis

Weak: The hero uses a strong multi-color gradient, the project area is a huge white bordered panel, and the empty-state CTA is a tiny standalone card. Each part may render correctly, but their visual weights and surface treatments do not form a coherent system.

Better: Establish a consistent page grid and surface hierarchy, reduce decorative competition, size the empty-state area to its purpose, and use the same component language for the creation prompt, section controls, and project action.

