# Tooling and Implementation Recovery Protocol

## Purpose

Prevent setup churn, dependency confusion, configuration drift, and premature delivery. This protocol is mandatory for new application work and for any implementation that introduces or changes development tooling.

## 1. Decide what the product actually needs before installing infrastructure

Treat the personal Stack as an approved toolbox, not a command to install every technology in every project.

Before choosing persistence or infrastructure, answer from the product requirements:
- Is data needed only in one browser/device, or must it synchronize across users/devices?
- Is authentication, collaboration, sharing, backup, or server-side querying required?
- Does the existing project already have a database or service that should be reused?
- What is the smallest architecture that satisfies the acceptance criteria?

Use local storage or IndexedDB for a genuinely local, single-user app when that meets the request. Use Prisma and a database when durable server-side persistence, multi-device access, shared data, relational querying, or another concrete requirement justifies them. Do not add Prisma, SQLite, Better Auth, or an API layer merely because they appear in the personal Stack. Conversely, do not remove an explicitly required technology from an existing project without authorization.

Record the decision and its trade-offs in `docs/project/DECISIONS.md` and `ARCHITECTURE.md` for substantial projects.

## 2. Establish a verified baseline before feature work

After scaffolding:
1. Inspect the generated manifest, lockfile, scripts, framework version, configuration, and actual installed package versions.
2. Run the smallest official baseline commands: dependency install if needed, Biome check, typecheck, and production build. Run Storybook's own build/start validation after its setup.
3. Confirm each command exists in `package.json`; never assume a script name.
4. Record baseline failures separately from defects introduced by feature work.
5. Do not begin adding product features while the scaffold or core toolchain is in an unknown/broken state.

Use the exact installed versions and their matching official documentation. Do not infer compatibility from package names or latest-version assumptions.

## 3. Tool setup must be evidence-driven and bounded

For each tool, define the intended outcome and a verification command before setup. Use the official setup path for the installed framework/version.

- Read current official docs or installed package docs before using unfamiliar CLI flags, configuration keys, or version-specific APIs.
- Prefer the package manager and lockfile already selected by the project.
- Do not mix major versions or migrate versions during troubleshooting unless the incompatibility is confirmed and the migration is necessary.
- Do not run multiple scaffolders or initialization commands against the same project.
- Do not add packages just to silence an error before identifying which package owns the missing API or plugin.
- After installing, inspect the manifest and lockfile and verify the imported package actually exists.
- Keep configuration minimal. Remove template addons, sample stories, demo assets, and unused packages that are not part of the product or intended documentation.

### Biome

Biome is the sole linter and formatter for new web projects. Do not add ESLint or Prettier.

- Use the configuration schema matching the installed Biome version.
- Read the official schema/docs or `biome explain` output before inventing configuration keys.
- Start from the smallest valid configuration, then add only supported overrides that solve a demonstrated issue.
- Never add broad file exclusions, disable recommended rule groups, or create many file-specific suppressions merely to force a green check.
- Distinguish generated/vendor files from first-party source. Prefer narrow ignore patterns for generated outputs.
- Run `npx biome check <changed-paths>` first, then `npx biome check .` at the integration gate.
- If Biome reports a real defect, fix the code. If a rule is inappropriate for a known generated/vendor file, use the narrowest documented override and explain it.

### Prisma and database setup

- Select a Prisma major version deliberately; do not alternate between Prisma 6 and 7 to make commands pass.
- Follow the official setup guide for that exact major version and the installed database adapter/provider.
- Before running migrations, inspect the schema, datasource configuration, environment variables, and current database target.
- Use a disposable local/test database for development and tests. Never point tests or destructive commands at the user's real database.
- Do not repeatedly run `init`, `generate`, `migrate`, or reset commands without checking what already exists and what the prior command changed.
- A failed Prisma command requires reading the complete error and checking installed versions/configuration before choosing the next step.
- If the selected Prisma version is incompatible with the environment, compare the supported alternatives once, choose a coherent version, and update all related packages/configuration together. Do not oscillate.

### Storybook

- Storybook must be a working component workshop, not merely dependencies and generated sample files.
- Use one framework integration compatible with the installed Next.js and Storybook versions.
- Every configured addon must exist in the manifest and be compatible with the selected Storybook version. Remove addons that are not installed or needed.
- Replace generated demo stories with meaningful stories for actual product components, including representative variants and important states.
- Include stories for core UI building blocks and feature components where useful; do not create stories for every trivial wrapper mechanically.
- Run the Storybook build or supported test command and fix configuration errors. A config file existing is not proof Storybook works.

### Tests and browser tooling

- Add tests for actual behavior, not just framework presence.
- Unit/component tests should cover validation, state transitions, edge cases, and meaningful component behavior.
- Playwright E2E tests should cover the critical user journeys end to end, including persistence/reload and failure or validation states where relevant.
- Ensure the browser binary/provider and required test dependencies are installed and compatible.
- Do not install multiple overlapping browser test stacks without a concrete need.
- If a test runner has no meaningful tests, do not report the test suite as validating the product.

## 3A. Plan CLI operations before execution

Before running any project generator, framework CLI, component registry CLI, test/browser installer, or setup wizard:
1. Identify the exact desired outcome and the smallest supported command that achieves it.
2. Read the current official documentation for the installed/selected version. Verify every non-obvious flag, positional argument, interactive prompt, default, and package-manager behavior.
3. Inspect the target directory and existing configuration so the command will not overwrite or duplicate setup.
4. Determine whether the CLI installs dependencies, runs lifecycle scripts, downloads binaries, creates agent instructions/Skills, modifies `AGENTS.md`, registers extensions/MCP servers/hooks, changes Git state, or performs network writes.
5. Prepare one complete, non-interactive invocation where supported. Prefer explicit options over repeated interactive guessing, but do not invent flags or suppress meaningful prompts.
6. If the CLI has unsafe or unnecessary secondary behavior, use a documented opt-out. If no safe opt-out exists, stop and request separate approval under `security-standards`; approval for the parent tool does not authorize secondary installations.
7. Execute once, inspect the complete output and resulting diff, and verify only the intended setup was performed.

Do not use trial-and-error as a substitute for documentation. A retry is justified only by a new, evidence-backed hypothesis. Do not blindly repeat initialization commands or install entire registries/catalogues as a convenience.

### Component and dependency selection

Install only the components and packages required by the product's approved screens, journeys, states, and architecture. Before adding a component catalogue or package group, identify the actual required members and compare the cost of selective installation with bulk installation. Bulk installation (such as a CLI `--all` option) is not the default and requires a concrete project-wide need; it must not be used merely to pre-populate a toolbox. After setup, inspect the manifest, lockfile, generated files, and imports; remove unused additions only when safe and authorized. Record material deviations and justify any broad installation.

## 4. Failure recovery and retry budget

After any failed command:
1. Capture the full error and exit code.
2. Inspect current files, package versions, lockfile, generated output, and partial side effects.
3. State one testable root-cause hypothesis.
4. Consult the authoritative docs for the exact installed version.
5. Make one minimal correction and run the narrowest confirming command.

Allow at most **three focused attempts per root cause**. A retry counts as focused only if it tests a materially different, evidence-backed hypothesis. Re-running the same command, changing random config keys, reinstalling packages without cause, or switching major versions speculatively does not count as progress.

After three unsuccessful attempts:
- Stop the current approach.
- Summarize the confirmed facts and remaining uncertainty.
- Choose a simpler compatible alternative that still meets acceptance criteria, or isolate the blocker.
- Update the plan/decision record when the architecture changes.
- Continue independent work that does not depend on the blocker.

Do not hide a failure by disabling lint rules, deleting tests, suppressing errors, pinning arbitrary versions, or claiming a setup step succeeded.

## 5. Milestone gates

Use explicit gates for medium and large projects:

**Gate A — Scaffold:** app starts, baseline typecheck/build pass, expected folder structure exists.

**Gate B — Tooling:** Biome works, Storybook builds with real stories, test runner launches, environment configuration is documented. Any justified non-applicable tool is recorded as a decision.

**Gate C — Vertical slice:** one complete primary user journey works end to end with meaningful tests and real browser inspection.

**Gate D — Feature completion:** remaining in-scope journeys, empty/loading/error/validation states, persistence, and responsive behavior are implemented.

**Gate E — Acceptance:** independent visual critique, functional QA, code review, full relevant checks, README/docs review, and evidence-backed task closure.

Do not mark an entire project complete when only Gate A or B has passed. Do not delay all validation until Gate E.

## 6. Visual implementation is not a scaffold exercise

For a new user-facing application, do not deliver the default create-next-app screen, a plain form, or a collection of unstyled controls as the first complete implementation.

Before coding, establish:
- Product identity and a clear visual concept.
- Information architecture and the primary user journey.
- Page composition, content hierarchy, typography, spacing, surface treatment, and responsive behavior.
- Realistic sample content and meaningful empty, populated, loading, and error states.

Implement the complete initial screen as a coherent product experience. Compare the browser rendering against the plan, not merely against whether controls exist. The first screenshot must be reviewed critically before adding polish elsewhere. Fix weak hierarchy, generic template appearance, accidental whitespace, unbalanced proportions, and incomplete states before acceptance.

For a simple product, visual quality comes from deliberate composition and detail—not from adding unnecessary dashboards, navigation, charts, or decorative widgets.

## 7. Documentation and repository hygiene

For substantial new applications, create and maintain all canonical records in `docs/project/` as defined by `project-artifacts.md`. These records must contain real decisions and evidence, not empty templates. At minimum:
- `PROJECT.md`: product goal, users, scope, and core journeys.
- `PLAN.md`: implementation milestones and acceptance criteria.
- `TASKS.md`: tracked tasks and status.
- `DECISIONS.md`: stack, persistence, tooling, branch, and material trade-offs.
- `ARCHITECTURE.md`: actual implemented structure and data flow.
- `VALIDATION.md`: commands, results, screenshots/evidence, and unverified items.

The root README must be rewritten for the actual product. Remove the default scaffold text. Include a concise product description, original product-specific hero visual when the required image capability is available, actual features, tech stack, setup, environment variables, scripts, and testing instructions. Do not claim features or checks that do not exist.

Before commits, inspect the full diff and ensure no secrets, real local database files, generated build output, traces, coverage, or machine-specific artifacts are included.

## 8. Handoff integrity

Report each gate as passed, failed, or not checked. List exact commands and results. Distinguish installed dependencies from verified working tools, and source-level test files from tests that were actually executed. Do not claim the browser was kept open, a specialist reviewed the work, or a test passed unless the runtime provides evidence.
