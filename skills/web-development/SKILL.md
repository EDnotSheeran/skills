---
name: web-development
description: Implements the user's standard web development workflow and mandatory Next.js, TypeScript, shadcn/ui, Tailwind CSS, Biome, Storybook, Zod, Prisma, Playwright, jsdom, and Better Auth stack.
---

# Web Development — Personal Stack

## Mission
Build web applications using the user's preferred Stack and setup workflow. These are defaults for new projects and the target direction for compatible enhancements. Do not substitute major technologies merely out of convenience.

## Mandatory Stack
- **Framework:** Next.js (App Router).
- **Language:** TypeScript.
- **UI components:** shadcn/ui.
- **Styling:** Tailwind CSS.
- **Linting and formatting:** Biome (single source of truth; do not add ESLint or Prettier).
- **Component workshop and documentation:** Storybook when the project has it installed or the user requests it; do not bootstrap it by default in a new project.
- **Validation:** Zod.
- **ORM:** Prisma when server-side relational persistence or data access requirements justify an ORM; not a default dependency for local-only apps.
- **Browser and end-to-end testing:** Playwright when testing infrastructure is present or requested.
- **DOM-oriented testing:** jsdom, integrated with the selected test runner when testing infrastructure is present or requested.
- **Authentication:** Better Auth when authentication is in scope; do not add auth to a single-user/local app without a requirement.
- **Package manager:** npm by default; preserve an existing repository's package manager when continuing an established project.

Do not add every technology blindly to a project where it has no role. The stack is the approved toolbox, not a checklist to install wholesale. Choose persistence, ORM, authentication, and testing infrastructure from the actual user journeys and data requirements. For example, a local single-user notes app can use browser storage without Prisma, a database, API routes, or authentication. Use server-side persistence when synchronization, multi-user access, shared data, or other requirements justify it. Record material decisions and exceptions.

## New project initialization — mandatory
1. Inspect the current directory, package manager, Node.js version, and existing files. Never overwrite an existing project accidentally.
2. Research current official Next.js and shadcn/ui initialization instructions if CLI flags or defaults may have changed.
3. **Always bootstrap with the official `create-next-app` CLI. Never hand-create a Next.js project scaffold. Use `npx create-next-app@latest <project-name>` as the default npm command, with current supported options or the interactive setup as appropriate.**
4. Use TypeScript, **Biome**, Tailwind CSS, App Router, the `src/` directory, and the `@/*` import alias. Select Biome in the CLI (currently `--biome`) and never select or add ESLint. Check current [create-next-app CLI options](https://nextjs.org/docs/app/api-reference/cli/create-next-app); do not blindly accept remembered defaults.
5. Initialize shadcn/ui using its official CLI and the current recommended Next.js setup.
6. Initialize shadcn/ui with `npx shadcn@latest init` (or the documented equivalent), then add only the official components required by the approved screens, interactions, and states. Inspect existing components before adding duplicates. Do not use `shadcn add --all` or bulk-install the catalogue by default; broad installation requires an explicit project-wide requirement and a documented justification. Verify current commands against the [shadcn CLI documentation](https://ui.shadcn.com/docs/cli). Do not manually recreate official components.
7. Initialize Storybook using `npm create storybook@latest` and choose the recommended Next.js + Vite framework unless existing custom Webpack/Babel requirements make it incompatible. Create stories for reusable and meaningful UI components; do not leave the installation as an unused shell.
8. Add Zod, Prisma, Playwright, jsdom, and Better Auth only where the product requirements need them. Use current official setup docs for the exact installed versions. Do not guess deprecated initialization commands or install overlapping test/browser stacks.
9. Configure environment variables using a committed `.env.example`; never commit real secrets.
10. Add useful scripts for development, Biome check/format, type checking, testing, Storybook, and production build.
11. Confirm the initial app runs, and that Biome, typecheck, and production build baseline checks pass before feature work. Confirm Storybook and tests only if the user requested their setup or the project already includes them. Record any baseline failure and resolve it before adding features.

Never claim all shadcn components were installed unless the CLI completed successfully and the installed files were inspected.

Follow [`../orchestrator/tooling-recovery.md`](../orchestrator/tooling-recovery.md) for all setup and tooling changes. It defines the evidence-driven setup procedure, three-attempt root-cause limit, version discipline, and milestone gates. Do not oscillate between major dependency versions or change configuration keys speculatively.

## Git commits during implementation

Create commits throughout development at coherent, meaningful milestones—not only at the end and not after every trivial edit.

- Commit each independently complete vertical slice, feature, meaningful fix, or infrastructure milestone once its relevant checks pass.
- Keep each commit atomic and focused; include the corresponding tests and documentation when they belong to that change.
- Use the mandatory English Conventional Commit format, including a non-empty body, from `skills/conventional-commits/SKILL.md`.
- Inspect the working tree and staged changes before every commit. Never include unrelated or user-owned changes.
- Do not push unless the user explicitly asks.
- Do not create commits that knowingly leave the project in a broken or incoherent state. If a work-in-progress checkpoint is necessary, explain its purpose and keep it internally consistent.
- At handoff, ensure all intended work is committed and report hashes and any remaining uncommitted changes.

## Live browser development

For Next.js UI work, make the implementation observable while it is being built:

1. Start the Next.js development server as soon as the initial application shell is ready.
2. Open the integrated browser available in the user's IDE/runtime and navigate to the exact route currently being implemented.
3. Keep that browser session and tab open throughout implementation. As routes or screens change, navigate the same tab to the relevant page rather than repeatedly closing and reopening browsers.
4. Keep the development server running so Next.js Fast Refresh/hot reload updates the visible page as code changes.
5. Use the live page for continuous visual inspection, interaction checks, and responsive validation—not only a final screenshot.
6. At handoff, leave the preview open and the dev server running when the environment supports persistent sessions and the user can access them.
7. If no controllable integrated browser or persistent server session is exposed, state that limitation accurately and use the available browser/Playwright alternative. Never claim the user could see live updates if that capability was unavailable.

The browser is a shared feedback surface: prefer the page being actively developed, and keep it synchronized with the current implementation.

## Canonical project structure

Every new Next.js application must follow [`nextjs-project-structure.md`](nextjs-project-structure.md). Use its canonical folder ownership and naming rules rather than inventing a different layout per project. Create only folders required by actual code; do not create empty scaffolding. Document justified deviations in `docs/project/DECISIONS.md` and update `docs/project/ARCHITECTURE.md`.

## Component and dependency minimization

Treat shadcn/ui as a component source, not a mandate to install its entire catalogue. Before adding components, inspect the generated UI directory and existing imports, then map required components to the actual product screens and interactions. Add the smallest useful set with the official CLI. Do not run `shadcn add --all` by default, and do not install packages for hypothetical future features.

Before adding any dependency, document the concrete requirement, where it will be used, whether an existing/native capability is sufficient, and the expected maintenance/security cost. After implementation, inspect direct dependencies and imports; flag unused, duplicated, overlapping, or transitive packages that are not justified. Do not remove dependencies blindly from an established project.

## Architecture
- Use Next.js App Router.
- Prefer feature/domain-oriented organization. Keep route entry points thin and put domain behavior in feature modules.
- Keep shadcn primitives in the generated UI directory and compose them rather than duplicating them.
- Separate server and client components intentionally. Keep client boundaries as small as practical.
- Validate external input and form payloads with Zod at trust boundaries.
- Use Prisma through a centralized, environment-safe client module and explicit data-access boundaries.
- Use Better Auth for authentication when authentication is in scope; do not invent a custom auth system.
- Keep secrets and server-only code out of client bundles.
- Avoid unnecessary abstractions, premature service layers, and giant components.
- Preserve existing project conventions when enhancing an established codebase unless a migration is approved.

## Implementation expectations
- Build complete user flows, not isolated UI fragments.
- Include loading, empty, error, success, disabled, and validation states where relevant.
- Avoid dead buttons and fake functionality. If a UI prototype uses mock behavior, label it clearly and make interactions coherent.
- Use semantic HTML and accessible shadcn primitives.
- Make responsive behavior intentional across desktop, tablet, and mobile.
- Prefer server-side data access and rendering where appropriate; use client-side state only when interaction requires it.
- Keep configuration and environment requirements documented.

## Testing and Storybook workflow
Testing and Storybook are important quality tools, but they must be introduced in the right context—not installed automatically just because a new application is being created.

- **New project:** Do not create test infrastructure, install testing dependencies, initialize Storybook, or create placeholder test/story files unless the user explicitly requests those capabilities. Do not interpret the general stack preference as permission to bootstrap them. If requested, set up only the requested capability and document the setup.
- **Existing project with the relevant dependencies/configuration already installed:** Treat testing and Storybook as part of every applicable task. Add or update meaningful tests and stories alongside the implementation in the same task; do not defer them to a later phase.
- **Existing project without that infrastructure:** Do not silently introduce it. Implement the task using the existing conventions and ask/seek authorization only if adding the missing infrastructure is necessary to meet an explicit acceptance criterion.
- A task that does not affect UI components does not need an artificial Storybook story. A task with no meaningful behavior to test does not need a contrived test. Apply the tools where they provide real coverage.

Use the project's actual scripts and installed tooling; do not assume package scripts exist.
- TypeScript: run the configured type check.
- Lint: run the configured linter.
- Unit/component tests: use the chosen test runner and jsdom for DOM-based tests where appropriate.
- End-to-end/browser tests: use Playwright against the running application.
- Build: run the production build.
- Validate critical user journeys, form validation, auth boundaries, data access, and failure states as applicable.
- For UI work, follow the screenshot, responsive, interaction, and visual consistency requirements in `web-design-guidelines`.
- Fix failures caused by the change; do not weaken tests or suppress errors to get a green result.

## Existing projects
Inspect package manifests, lockfiles, Next.js version, component registry/configuration, Tailwind setup, Prisma schema, auth configuration, tests, and current architecture before changing anything. Do not rerun project initialization in an existing app. Do not install the whole shadcn catalogue retroactively without assessing project impact; add the missing official components required by the task. Explain material deviations and preserve working behavior.

## Standards compliance and repository hygiene

Before accepting a new or enhanced web project, inspect the actual repository against this skill and `nextjs-project-structure.md`. Verify that Biome is configured and is the sole lint/format tool for new projects, Storybook starts and has meaningful stories, the root route and feature ownership follow the canonical structure, and dependencies are used and justified. Do not accept ESLint/Prettier substitutions or missing Storybook as harmless deviations from the new-project standard. Existing-project deviations must be identified as pre-existing or newly introduced; do not migrate a mature project without authorization.

Inspect `.gitignore` and the complete Git diff for local databases (SQLite files and journals), generated build/test output, screenshots, traces, coverage, local environment files, secrets, and machine-specific artifacts. Keep migrations and seed fixtures where appropriate, but never commit a live local database or private user data. Ensure tests use isolated disposable data and cannot delete or mutate the user's real database.

## README hero image

Every new web application must include an original, project-specific hero image in the root README. Create it with the available image-generation capability after establishing the product identity and visual direction. Save it under `public/images/readme-hero.webp` (or a clearly justified equivalent asset path), optimize it for GitHub display, and embed it near the top of README.md below the title/introduction. The image should communicate the real product, feel intentionally art-directed, and remain legible and attractive at README display size. Do not use a generic stock image, unrelated abstract art, or a raw screenshot of an unfinished interface. Never depict functionality that the application does not provide. Add concise descriptive alt text and verify the image path and README rendering. If no image-generation tool is available, create an original, polished standalone SVG hero asset as the default fallback whenever the concept can be expressed as vector artwork (illustration, product concept, abstract composition, diagram, iconography, or editorial graphic). SVG is a genuine image asset and satisfies this requirement when appropriate; do not leave the hero absent merely because raster image generation is unavailable. Use a standalone file such as public/images/readme-hero.svg, embed it in README with descriptive alt text, and verify it renders on GitHub. Do not use a hand-written inline SVG fragment as a shortcut when a complete, reusable asset file is expected. If the concept specifically requires authentic photography, realistic photographic texture, or a real-world subject that vector artwork cannot honestly represent, use a legitimate relevant image source or report that precise limitation; never present an illustrative SVG as a real photograph.

## Definition of done
- [ ] Actual repository configuration and structure were checked against the personal Stack and canonical architecture.
- [ ] No live local database, secret, environment file, or machine-specific generated artifact is committed.
- [ ] Project was bootstrapped with create-next-app if it was a new project.
- [ ] Biome is the only linter/formatter; ESLint and Prettier are absent from new-project configuration.
- [ ] If Storybook was requested or already part of the project, it runs and contains stories for meaningful reusable UI components; otherwise it was not bootstrapped without authorization.
- [ ] Development commits were created at coherent milestones with valid Conventional Commit messages.
- [ ] The integrated live preview was kept open during implementation when supported.
- [ ] Stack decisions and any exceptions are documented.
- [ ] shadcn/ui was initialized officially and only the components required by the product were added; any bulk installation has a documented project-wide justification.
- [ ] Required dependencies and configuration are compatible and their actual commands were verified.
- [ ] Persistence, ORM, and authentication were selected from concrete product requirements; unnecessary infrastructure was not installed.
- [ ] Storybook configuration contains only installed, compatible addons and meaningful stories for real product components.
- [ ] If testing infrastructure was requested or already part of the project, critical user journeys have meaningful automated tests, including Playwright E2E coverage where browser flows are in scope; otherwise no testing stack was installed without authorization.
- [ ] Canonical `docs/project/` records are populated and consistent for substantial new applications.
- [ ] Environment variables are documented without exposing secrets.
- [ ] Implementation meets all acceptance criteria and handles relevant states.
- [ ] Responsive and accessible behavior is checked.
- [ ] Relevant lint, typecheck, tests, Playwright checks, and production build were run.
- [ ] Visual work was inspected in a real browser and defects were corrected.
- [ ] README includes an original, optimized project-specific hero image with descriptive alt text, and its rendering/path were verified.
- [ ] README and relevant documentation are current.
- [ ] Final report distinguishes passed, failed, and unrun checks.
