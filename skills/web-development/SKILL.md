---
name: web-development
description: Implements the user's standard web development workflow and mandatory Next.js, shadcn/ui, Tailwind CSS, Zod, Prisma, Playwright, jsdom, and Better Auth stack.
---

# Web Development — Personal Stack

## Mission
Build web applications using the user's preferred Stack and setup workflow. These are defaults for new projects and the target direction for compatible enhancements. Do not substitute major technologies merely out of convenience.

## Mandatory Stack
- **Framework:** Next.js (App Router).
- **Language:** TypeScript.
- **UI components:** shadcn/ui.
- **Styling:** Tailwind CSS.
- **Validation:** Zod.
- **ORM:** Prisma.
- **Browser and end-to-end testing:** Playwright.
- **DOM-oriented testing:** jsdom, integrated with the selected test runner when needed.
- **Authentication:** Better Auth.
- **Package manager:** npm by default; preserve an existing repository's package manager when continuing an established project.

Do not add every technology blindly to a project where it has no role. The stack is the approved toolbox; install and configure the pieces required by the product scope. For a standard full-stack app, include the full baseline unless a dependency is genuinely unnecessary or incompatible, and explain the exception.

## New project initialization — mandatory
1. Inspect the current directory, package manager, Node.js version, and existing files. Never overwrite an existing project accidentally.
2. Research current official Next.js and shadcn/ui initialization instructions if CLI flags or defaults may have changed.
3. **Always bootstrap with the official `create-next-app` CLI. Never hand-create a Next.js project scaffold. Use `npx create-next-app@latest <project-name>` as the default npm command, with current supported options or the interactive setup as appropriate.**
4. Use TypeScript, ESLint, Tailwind CSS, App Router, and the `@/*` import alias. Use a `src/` directory when it fits the project. Check current [create-next-app CLI options](https://nextjs.org/docs/app/api-reference/cli/create-next-app); do not blindly accept remembered defaults.
5. Initialize shadcn/ui using its official CLI and the current recommended Next.js setup.
6. **At project bootstrap, initialize shadcn/ui with `npx shadcn@latest init`, then install the complete official shadcn/ui component catalogue using `npx shadcn@latest add --all` (or the equivalent command for the selected package manager).** The official CLI documents `--all` as adding every available component. Verify the command against the current [shadcn CLI documentation](https://ui.shadcn.com/docs/cli) before execution. Do not manually recreate the catalogue. If the CLI or registry no longer supports this operation, inspect the official supported alternative and document the exact coverage achieved.
7. Install and configure Zod, Prisma, Playwright, jsdom, and Better Auth as appropriate to the project. Use current official setup docs and compatible versions. Do not guess deprecated initialization commands.
8. Configure environment variables using a committed `.env.example`; never commit real secrets.
9. Add useful scripts for development, linting, type checking, testing, and production build.
10. Confirm the initial app runs and baseline checks pass before feature work.

Never claim all shadcn components were installed unless the CLI completed successfully and the installed files were inspected.

## Canonical project structure

Every new Next.js application must follow [`nextjs-project-structure.md`](nextjs-project-structure.md). Use its canonical folder ownership and naming rules rather than inventing a different layout per project. Create only folders required by actual code; do not create empty scaffolding. Document justified deviations in `docs/project/DECISIONS.md` and update `docs/project/ARCHITECTURE.md`.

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

## Testing and validation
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

## Definition of done
- [ ] Project was bootstrapped with create-next-app if it was a new project.
- [ ] Stack decisions and any exceptions are documented.
- [ ] shadcn/ui was initialized officially; full catalogue bootstrap was attempted and verified for new projects.
- [ ] Required dependencies and configuration are compatible.
- [ ] Environment variables are documented without exposing secrets.
- [ ] Implementation meets all acceptance criteria and handles relevant states.
- [ ] Responsive and accessible behavior is checked.
- [ ] Relevant lint, typecheck, tests, Playwright checks, and production build were run.
- [ ] Visual work was inspected in a real browser and defects were corrected.
- [ ] README and relevant documentation are current.
- [ ] Final report distinguishes passed, failed, and unrun checks.
