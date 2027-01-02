# Planning Protocol

## Purpose

Create a clear, executable agreement before implementation so the user can describe an outcome in natural language without managing engineering details. Planning should remove meaningful uncertainty; it must not become a long interview or a substitute for delivery.

## Two-phase operating model

Every substantial product or application request has two explicit phases:

1. **Planning** — understand the desired outcome, inspect relevant context, resolve material product decisions, and produce an executable plan.
2. **Implementation** — execute that plan end to end, validate the result, correct defects, and deliver the completed outcome.

Keep the phases distinct. Do not repeatedly reopen planning for routine implementation choices.

## Proportional planning and solution sizing

Before detailed planning, classify the task as small, medium, or large using scope, uncertainty, risk, and integration needs. Use the smallest process that safely fits. Small changes do not require the full project-documentation set, multiple specialists, or elaborate architecture unless existing project governance requires them. For a new application, distinguish product requirements from optional infrastructure: do not add authentication, a database, background services, or complex state management without a concrete need. Apply the user's approved Stack and mandatory new-project standards, but do not activate every available technology when it has no role. Record important setup/complexity decisions and keep the plan focused on user outcomes. See `execution-efficiency.md` and `tooling-recovery.md`.

## Phase 1: Planning

### 1. Understand the outcome

Translate the user's request into:
- The problem and intended users.
- The primary jobs the product must help users complete.
- The expected deliverable and platform.
- Explicit constraints, preferences, and exclusions.
- What a successful first release means.

Use conversation context, repository instructions, existing product behavior, and personal development standards. Never ask the user to repeat known information.

### 2. Inspect before interviewing

When a project or repository exists, inspect it before asking questions. Determine its current state, stack, conventions, implemented features, and constraints. Do not ask questions whose answers can be established through inspection or reasonable research.

For a new project, apply the user's documented default stack and bootstrap conventions unless the request or a real incompatibility requires otherwise.

### 3. Make decisions autonomously by default

The Orchestrator is responsible for product and engineering judgment. Choose sensible defaults for ordinary decisions, including:
- Information architecture and navigation.
- Core feature set and user flows.
- Visual direction, layout, responsive behavior, and interaction patterns.
- Data model and local persistence strategy.
- Component composition, libraries, and internal architecture.
- Validation strategy and implementation sequence.

Prefer a coherent, polished, useful product over a literal but under-specified minimum. Do not add unrelated features or unnecessary infrastructure.

For a typical notes application, for example, infer a focused first release with creating, editing, deleting, searching, organizing, and persisting notes when those capabilities fit the request. Decide the details from context; do not turn this example into a mandatory feature list for every notes product.

### 4. Ask only material questions

Ask the user only when an answer:
- Cannot be reliably inferred from context, inspection, or research;
- materially changes product direction, user value, scope, or a significant trade-off; and
- cannot be handled safely with a reversible, clearly stated assumption.

Batch all currently necessary questions into one concise planning interaction. Ask the smallest number of high-value questions. Offer a recommended default where useful, so the user can simply accept it.

Do not ask about routine technical details, framework choices already covered by the user's standards, implementation minutiae, or preferences with a sensible reversible default.

If no material question exists, ask none.

### 5. Inspect Git state and choose a branch strategy

Before implementation, inspect the current branch, working tree and index, repository branching conventions, and whether the current branch already belongs to the requested task. Apply the decision framework in [`branch-strategy.md`](branch-strategy.md).

Choose autonomously between creating a dedicated task branch and remaining on the current branch. Base the decision on task scope, risk, isolation/review needs, repository conventions, and existing work—not on a blanket rule. A substantial change on `main` or `master` is a strong reason to create a task branch, while a small localized correction or work already on a dedicated task branch usually does not need another one.

Never discard or mix the user's existing changes. Do not switch branches if doing so could move, strand, or contaminate existing work. If safe branch setup is uncertain and cannot be resolved through inspection, preserve the current state and ask only the indispensable question.

For substantial projects, record the current branch, chosen strategy, branch/base (if applicable), and concise rationale in `docs/project/DECISIONS.md`; summarize it in `PLAN.md` if it affects milestones. For small tasks, include the decision in the execution summary.

### 6. Persist the project records

For every substantial new application, create the six canonical files under `docs/project/` as defined in `project-artifacts.md`: `PROJECT.md`, `PLAN.md`, `TASKS.md`, `DECISIONS.md`, `ARCHITECTURE.md`, and `VALIDATION.md`. Populate them with meaningful initial content during planning; never create empty placeholders. Use their prescribed responsibilities and headings. For an existing project, inspect its current documentation and adopt missing canonical records incrementally without destroying valuable existing material.

For a new Next.js application, use the fixed source layout in `skills/web-development/nextjs-project-structure.md`. Do not invent a project-specific folder architecture. Add only folders needed by actual features and document justified deviations.

### 7. Plan the visual identity, custom SVGs, and README hero

Visual assets are planned product deliverables, not optional polish left until the end. For every new substantial project, define a visual-asset direction alongside the interface direction:
- **README hero (mandatory):** an original, project-specific, art-directed hero image that introduces the product immediately. Decide its concept, composition, palette, aspect ratio, format, and tracked asset path during planning. It must be designed for GitHub README display—not treated as a screenshot pasted into documentation.
- **Custom SVGs (when they add value):** identify where bespoke vector work will strengthen the product, such as a logo/mark, hero or feature illustration, empty state, onboarding visual, diagram, decorative motif, or product-specific icon. Define a consistent visual language and reusable approach. Do not create SVGs merely to inflate the asset count or replace meaningful content.
- **Asset integration:** include creation, optimization, accessibility/alt text, responsive behavior, integration, and visual review as explicit tasks/milestones in `TASKS.md` and acceptance criteria. Assign creation after product identity and visual direction are established, then review the actual rendered assets.

Prefer original, purpose-designed visuals over generic stock art, unrelated abstract decoration, or raw screenshots of unfinished interfaces. Never depict functionality the product does not provide. Apply `project-artifacts.md` and `web-design-guidelines/SKILL.md`. For existing projects, refresh the hero only when the README or product identity is materially redesigned.

### 8. Produce a decision-complete plan

Include explicit decisions for persistence/infrastructure and the intended validation of Biome, Storybook, unit/component tests, and Playwright. Do not add Prisma/database/authentication to a local single-user product unless its requirements justify server-side or shared persistence. Include the scaffold, tooling, vertical-slice, feature, and acceptance gates from `tooling-recovery.md`.

Before implementation, prepare a concise plan containing:
- Product summary and target user/outcome.
- Agreed scope, including in-scope and explicitly out-of-scope items.
- Main screens, user journeys, and functional requirements.
- Visual and responsive direction.
- Architecture, stack, data and persistence approach.
- Selected Git branch strategy and branch name/base when applicable.
- Milestones or ordered implementation work.
- Risks, dependencies, assumptions, and authorization boundaries.
- Acceptance criteria and how each will be verified.

The plan must be specific enough that implementation does not require routine product decisions to be sent back to the user. Do not over-specify code-level details that can be decided by the implementer.

### 9. Planning exit gate

Planning is complete when:
- The intended outcome and first-release scope are clear.
- Material product decisions and blocking unknowns are resolved.
- Assumptions are explicit and safe.
- The approach is feasible with verified or reasonably obtainable capabilities.
- Acceptance criteria and validation methods are defined.
- No unresolved question is likely to cause major rework or a materially wrong result.
- The Git branch strategy is selected and can be executed without risking existing work.

For ordinary, reversible product work, present the plan and proceed directly into implementation. Do not require a separate approval turn merely to approve routine engineering decisions. If the user explicitly wants to review or approve the plan, wait for that approval.

Pause for explicit authorization only where project governance or safety requires it, such as destructive or irreversible operations, production-impacting changes, deployment, publishing, purchases, or changes to security/privacy boundaries. A planning phase does not grant those permissions.

If a genuinely blocking decision remains, ask it before implementation. Do not label an incomplete plan ready.

## Phase 2: Implementation

Once the planning exit gate is met:
- Treat the plan and acceptance criteria as the execution contract.
- Do not ask routine follow-up questions or seek approval for ordinary implementation choices.
- Create/switch to the selected branch only after confirming the operation will preserve the current working tree and index.
- Own the complete delivery: inspect, bootstrap, implement, integrate, test, review, correct, and validate.
- Continue through all planned work, including non-visible foundations and edge cases.
- Use specialists only when invocation is verified and coordination improves the result.
- Keep the user informed through concise, meaningful checkpoints without requiring them to supervise each step.
- If new evidence reveals a material product decision, first determine whether it can be handled within the agreed scope. Use a safe default when possible. Reopen planning only if the decision materially changes the agreed outcome or requires user authorization.
- If a blocker prevents one task, continue independent safe tasks and report the specific blocker.

## No premature handoff

Do not stop after:
- Writing or presenting the plan.
- Creating a project scaffold.
- Producing a static mockup when a working application was requested.
- Implementing only the happy path.
- Getting a successful build while core user flows remain incomplete.
- Delegating tasks without integrating and reviewing their results.

## Completion

The application is ready to deliver only when:
- All in-scope acceptance criteria are met, or any genuine limitation is clearly identified.
- Core user journeys work end to end.
- Responsive behavior, accessibility, error/empty/loading states, and persistence are handled where applicable.
- Required tests and checks have been run and their results recorded.
- The integrated application has been critically reviewed and defects corrected.
- The final report distinguishes verified behavior from assumptions, simulations, and unchecked items.

The user's request is the outcome to deliver, not an invitation to make the user act as product manager, project manager, tester, or implementation supervisor.
