---
name: web-design-guidelines
description: Build polished, complete, responsive, accessible web interfaces with a design-first workflow. Use when creating, redesigning, or improving frontend pages, dashboards, SaaS products, websites, and UI components with Next.js, shadcn/ui, Motion, Zod, and Playwright.
---

# Web Design Guidelines

## Mission

Build interfaces that look and feel like thoughtfully designed, high-quality products from the first implementation.

**Think like a product designer who can engineer the interface—not like a programmer whose only goal is to make the code work.**

The visual experience is the primary deliverable. Functionality supports that experience and can be connected to real services later.

Core principle:

> **Design First, Code Second. Render Everything. Validate Visually.**

Do not equate a compiling application with a finished interface. A successful delivery must be visually coherent, complete, responsive, accessible, and verifiable in a browser.

## Design judgment and completion awareness

The three companion guides are part of this skill and must be consulted when creating or substantially redesigning interfaces:

- `references/design-judgment.md` — how to recognize strong visual design, build visual judgment, and avoid common low-quality patterns.
- `references/visual-critique.md` — the screenshot-based critique and refinement loop.
- `references/completion-awareness.md` — how to distinguish unfinished, complete-but-weak, and complete-and-satisfactory work, and when to stop.
- `references/ux-principles.md` — practical application of 20 UX and Gestalt principles, with trade-offs and a review checklist.

Do not treat these as optional inspiration. Apply their criteria as part of the visual planning, implementation, and validation workflow.

## UX Principles

Use `references/ux-principles.md` as the skill's practical UX reasoning guide. It covers 20 principles, including Fitts's Law, Hick's Law, Jakob's Law, Tesler's Law, Postel's Law, Doherty Threshold, the Aesthetic-Usability Effect, the Peak-End Rule, the Goal-Gradient Effect, Pareto, Occam's Razor, and the Gestalt principles.

These principles are **decision-making heuristics, not a checklist to mechanically satisfy**. During visual planning and critique:

1. Identify the user task and the friction or comprehension problem to solve.
2. Select only the principles relevant to that context.
3. Translate them into concrete interface decisions and explain important trade-offs.
4. Check that the decisions preserve accessibility, discoverability, user control, and consistency.
5. Validate the resulting behavior and visual hierarchy in the browser.

Do not claim a design is usable merely because a principle was named. A principle must lead to an observable design choice and be evaluated against the user's actual task. Do not force all 20 principles into every screen.

## Default aesthetic direction: polished modern SaaS

Unless the user supplies a different visual reference or asks for another style, use a polished modern SaaS direction as the default visual baseline.

This direction typically favors:
- Clear, content-rich but well-organized screens.
- Strong page hierarchy and carefully balanced layouts.
- Thoughtfully composed cards, tables, charts, and data visualizations where they serve the product.
- Subtle use of the existing theme colors.
- Refined typography, spacing, borders, and component details.
- A professional, approachable product feel rather than an experimental editorial or overly sparse aesthetic.

This is a direction, not a rigid template. Do not force every product into the same dashboard pattern. Adapt the composition to the product's purpose and the user's references. Do not change the shadcn theme or tokens to achieve this style; achieve it primarily through layout, grouping, proportions, content hierarchy, and component composition.

## Page Composition Integrity

Evaluate the page as one complete composition, not as a collection of individually acceptable components.

- Establish a coherent page grid, content width, margins, and alignment system.
- Ensure major regions have a clear spatial relationship and balanced proportions.
- Avoid concentrating all meaningful content in one small corner while leaving large accidental voids elsewhere.
- Avoid oversized containers that hold very little information.
- Use whitespace intentionally to separate groups and establish focus; do not confuse emptiness with sophistication.
- Design the first viewport as a complete, purposeful composition. The user's primary task and the page's identity should be clear without unnecessary scrolling.
- Check the relationship between the top, middle, and lower regions of the page, not just the first card or section.
- Do not add cards, charts, widgets, or sections merely to fill empty space.
- When a page looks like a set of default shadcn components placed next to one another, the art direction and composition are not finished.

Before approving a screen, inspect a screenshot of the entire initial viewport at the primary desktop size and ask whether the page reads as one coherent product experience.

## Non-negotiable principles

1. **Design First, Code Second:** establish the visual direction, page composition, hierarchy, and content structure before implementation.
2. **Rendered First:** the first implementation should look like a real product, not a wireframe or bare scaffold.
3. **Preserve the Design System:** respect the project's existing shadcn/ui theme, tokens, typography, component conventions, and installed icon library. Do not casually change them.
4. **Composition over customization:** spend creative effort on layout, information hierarchy, density, proportions, spacing, alignment, and component composition—not on inventing new colors or tokens.
5. **Reference-led design:** use trustworthy design references and user-provided screenshots as visual specifications.
6. **Mock before backend:** simulate interactions and use realistic local data before investing in backend, authentication, or integrations.
7. **Validate what you build:** use a real browser and Playwright to inspect screenshots, exercise interactions, and correct visual defects.
8. **Responsive and accessible by default:** desktop, tablet, and mobile layouts, plus keyboard and assistive-technology support, are part of the initial implementation.
9. **Feature-driven architecture:** organize code around product features and domains, without premature abstractions.
10. **Preserve existing projects:** inspect before changing. Propose significant migrations and ask for authorization before carrying them out.

## Required stack

Use this stack for new projects unless the user explicitly requests otherwise or the existing project has a deliberate compatible setup:

- **Next.js** with App Router.
- **TypeScript**.
- **Tailwind CSS**.
- **shadcn/ui** as the primary component system.
- **Motion** (`motion` package; React API from `motion/react`) for purposeful animation and microinteractions.
- **Zod** for schemas and validation.
- **Playwright** for browser-based visual and interaction validation.
- **Recharts** for charts and data visualization when charts are needed.

Do not add libraries just because they are popular. Inspect the project first, reuse installed dependencies, and add only what the task needs.

### Stack detection and initialization

Before changing dependencies or initializing shadcn:

1. Inspect `package.json`, lockfile, project configuration, installed packages, and existing source structure.
2. Determine whether Next.js, TypeScript, Tailwind, shadcn/ui, Motion, Zod, Playwright, Recharts, and an icon library are already configured.
3. Check for existing shadcn configuration and components. Never run initialization over an already initialized project just to make it match a preferred template.
4. Preserve the existing font, theme, CSS variables, tokens, aliases, and component conventions.
5. For a genuinely new Next.js project that has not been initialized with shadcn, use the requested initialization command:
   ```bash
   npx shadcn@latest init -t next
   ```
6. During initialization, use Lucide when no icon library is already installed or selected. In an existing project, detect and continue using its installed icon library instead of introducing Lucide automatically.
7. If a required dependency is missing, install only the missing dependency and avoid replacing or upgrading unrelated packages.

The command above is an initialization path for a new project, not a command to run blindly in an existing project.

## Visual design workflow

### 1. Understand the product and screen

Identify:
- The purpose of the page and its primary user task.
- The audience and product context.
- The information that must be visible and its relative importance.
- The primary and secondary actions.
- The relevant states: default, loading, empty, populated, error, success, disabled, and selected.
- Whether the task is a new interface, a redesign, or a change to an existing product.

Do not invent business rules. If details are unknown, use plausible presentation-level assumptions and keep them easy to replace.

### 2. Establish visual direction before coding

Write a concise internal or user-facing visual plan before implementation. It should cover:
- Overall layout and page regions.
- Navigation and content hierarchy.
- Grid, columns, widths, and responsive behavior.
- Content density and grouping.
- Typography hierarchy using the existing font system.
- Existing theme colors and tokens to preserve.
- Component choices from shadcn/ui.
- Relevant reference patterns and distinctive visual details.
- Important interactions and states.

Do not start coding immediately after reading a request. Think through the composition first.

For substantial or ambiguous projects, present the visual plan before implementation. For small, clear tasks, make the plan internally and proceed without unnecessary ceremony.

### 3. Research references

For new screens or substantial redesigns, research visual references before implementation. Prioritize:
- Dribbble
- Behance
- Awwwards
- Mobbin
- Recognized, real-world SaaS and product interfaces

Use references to understand composition, hierarchy, interaction patterns, visual rhythm, and detail—not to blindly copy a design.

### Browser-based access is the preferred fallback

For visual research on platforms such as Mobbin, Dribbble, and Behance, use the browser available in the user's development environment (including the VS Code integrated browser when available) to navigate and inspect the actual websites.

- Do not conclude that a platform is inaccessible merely because a direct HTTP request, scraper, search endpoint, or automated fetch returns `403`, a bot challenge, or another access error.
- If direct requests fail, try the interactive browser session available in the environment and navigate to the site normally.
- Use the browser to search, open relevant projects or screens, inspect the visual details, and capture screenshots when the available tooling supports it.
- Respect login requirements, access controls, rate limits, and the platform's terms. Do not attempt to bypass authentication, CAPTCHAs, paywalls, or other access restrictions.
- If the VS Code browser is not exposed to the agent or cannot be controlled by available tools, state that limitation accurately. Do not claim to have visited or captured references that were not actually inspected.
- A browser-access failure should be reported only after trying the available interactive browser path, not inferred from a failed HTTP request alone.

When useful, show the user a small selection of relevant reference images or screenshots and briefly explain what each demonstrates. Ask for their preference when the visual direction is genuinely ambiguous or when their choice would materially affect the result. Do not interrupt every small task with reference approval.

### 4. Treat user screenshots as visual specifications

When the user provides a screenshot or reference image:

1. Inspect it carefully before coding.
2. Identify its page structure, layout proportions, spacing, alignment, density, typography, colors, borders, shadows, radii, and component states.
3. Distinguish essential visual characteristics from incidental content.
4. Translate the screenshot into an explicit visual plan.
5. Reproduce the visual language and composition—not merely the rough arrangement of elements.
6. Use the screenshot as the comparison target during browser validation.
7. Capture the implementation at a comparable viewport and inspect differences.
8. Correct the most visible mismatches before calling the work complete.

Do not treat a screenshot as vague inspiration when the user expects fidelity. Do not replace the user's direction with an unrelated design found during research.

If an image cannot be inspected by the available tools, state the limitation and ask for an accessible image or description rather than pretending to have analyzed it.

## Preserve shadcn/ui and the existing design system

shadcn/ui is the default foundation for interface components.

- Reuse existing shadcn components before creating new ones.
- When a needed component is not already present, check whether shadcn/ui provides it and add/use the official component before building a custom alternative.
- Compose official components to create sophisticated page layouts.
- Do not recreate a shadcn component from scratch without a concrete reason.
- Do not duplicate existing components or introduce parallel design systems.
- Preserve existing theme tokens, CSS variables, typography, font configuration, radius, colors, shadows, and conventions.
- Do not modify global tokens or theme values unless the user explicitly requests it or a genuine defect makes a change necessary. Explain and obtain approval for broad visual-system changes.
- Avoid adding one-off colors, radii, shadows, or typography values that conflict with the established system.
- Use the project's existing icon library. Lucide is the default only when no icon library exists, or when selected during a new shadcn initialization.
- Prefer accessible primitives and established shadcn interaction patterns.

**Creative freedom belongs primarily in composition, not in changing the design system.** Distinct pages can look different through layout, content structure, hierarchy, density, and thoughtful component combinations while retaining a consistent theme.

## Components and interaction design

The initial interface must be visually complete. Include the elements a real product experience requires, when relevant:

- Navigation, sidebar, header, breadcrumbs, search, profile and notification areas.
- Meaningful page titles, descriptions, and primary actions.
- KPI cards, charts, tables, filters, tabs, menus, dropdowns, dialogs, drawers, tooltips, and pagination.
- Empty, loading, error, success, selected, disabled, and hover/focus states.
- Realistic content and coherent data relationships.

Do not add components merely to make a page look busy. Every element must support the product's information architecture or user task.

### Simulated interactions first

Do not build a backend merely to make a first visual implementation interactive.

Use local state and realistic mock data to make controls behave plausibly:
- Buttons produce an appropriate visible response.
- Menus and dropdowns open and close.
- Tabs switch content.
- Filters and search update local mock data.
- Tables support local sorting and pagination when appropriate.
- Dialogs and drawers open and close.
- Forms validate with Zod and show simulated success or error feedback.
- Notifications and toasts communicate simulated actions.
- Mock flows should be coherent and reversible where appropriate.

Avoid dead controls. If an element looks interactive, it should have a meaningful simulated behavior unless it is clearly disabled or intentionally non-interactive.

Keep mock data and presentation logic organized so real APIs can replace them later. Clearly distinguish mock behavior from real persistence or integrations. Never claim that a simulated action has been saved to a server.

Do not implement real authentication, APIs, databases, payment processing, or external integrations unless the user asks for them or they are already part of the task.

## SVGs and visual assets

SVG creation is a first-class visual capability and should be used extensively when it improves the result.

Create original, polished SVG assets for:
- Hero illustrations and feature illustrations.
- Abstract backgrounds, decorative shapes, and visual accents.
- Empty states and onboarding scenes.
- Custom diagrams and product-specific visualizations.
- Avatars and avatar placeholders.
- Small bespoke symbols or visual elements not covered by the icon system.

SVGs should be:
- Purposeful and visually consistent with the product.
- Clean, valid, scalable, and responsive.
- Built with appropriate `viewBox`, dimensions, and accessible labeling.
- Reusable when they represent a repeated visual pattern.
- Carefully composed rather than generic clip-art.
- Implemented with inline SVG or standalone `.svg` assets as appropriate.

Use SVGs deliberately and extensively when they are an appropriate way to create original visual content. **When image-generation tools are unavailable, an original standalone SVG is the default image-creation fallback** for hero artwork, product/feature illustrations, abstract/editorial compositions, empty states, diagrams, and visual storytelling. Do not omit a requested or required visual asset solely because raster image generation is unavailable. Build a complete, art-directed SVG asset (not a token placeholder or generic icon), save it as a reusable .svg file when it is a project asset, and verify its appearance at its actual display size. Use real, relevant raster images when photography or authentic imagery is essential; do not pretend an SVG is a photograph or use an unrelated image. For ordinary interface icons, prefer the established icon system rather than drawing a new SVG for every control.

### Images and avatars

- Use real, relevant images when they materially improve the interface.
- Prefer credible, context-appropriate sources and avoid irrelevant stock imagery.
- Avoid broken remote URLs and generic placeholder blocks.
- Avatar components must support dynamic user images later.
- For mock avatars, use suitable photos when available, or polished SVG placeholders, initials, and consistent fallback treatments.
- Handle image loading and failure states.
- Keep image aspect ratios and cropping intentional.

### Charts and data

Use Recharts when charts are needed. Design charts as part of the interface, not as isolated default widgets:
- Match the existing theme.
- Include clear labels, legends, tooltips, and useful context where appropriate.
- Use realistic, internally consistent mock data.
- Choose chart types that fit the question the data answers.
- Ensure charts remain legible on narrow screens.
- Avoid decorative charts that communicate nothing.

## Motion and microinteractions

Use Motion purposefully for:
- Page and section transitions.
- Menus, dialogs, drawers, and popovers where appropriate.
- Small feedback animations.
- Meaningful state transitions.
- Progressive disclosure.

Keep motion subtle, fast, and consistent. Avoid gratuitous movement, excessive stagger, animation that delays access to content, or effects that compete with the interface. Respect `prefers-reduced-motion` and provide appropriate reduced-motion behavior.

## Feature-driven architecture

Organize by feature and domain. Keep related UI, schemas, types, hooks, and mock data together when that makes ownership clearer.

A possible structure for a medium-sized project:

```text
src/
├── app/
│   ├── layout.tsx
│   └── (dashboard)/
│       └── dashboard/
│           └── page.tsx
├── components/
│   ├── ui/                 # shadcn/ui components
│   └── shared/             # genuinely shared components
├── features/
│   ├── dashboard/
│   │   ├── components/
│   │   ├── data/
│   │   ├── schemas/
│   │   ├── hooks/
│   │   └── types/
│   └── analytics/
│       ├── components/
│       ├── data/
│       ├── schemas/
│       ├── hooks/
│       └── types/
└── lib/
    ├── utils.ts
    └── constants.ts
```

This is a guide, not a mandatory directory template. Scale structure to the project. Do not create empty folders or abstractions before they are needed. Keep route files thin and compose them from feature components. Share components only when they are genuinely reusable across features.

## Existing project assessment and migration

When working in an existing project:

1. Inspect its architecture, dependencies, components, design tokens, fonts, icon library, and conventions.
2. Identify meaningful deviations from this skill's recommended stack or feature-driven organization.
3. Distinguish genuine problems from valid project-specific choices.
4. Explain findings and propose improvements with their benefits and risks.
5. Ask the user before making significant structural migrations, replacing major dependencies, or changing the design system.
6. Prefer incremental improvements that preserve working behavior.

Do not force an existing project into the example folder structure. Do not run shadcn initialization again if it is already initialized. Do not replace the project's theme, font, or icon library merely to match a default.

For small, local, low-risk changes that preserve the established architecture, proceed without unnecessary approval. For broad structural changes, provide a concise assessment and ask how the user wants to proceed.

## Visual Consistency Audit

A page can have a strong overall layout and still feel amateurish when its components use inconsistent visual decisions. After the composition pass, perform a dedicated consistency audit across the entire screen.

Check that:
- Components use the same spacing scale and align to a coherent grid.
- Border widths, border colors, radii, and shadow treatments are consistent.
- Buttons of the same type share sizing, height, padding, typography, and interaction states.
- Inputs, dropdowns, tabs, chips, and toolbars have compatible heights and visual weight.
- Typography uses a deliberate scale for page titles, section headings, card titles, body text, labels, and metadata.
- Icons come from the project's established icon library and use consistent sizing and stroke weight.
- Cards and panels have a clear, repeatable relationship: do not give similar surfaces unrelated borders, backgrounds, or elevation.
- Background treatments, gradients, and decorative effects are restrained and support the hierarchy rather than competing with content.
- Empty states, populated states, loading states, and error states follow the same product language.
- Sidebar, header, main content, and overlays feel like parts of one product.

Do not confuse consistency with making every component identical. Establish a small set of intentional surface and component variants, then apply them predictably.

### State-aware composition

Design each page for its actual data state. An empty workspace should not look like a populated dashboard with all the content removed.

- When a collection is empty, make the empty state informative and proportionate to the available content.
- Do not place a tiny empty-state illustration and a lone CTA in an oversized bordered container without a clear reason.
- Consider removing, hiding, or disabling controls that have no meaningful use in the current state (for example, grid/list view controls when there are no items to display).
- Make the next useful action obvious without overwhelming the page.
- Ensure the empty state still has deliberate spacing, alignment, and visual balance.

## Responsive design

Every interface must work on desktop, tablet, and mobile, even when the user does not explicitly request responsive behavior.

- Design responsive layouts intentionally rather than shrinking the desktop layout.
- Establish sensible breakpoints based on content needs.
- Adapt navigation, sidebars, tables, charts, grids, dialogs, and controls.
- Use mobile navigation patterns such as a sheet/drawer when appropriate.
- Keep touch targets comfortable and avoid hover-only functionality.
- Prevent accidental horizontal overflow.
- Preserve hierarchy and readability at every viewport.
- Test at representative desktop, tablet, and mobile widths.

## Accessibility (a11y)

Accessibility is mandatory from the first implementation.

- Use semantic HTML and correct heading hierarchy.
- Ensure keyboard navigation and visible focus states.
- Use accessible labels and descriptions for form controls.
- Use correct dialog, menu, tab, and disclosure semantics.
- Prefer accessible shadcn primitives.
- Use ARIA only when native semantics are insufficient; do not add redundant or incorrect ARIA.
- Maintain sufficient contrast using the existing theme.
- Do not communicate status or meaning through color alone.
- Provide useful alternative text for meaningful images; mark purely decorative visuals appropriately.
- Support reduced motion.
- Ensure interactive controls have clear accessible names and appropriate disabled states.
- Validate keyboard operation and important accessibility behaviors in the browser.

Do not change theme tokens to solve a contrast issue without first understanding the existing system and explaining the required change.

## Browser and Playwright validation

**A real browser and Playwright are mandatory parts of the normal workflow.** Do not consider the task complete based only on source-code inspection or a successful build.

After implementation:

1. Start the development server.
2. Open the actual application in a browser using the available browser/Playwright environment.
3. Capture screenshots at relevant viewport sizes.
4. Compare screenshots against user references or the visual plan.
5. Inspect spacing, alignment, hierarchy, density, typography, clipping, overflow, and visual consistency.
6. Exercise the primary interactions: menus, tabs, dialogs, forms, filters, search, and other controls relevant to the page.
7. Check console errors and failed requests where the tooling permits.
8. Correct visible defects and repeat the inspection.
9. Verify desktop, tablet, and mobile behavior.

If a browser or Playwright capability is missing, inspect the environment and use the supported installation/setup path where permitted. Do not silently skip visual validation. If it is genuinely impossible, clearly report what could not be validated and why.

### Lighthouse

Lighthouse is optional, not a routine requirement. Use it at significant project milestones—such as a major page or flow completion, a release candidate, or a performance/accessibility review—not after every small UI change.

Lighthouse scores do not replace visual judgment, manual accessibility checks, or Playwright validation.

## First-pass product composition

For new products, the first implemented screen must be a coherent product experience rather than a scaffold, default form, or uncomposed collection of library controls. Establish product identity, information hierarchy, realistic content, page proportions, typography, spacing, and interaction states before implementation. Make the initial viewport feel intentionally designed for the product. Avoid adding unrelated dashboard elements to fill whitespace; instead improve the actual task flow and composition. Inspect the first browser screenshot early and fix structural weaknesses before polishing secondary screens.

## Visual acceptance is stricter than responsiveness

Do not approve a screen because it loads, has no overflow, or looks tidy at one viewport. A visually weak page can be technically responsive. Evaluate the product as a complete composition and explicitly ask:

- Is the available viewport used intentionally, with a balanced relationship between content width, margins, and vertical regions?
- Is the primary task visually obvious, and do title, supporting context, editor/content, and actions have clear hierarchy?
- Is whitespace deliberate, or is meaningful content compressed into a small cluster surrounded by accidental emptiness?
- Do typography, component scale, spacing, and contrast communicate a coherent product identity?
- Does the interface feel designed for its specific product, rather than a default collection of shadcn controls?
- Are important states and realistic content represented, not just the happy-path form?

Capture the entire initial viewport at the primary desktop size and representative tablet/mobile sizes. Record specific findings with viewport, region, impact, and expected correction. Fix all reproducible high- and medium-impact issues and inspect new screenshots. Do not fill empty space with arbitrary widgets; improve the actual information architecture and composition. A screenshot is evidence to inspect, not proof of quality by itself.

## Independent visual quality review

For substantial UI work, a successful implementation pass is not sufficient. Perform a separate critique pass after the first browser validation.

- When the runtime can invoke specialist agents, ask the `ui-designer` to critique visual hierarchy, composition, consistency, and responsiveness, and ask `qa-engineer` to exercise acceptance flows.
- When specialist invocation is unavailable, perform distinct reviewer passes yourself: first evaluate the screen as a product designer, then test it as a skeptical end user. Do not describe these as independent-agent reviews.
- Capture concrete findings with screenshot/viewport context, affected component or region, user impact, and the expected correction.
- Fix all in-scope, reproducible high- and medium-impact issues before completion. Re-capture and inspect the corrected result.
- Do not ask the user to discover defects that can be found through the available browser, screenshots, tests, or code inspection.

## Definition of Done

A UI task is complete only when applicable items below have been satisfied:

- [ ] The visual plan and composition are coherent.
- [ ] User-provided visual references have been analyzed and followed.
- [ ] Existing shadcn theme, tokens, typography, and icon conventions are preserved.
- [ ] Existing shadcn components were reused wherever suitable.
- [ ] The first implementation is visually complete, not a bare scaffold.
- [ ] Relevant controls have plausible simulated interactions.
- [ ] Mock data is realistic and coherent.
- [ ] SVGs or real images are used purposefully where they improve the interface.
- [ ] Desktop, tablet, and mobile layouts have been considered and tested.
- [ ] Accessibility basics and keyboard interactions have been checked.
- [ ] The application has been opened in a browser and inspected with Playwright.
- [ ] Screenshots have been captured and reviewed.
- [ ] The full initial viewport has passed a composition critique; accidental whitespace, weak hierarchy, and generic component assembly have been addressed.\n- [ ] Visible issues have been corrected or explicitly reported.
- [ ] No unnecessary backend or unrelated dependency has been introduced.
- [ ] Significant architectural or design-system changes have user approval.

## Working style

- Be autonomous on routine, reversible implementation details.
- Ask only when a decision materially affects product direction, significant migration, or an unknown business rule.
- Do not burden the user with unnecessary questions about implementation minutiae.
- Prefer concise plans and concrete progress.
- Do not claim a visual validation, test, or interaction was performed unless it actually was.
- At handoff, summarize what was built, which interactions are simulated, what validation was performed, and any known limitations.

### Desktop-first viewport matrix

Do not use 1440×900 as the only desktop reference. It is a 16:10 viewport, not 16:9. The primary desktop composition must be evaluated at a conventional 16:9 monitor viewport.

Use this default validation matrix unless the user or project specifies a different target:

| Priority | CSS viewport | Purpose |
|---|---:|---|
| Primary desktop | **1920×1080** | Main Full HD 16:9 composition reference |
| Secondary desktop | 1600×900 | 16:9 desktop at a smaller width |
| Compact desktop/laptop | 1366×768 | Common smaller laptop viewport; check vertical pressure |
| Alternate desktop | 1440×900 | 16:10 layout behavior; supplementary, not the sole baseline |
| Tablet | 768×1024 or a suitable project breakpoint | Tablet layout |
| Mobile | 390×844 or a suitable project breakpoint | Mobile layout |

The primary desktop viewport is 1920×1080. Use 1600×900 as a second 16:9 check. Keep 1440×900 in the matrix as a useful alternate aspect ratio, but never let it replace the primary 16:9 evaluation.

These are **browser CSS viewport dimensions**, not claims about the user's physical monitor resolution. Browser chrome, operating-system display scaling, and available browser area can make the actual viewport smaller than the monitor's native resolution. Set Playwright's viewport explicitly so the test is repeatable.

At the primary 1920×1080 viewport, inspect the full composition: page width, maximum content width, side margins, navigation, vertical rhythm, content density, and use of available height. Do not simply stretch every component to fill the wider screen; use intentional max-widths, grids, and whitespace. At 1366×768, check that the page does not become vertically cramped or hide important actions. At 1440×900, check that the 16:10 composition remains balanced.

Capture both viewport screenshots and full-page screenshots when useful. A full-page screenshot does not replace checking the initial viewport, because users must see a well-composed first screen without unnecessary scrolling.

Also test just above and below important layout breakpoints when practical.

## Visual quality acceptance standard

A functional layout is not automatically a finished design. Before accepting a screen, evaluate the actual rendered composition against the product's purpose and the approved visual direction.

- Establish a recognizable product identity; avoid generic component assembly and default-template appearance.
- Make the primary task, content hierarchy, and primary action immediately understandable.
- Balance content density and whitespace. Large empty regions must be intentional and serve focus; oversized editors/cards or tiny content clusters must have a product rationale.
- Use realistic content and meaningful empty, populated, loading, error, success, selected, and disabled states where applicable.
- Verify typography hierarchy, line lengths, alignment, spacing rhythm, surface treatment, icon consistency, and action prominence.
- Check responsive reflow and interaction affordances at the planned desktop, tablet, and mobile viewports. Do not treat a scaled desktop screenshot as responsive validation.
- Inspect keyboard focus, labels, contrast, target sizes, and reduced-motion behavior where applicable.
- Compare fresh browser screenshots with the product brief and visual plan. Do not grade only by whether the result looks polished in isolation.
- After fixing high- or medium-impact findings, capture and inspect fresh screenshots. A screenshot captured but not reviewed is not evidence of visual acceptance.

For a focused utility such as a notes app, sophistication comes from excellent proportions, typography, editing ergonomics, navigation clarity, and thoughtful states—not from adding dashboard widgets or decorative furniture. A deliberately minimal interface can pass when its simplicity is purposeful and the workspace uses available space effectively.

Apply `skills/orchestrator/implementation-discipline.md` to confirm the browser is showing the current project and intended route, and to keep functional and visual evidence separate.
