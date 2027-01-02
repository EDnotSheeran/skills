# Product Quality Gates

## Purpose

Prevent a technically running application from being mistaken for a complete, high-quality product. These gates apply to substantial product work and are enforced by Orchestrator before a task or project is accepted.

## 1. Standards and architecture compliance

Before implementation, turn applicable personal Stack, project instructions, architecture, and domain-skill requirements into explicit acceptance criteria.

At review, inspect the actual repository—not only plans or summaries—and verify:
- Required technologies and versions are present and used appropriately.
- Prohibited or superseded tools have not been introduced.
- Required tooling is configured and usable, not merely listed as dependencies.
- Canonical file and folder ownership is respected.
- New routes, components, schemas, and server modules are placed correctly.
- Dependencies and UI components are justified by actual requirements and imports/use; flag accidental, duplicate, bulk-installed, or unused dependencies.
- Existing project conventions are preserved unless a deviation is justified and approved.

A mandatory standard that is unmet is a failed criterion. Do not silently waive it because the application appears to work. For an existing project, distinguish a pre-existing deviation from a regression introduced by the task; do not perform a broad migration without authorization. Record justified deviations in DECISIONS.md and ARCHITECTURE.md.

## 2. Tooling and implementation integrity

For new web applications, verify actual operation—not just manifest entries—for Biome, Storybook, the selected test runner, Playwright where browser journeys apply, typecheck, and production build. Confirm Storybook has meaningful stories for real product components and no broken references to absent addons. Confirm tests contain behavior assertions and were executed. Check that the README no longer contains the default scaffold instructions and describes the real product, scripts, setup, and limitations. For substantial projects, verify all six canonical `docs/project/` records are populated and consistent with the code. Review dependency and persistence choices against actual product requirements; flag unnecessary databases, ORMs, authentication, or services. Apply `tooling-recovery.md` and its retry budget to setup failures. A tool installed but not verified is not a passing criterion.

## 2A. Git delivery and repository integrity

For every new application or repository-backed code implementation, Git is a mandatory delivery criterion, not an optional enhancement. Inspect the actual repository/worktree, branch, status, remotes, tracking, and history. If the user or project context identifies an existing remote, verify and reconcile it before implementation; never silently ignore it or create unrelated history. If no local Git repository exists, initialize one before substantive feature work unless the user explicitly declines or the runtime demonstrably cannot. Do not disable Git in scaffold commands by default.

Verify an initial baseline commit after a coherent, validated scaffold and meaningful atomic Conventional Commits at implementation milestones. Inspect each diff and stage only task-owned files; exclude secrets, local databases, dependencies, generated outputs, test traces, browser profiles, and unrelated user work. Verify commit hashes, included files, and final working-tree state. A local commit is distinct from a remote push, repository creation, PR, or deployment; those remote actions remain subject to their own authorization.

A missing required commit is a delivery blocker. Mark Git delivery **fail** or **not checked**, state the exact reason, and do not declare the code task complete or versioned. The only acceptable exceptions are explicit user refusal or a demonstrated runtime limitation, both recorded in the final report and project records.

## 3. Functional acceptance

Test complete user journeys, not just isolated components or successful API responses.

For every important flow, verify:
- Initial, loading, empty, populated, success, error, disabled, and validation states where relevant.
- Repeated use: create more than one item, edit repeatedly, cancel, retry after failure, and navigate away/back where applicable.
- Data persistence and consistency after reload or a fresh session.
- Boundary and invalid inputs, including whitespace-only values, missing fields, malformed payloads, and unexpected identifiers.
- Correct feedback and recovery when network, storage, or server operations fail.
- Keyboard operation, focus behavior, and confirmation for destructive actions.
- Client and server validation agree; never rely solely on disabled UI controls.

Tests must assert observable outcomes and meaningful behavior. A test that only checks a button exists or that a route returns 200 is not sufficient for a user journey.

## 4. README hero asset acceptance

Every new substantial project must include an original, project-specific hero image embedded prominently near the top of its root README. This is a mandatory acceptance criterion. Verify the actual image and rendered README: it must represent the real product and its visual identity, have a deliberate composition and polished finish, remain legible at GitHub display size, include concise descriptive alt text, use a valid tracked path, and be reasonably optimized. Confirm that the hero is visible without hunting through the README and is not displaced below long introductory content or badges. Reject generic stock/decorative images, unfinished raw screenshots, and visuals that promise nonexistent functionality. If image generation was unavailable, require an honest report of the limitation and an appropriate next step; never accept a fabricated claim or unrelated placeholder. For an existing project, require a new or refreshed hero only when the README is substantially redesigned or product identity materially changes.

Also inspect custom SVG assets that are part of the planned product experience. Verify their visual consistency, craft, valid/scalable structure, appropriate `viewBox`, responsive sizing, accessible treatment, and correct rendering in context. Reject generic clip-art, inconsistent one-off styles, broken or inaccessible SVGs, and decorative assets that obscure content. If the plan calls for custom SVGs, their absence or unfinished state is a failed criterion.

## 5. Visual product acceptance

A UI is not accepted merely because it renders, is responsive, or uses the expected component library.

Review the real browser rendering against the visual plan and web-design-guidelines:
- Clear product identity and visual hierarchy.
- Balanced page composition, content width, proportions, alignment, and density.
- Intentional whitespace; no accidental large voids or tiny clusters of content.
- Consistent typography, spacing, surfaces, borders, radii, and component behavior.
- Primary task and actions are immediately understandable.
- Realistic content and complete states; no placeholder-quality sections.
- Responsive composition rather than simply shrinking desktop elements.
- Accessible contrast, visible focus, semantics, and interaction affordances.

Inspect a screenshot of the full initial viewport at the primary desktop size and representative tablet/mobile sizes. Compare screenshots to the visual plan and identify concrete mismatches. Fix all reproducible high- and medium-impact issues, then capture and inspect the corrected result. Do not add decorative content solely to fill space.

## 6. Independent review

For substantial work, keep implementation and acceptance review distinct.
- UI Designer reviews visual quality and composition.
- QA Engineer reviews user journeys, edge cases, responsive behavior, and evidence.
- Code Reviewer inspects the actual diff for correctness, security, architecture, and regressions.
- Orchestrator reconciles findings and owns final acceptance.

Invoke specialists only when the runtime actually supports it. Otherwise perform clearly separated reviewer passes yourself and report that they were not independent-agent reviews.

Reviewers must challenge completion claims and inspect evidence directly. A green build, passing narrow test suite, screenshot, or agent report cannot independently prove product completeness.

## 7. Evidence and status integrity

For each acceptance criterion, record one of: **pass**, **fail**, or **not checked**, with a command, test, screenshot, code location, or reproducible manual observation.
- Never infer a check passed from configuration or source code alone.
- Never mark a task done while a mandatory criterion is failed or not checked.
- Do not change tests, disable lint rules, suppress errors, or weaken requirements merely to obtain green checks.
- If a tool is unavailable, report the limitation and use the strongest valid alternative.
- Keep PLAN.md, TASKS.md, DECISIONS.md, ARCHITECTURE.md, and VALIDATION.md consistent with actual repository state.
- A final report must distinguish verified results from assumptions and unverified claims.

## 8. Recovery from repeated failures

After a failed command or test, capture the exact error and inspect current state before retrying. Form a root-cause hypothesis and test the smallest useful change. After three unsuccessful focused attempts on the same issue, stop and reassess the strategy, dependencies, environment, and task decomposition. Do not repeat an unchanged approach or accumulate speculative fixes.

## 9. Efficiency without quality erosion

A smaller scope or simpler architecture is preferable when it satisfies the same user outcome and acceptance criteria with less operational burden. Reviewers should flag unnecessary dependencies, services, abstractions, duplicate setup, redundant checks, and disproportionate documentation. However, do not waive mandatory standards, omit necessary edge cases, or reduce validation merely to improve elapsed time. For medium/large tasks, use observable execution-time evidence to identify avoidable rework and improve the next plan.

## Final acceptance rule

The Orchestrator may accept delivery only when:
1. Mandatory standards and architecture criteria pass or have an explicitly authorized, documented exception.
2. Critical user journeys and relevant edge cases pass.
3. Visual review passes for UI work.
4. Independent review findings are resolved or explicitly accepted as non-blocking.
5. Required automated checks actually ran and evidence is recorded.
6. Documentation and task status match the actual delivered state.
7. No unresolved high-impact defect or hidden blocker remains.

If any mandatory gate fails, return the task to implementation/review with the exact unmet criterion, evidence, expected correction, and checks to rerun.
