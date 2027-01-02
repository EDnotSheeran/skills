# Standard Project Artifacts

## Purpose

Every substantial application created or taken over by Orchestrator uses the same project-management documentation layout. These files are the durable source of truth for scope, decisions, execution state, architecture, and verification. Do not invent a new documentation layout for each project.

## Canonical location

Create and maintain the following files under `docs/project/`:

```text
docs/
└── project/
    ├── PROJECT.md
    ├── PLAN.md
    ├── TASKS.md
    ├── DECISIONS.md
    ├── ARCHITECTURE.md
    └── VALIDATION.md
```

The files have distinct responsibilities:

| File | Responsibility | Update trigger |
|---|---|---|
| `PROJECT.md` | Product brief: problem, users, goals, scope, requirements, key journeys, non-goals. | Planning changes or scope is explicitly revised. |
| `PLAN.md` | Phases, milestones, dependencies, implementation sequence, risks, and delivery strategy. | Plan is created or materially re-planned. |
| `TASKS.md` | Actionable work items, status, owner, dependencies, acceptance criteria, and next actions. | Whenever task status or ownership changes. |
| `DECISIONS.md` | Significant product and technical decisions with context, rationale, alternatives, and consequences. | A durable decision is made or superseded. |
| `ARCHITECTURE.md` | Implemented system structure, boundaries, data flow, integrations, and important conventions. | Architecture is established or changes materially. |
| `VALIDATION.md` | Acceptance checks, test commands, browser scenarios, results, evidence, and known gaps. | Checks are run or validation strategy/results change. |

Do not create additional top-level project-management files for information that belongs in these canonical files. Add focused technical documents under `docs/` only when the subject genuinely needs more detail; link them from `ARCHITECTURE.md` or `PROJECT.md`.

## Required content

### PROJECT.md

Use these headings:
- Product summary
- Problem and target users
- Goals and success criteria
- Scope — in
- Scope — out
- Core user journeys
- Functional requirements
- Non-functional requirements
- Assumptions and constraints

Keep requirements outcome-oriented and testable. Avoid duplicating the implementation plan.

### PLAN.md

Use these headings:
- Planning status
- Delivery approach
- Milestones
- Dependencies
- Risks and mitigations
- Release/hand-off criteria

Each milestone must have an outcome and a completion condition. Mark planning as `ready` only after the planning exit gate in `planning-protocol.md` passes.

### TASKS.md

Follow [`task-lifecycle.md`](task-lifecycle.md) exactly. Use its canonical table columns:
`ID | Task | Status | Owner | Depends on | Acceptance criteria | Evidence`.

Allowed statuses are exactly: `todo`, `in_progress`, `blocked`, `review`, `done`, and `cancelled`. Use stable, never-recycled IDs (`T-001`, `T-002`, ...), one accountable owner, explicit dependency IDs, observable acceptance criteria, validation evidence, and the required **Blockers**, **Next actions**, and **Change log** sections. Follow the defined transition gates; do not mark work done without independent review and inspected passing evidence.

### DECISIONS.md

Record decisions in chronological order:
- ID and date
- Decision
- Context / problem
- Alternatives considered
- Rationale
- Consequences / follow-up

Record durable, consequential decisions, not every routine coding choice. Mark superseded decisions and link the replacement.

### ARCHITECTURE.md

Document:
- System overview
- Technology stack and versions when material
- Repository and source layout
- Feature/domain boundaries
- Data model and persistence
- Authentication and authorization, if applicable
- External integrations and trust boundaries
- Important implementation conventions

Describe the architecture that actually exists, not an aspirational design. Update it when implementation diverges materially from the plan.

### VALIDATION.md

Document:
- Acceptance criteria mapped to validation methods
- Exact commands and environment prerequisites
- Unit/component/integration/e2e/browser scenarios as applicable
- Latest run date and result for each check
- Visual viewport coverage and screenshot references when applicable
- Known gaps, skipped checks, and reasons

Never mark a check passed unless it was actually run and its result inspected. Keep historical results concise; latest status must be unambiguous.

## Lifecycle rules

1. Create all six files during planning for a substantial new application, with meaningful initial content rather than empty placeholders.
2. Before implementation, ensure `PROJECT.md`, `PLAN.md`, and `TASKS.md` are decision-complete enough to execute.
3. During implementation, update `TASKS.md` as work changes and keep decisions/architecture/validation current.
4. After an interruption, inspect repository state and these files, reconcile discrepancies against actual code and test evidence, then resume from the first incomplete task.
5. Before delivery, ensure task statuses, architecture, and validation reflect the actual result. Apply the project completion invariant: no in-scope task may remain `todo`, `in_progress`, `blocked`, or `review`; every `done` task must have inspected passing evidence, and every `cancelled` task must have a reason. Record unresolved items honestly; never disguise them as done.
6. For tiny changes that do not create a project, do not create these files just for ceremony. Use the structure for substantial projects, not every one-line task.
7. For existing projects, inspect existing documentation first. Adopt these canonical files incrementally when missing; do not delete, rename, or overwrite valuable project documentation without authorization.

## README hero image standard

Every new substantial project must have a custom, project-specific hero image in its root README. This is a **mandatory first-class product deliverable**, not optional decoration or a last-minute documentation task. It must be explicitly planned, tracked in `TASKS.md`, implemented, and visually reviewed. Create it during implementation after product identity and visual direction are established, then place it in a predictable tracked asset location such as `public/images/readme-hero.webp` for web projects or `assets/readme-hero.webp` for other projects. Choose a format, aspect ratio, and dimensions specifically for GitHub README rendering; optimize file size while preserving quality. Embed it prominently near the very top of the root README, immediately after the title or short introductory line and before badges, long explanations, or installation instructions.

The hero must communicate the actual product and its identity. Use a deliberate composition, coherent palette, typography only when it remains legible at README display size, and enough negative space for a polished result. Do not use a generic stock image, unrelated abstract decoration, raw development screenshot, or unreviewed AI output. For interface products, prefer a designed product hero or composed product visual over a screenshot of an unfinished page. The image must not misrepresent features that do not exist. Keep alt text descriptive and concise.

Use the best available image-generation capability to create an original asset. Do not substitute an inline SVG, generic generated banner, or app screenshot by default: choose the medium that best communicates the product, and use image generation for the README hero when available. If image generation is unavailable in the current runtime, use another genuinely available design/graphics capability; never claim an image was generated when it was not. If no suitable image-creation capability exists, report the limitation and leave the README clearly prepared for the asset rather than inserting a fake or unrelated image. Review the final image at its actual README display size and verify its path and rendering in the README preview.

For custom SVGs, create original vector assets when they provide meaningful product value: brand marks, hero/feature illustrations, empty states, onboarding scenes, diagrams, or bespoke symbols. Keep them stylistically coherent, responsive, accessible, reusable where appropriate, and cleanly organized. Prefer inline SVG for code-driven UI graphics and standalone `.svg` files for reusable assets. Avoid generic clip-art, excessive ornament, and SVGs that duplicate the icon library. Include meaningful SVG work in the plan and task tracker when it is part of the intended visual design.

For existing projects, add or refresh the hero when the README is being substantially redesigned or the project identity materially changes. Do not regenerate it for unrelated small fixes. Record the asset path and visual direction in `ARCHITECTURE.md` or `DECISIONS.md` only when that information helps future maintenance.

## Consistency

- Keep one source of truth for each kind of information.
- Link related records by stable task/decision IDs.
- Follow `task-lifecycle.md` for every task status, transition, dependency, review, and resumption.
- Keep files concise, current, and useful for resumption.
- Do not copy the entire plan into task lists or repeat architecture in every file.
- Update root `README.md` with setup, scripts, environment configuration, and product overview; it is the user-facing entry point, not a substitute for these internal project records.
