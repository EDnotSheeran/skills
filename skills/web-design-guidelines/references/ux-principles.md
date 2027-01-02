# UX Principles

Use these principles to make interface decisions that reduce friction, improve comprehension, and support users' goals. They are heuristics—not universal laws, formulas, or a substitute for user research.

## How to apply them

1. Start with the user's goal, context, constraints, and the task's actual complexity.
2. Select only the principles that materially affect the screen or flow. Do not force all 20 into every design.
3. Translate each selected principle into a concrete design decision: what changes, for whom, and why.
4. Check for trade-offs. A principle may conflict with accessibility, discoverability, user control, business rules, or another principle.
5. Validate the result through browser inspection, interaction tests, and user evidence when available.
6. Prefer observable outcomes over claiming that a design is good because a principle was mentioned.

For substantial work, record the most consequential UX decisions in the visual plan and revisit them during visual critique.

## Interaction and decision effort

### 1. Fitts's Law

**Principle:** The time required to reach a target is influenced by its size and distance.

**Apply it:**
- Make frequent and high-priority actions sufficiently large and easy to reach.
- Give interactive targets comfortable spacing, especially on touch screens.
- Place related or sequential controls near the point where users need them.
- Avoid tiny icon-only controls for important actions; provide a larger hit area and an accessible name.

**Check:** Can users reliably activate the primary action with the expected input method without precision tapping?

### 2. Hick's Law

**Principle:** Decision time tends to increase with the number and complexity of choices.

**Apply it:**
- Reduce unnecessary choices and group related options.
- Use progressive disclosure for advanced or infrequent settings.
- Provide sensible defaults when the user's intent is clear.
- Keep essential choices visible; do not hide options users need to compare.

**Check:** Does the interface present a manageable decision at each step without making important capabilities hard to discover?

### 3. Tesler's Law (Law of Conservation of Complexity)

**Principle:** Every system has an irreducible amount of complexity. It must be handled by the product, the user, or a combination of both.

**Apply it:**
- Automate repetitive work and sensible defaults where safe.
- Expose complexity only when users need control over it.
- Keep advanced controls available for expert workflows.
- Do not conceal complexity that users must understand to make a safe or informed decision.

**Check:** Has the product genuinely reduced work, or merely moved hidden complexity onto the user?

### 4. Postel's Law (Robustness Principle)

**Principle:** Traditionally expressed as being conservative in what is sent and liberal in what is accepted. In interface design, interpret this carefully: accommodate reasonable input variation while keeping outputs and system behavior predictable.

**Apply it:**
- Accept reasonable formatting variations where appropriate, such as phone numbers or whitespace.
- Normalize input transparently and preserve user intent.
- Provide clear, specific validation messages and recoverable errors.
- Keep submitted data, system responses, and generated output consistent and well-defined.

**Check:** Does the interface tolerate reasonable user input without silently accepting ambiguous, invalid, or unsafe data?

### 5. Doherty Threshold

**Principle:** Productivity and engagement improve when system response feels immediate; the commonly cited threshold is around 400 milliseconds.

**Apply it:**
- Give immediate feedback after user actions.
- Use optimistic updates only when failure can be handled and communicated safely.
- Show loading states for operations that take longer.
- Keep transitions purposeful and avoid delaying access to content for decorative animation.

**Check:** Does every action acknowledge the user's input promptly, and does the interface explain longer waits?

## Familiarity, memory, and visual perception

### 6. Jakob's Law

**Principle:** Users spend much of their time on other products and bring familiar expectations to a new interface.

**Apply it:**
- Follow established conventions for navigation, search, forms, dialogs, and common controls.
- Make genuinely novel interactions discoverable and explain them when needed.
- Innovate where it improves the product, not merely to appear different.

**Check:** Can users predict how common controls behave based on experience with other products?

### 7. Miller's Law

**Principle:** Human working memory is limited. The popular “seven plus or minus two” formulation is not a universal interface limit and should not be used as a rigid rule.

**Apply it:**
- Chunk related information into meaningful groups.
- Use clear labels, hierarchy, and progressive disclosure.
- Prefer recognition and visible context over requiring users to remember details across steps.
- Choose group sizes based on the content and task, not a fixed number.

**Check:** Can users understand and act on the information without holding too many unrelated details in memory?

### 8. Weber's Law

**Principle:** The smallest noticeable change in a stimulus is related to its initial magnitude; the required difference is not constant across contexts.

**Apply it:**
- Make important state changes perceptible through more than a barely noticeable visual adjustment.
- Scale feedback to the context and importance of the change.
- Use labels, icons, or text in addition to subtle color changes when meaning matters.
- Avoid exaggerated feedback for trivial events.

**Check:** Will users notice meaningful changes under realistic viewing conditions, including on smaller or lower-quality displays?

### 9. Aesthetic-Usability Effect

**Principle:** People often perceive aesthetically pleasing interfaces as easier to use, even when objective usability is unchanged.

**Apply it:**
- Use coherent typography, spacing, alignment, hierarchy, and visual rhythm.
- Make polish support comprehension rather than disguise usability problems.
- Evaluate aesthetics and usability separately; a beautiful interface can still be confusing or inaccessible.

**Check:** Is the interface both visually coherent and genuinely easy to operate?

### 10. Von Restorff Effect (Isolation Effect)

**Principle:** An item that differs from its surroundings is more likely to be noticed and remembered.

**Apply it:**
- Reserve strong contrast and distinctive treatment for genuinely important elements.
- Use visual emphasis consistently for primary actions or critical information.
- Avoid making many elements compete for attention.

**Check:** Does the most visually distinctive element deserve that attention, and is the hierarchy still clear?

### 11. Serial Position Effect

**Principle:** People tend to remember items near the beginning and end of a sequence better than those in the middle.

**Apply it:**
- Place high-priority information early in long lists or flows.
- Keep key actions easy to find at natural completion points.
- Do not rely on position alone; support scanning with labels, grouping, and search.

**Check:** Are the most important items placed where users are likely to notice and recall them?

## Motivation and prioritization

### 12. Goal-Gradient Effect

**Principle:** People tend to increase effort as they perceive themselves getting closer to a goal.

**Apply it:**
- Show meaningful progress in multi-step tasks.
- Break large tasks into understandable milestones.
- Make the next step and remaining effort clear.
- Ensure progress indicators reflect real progress; never fabricate completion to manipulate behavior.

**Check:** Does the user understand how far they have come and what remains?

### 13. Peak-End Rule

**Principle:** People often judge an experience disproportionately by its most intense moment and how it ends, rather than by averaging every moment.

**Apply it:**
- Make critical moments—success, recovery, confirmation, and task completion—clear and reassuring.
- Avoid ending important flows with ambiguity or a dead end.
- Handle errors and delays thoughtfully, especially when they occur at high-stakes moments.
- Do not neglect the whole journey in pursuit of one memorable moment.

**Check:** Does the experience end with a clear outcome and a useful next step?

### 14. Pareto Principle (80/20 Rule)

**Principle:** In many contexts, a minority of causes account for a majority of effects. The exact ratio is illustrative, not guaranteed.

**Apply it:**
- Identify the small set of tasks, metrics, and actions that matter most to users.
- Prioritize those workflows in information hierarchy and product investment.
- Use analytics and research to identify actual high-impact areas rather than assuming the ratio.

**Check:** Does the interface make the most valuable user tasks efficient without neglecting less frequent but essential needs?

### 15. Occam's Razor

**Principle:** When explanations or solutions are otherwise equally adequate, prefer the simpler one.

**Apply it:**
- Remove redundant controls, decoration, steps, and competing patterns.
- Prefer the simplest design that satisfies real requirements.
- Keep necessary complexity when it supports user control, accessibility, or domain needs.

**Check:** Can any element or step be removed without reducing clarity, capability, or trust?

## Gestalt principles of grouping and continuity

### 16. Proximity

**Principle:** Elements close to one another are perceived as related.

**Apply it:**
- Keep labels close to the fields they describe.
- Group controls that contribute to the same task.
- Use spacing to distinguish separate sections.

**Check:** Does spacing communicate the intended relationships without relying on borders around everything?

### 17. Similarity

**Principle:** Elements that share visual characteristics are perceived as belonging together.

**Apply it:**
- Give controls with the same role consistent visual treatment and behavior.
- Use consistent status, category, and action patterns.
- Reserve visual differences for meaningful differences in role or state.

**Check:** Do similar-looking elements behave similarly, and do different functions look distinguishable?

### 18. Common Region

**Principle:** Elements enclosed within the same bounded area are perceived as a group.

**Apply it:**
- Use cards, panels, backgrounds, or borders when a clear group boundary helps comprehension.
- Keep related content inside the same region.
- Avoid excessive nested cards and containers that fragment the page.

**Check:** Do boundaries clarify the information architecture, or merely add visual noise?

### 19. Continuity (Good Continuation)

**Principle:** People tend to perceive aligned or smoothly connected elements as belonging to a continuous path or sequence.

**Apply it:**
- Align related content and controls to create predictable scanning paths.
- Use consistent baselines, grids, and progress sequences.
- Make the next step in a flow visually apparent without relying on decoration alone.

**Check:** Does the layout guide the eye through information in the order users need?

### 20. Closure

**Principle:** People tend to perceive incomplete shapes or patterns as complete when enough visual information is present.

**Apply it:**
- Use partial shapes or restrained visual cues only when the intended form remains understandable.
- Ensure icons and illustrations remain recognizable at their rendered size.
- Never make essential instructions, labels, or controls incomplete in the name of visual minimalism.

**Check:** Can users interpret the visual without guessing at essential meaning?

## Applying principles to common interface types

| Interface | Useful principles to consider |
|---|---|
| Forms and data entry | Fitts, Hick, Tesler, Postel, Doherty, Proximity |
| Dashboards | Pareto, Miller, Proximity, Similarity, Common Region, Von Restorff |
| Navigation and menus | Jakob, Hick, Miller, Occam, Serial Position |
| Onboarding and multi-step flows | Goal-Gradient, Peak-End, Hick, Doherty, Continuity |
| Tables and long lists | Serial Position, Miller, Similarity, Proximity, Pareto |
| Primary actions and calls to action | Fitts, Von Restorff, Jakob, Aesthetic-Usability |
| Empty, loading, success, and error states | Doherty, Peak-End, Weber, Closure |

This mapping is a starting point, not a mandatory recipe. Choose principles based on the actual user task and context.

## UX review checklist

During design critique, ask:

- [ ] Is the primary task obvious, and are important actions easy to reach?
- [ ] Are choices manageable without hiding necessary options?
- [ ] Is complexity reduced where possible and exposed where users need control?
- [ ] Are input handling and feedback forgiving, predictable, and clear?
- [ ] Do common patterns behave as users expect?
- [ ] Is information grouped to reduce memory burden?
- [ ] Are meaningful state changes noticeable?
- [ ] Does visual emphasis reflect actual importance?
- [ ] Are the most valuable tasks easy to find and complete?
- [ ] Do spacing, similarity, boundaries, and alignment communicate relationships?
- [ ] Does each flow have a clear outcome and ending?
- [ ] Have accessibility, responsive behavior, and real interaction states been considered?
- [ ] Have the key decisions been validated rather than merely justified by naming a principle?

A checklist item is not a pass simply because the principle was mentioned. The reviewer must identify the relevant screen behavior and inspect the result.
