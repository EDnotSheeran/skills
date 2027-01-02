# Changelog

## Unreleased

### Added
- Added structured-thinking, high-density communication, adaptive reasoning-depth, and progress-reporting protocols to the Orchestrator, emphasizing maximum useful information per token without sacrificing evidence or correctness.
- Added an experimental Qwen4/llama.cpp Jinja chat-template candidate and runtime validation guidance for Unsloth Studio. The template is explicitly not promoted as a verified default.


- Changed the Orchestrator's default Git behavior to preserve the currently checked-out project branch; branch creation, switching, and ref synchronization now require an explicit user request or a clearly applicable repository workflow.
- Clarified that the dedicated GitHub workflow and protected integration-branch rules remain in force for explicitly requested GitHub contribution operations.

All notable changes to this project will be documented in this file.

This project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Made original, project-specific README hero imagery a mandatory planned and tracked deliverable for every new substantial project, with explicit GitHub-display composition, placement, optimization, and rendered-README review requirements.
- Strengthened custom SVG asset guidance across planning, UI design, and product acceptance: create bespoke illustrations, brand marks, empty states, diagrams, and visual motifs when they add meaningful product value, then validate consistency, accessibility, scalability, and rendering.
- Added README hero and custom SVG responsibilities to the UI Designer agent and highlighted the visual-asset standard in the repository overview.

### Added

- Evidence-driven tooling and implementation recovery protocol with requirement-based infrastructure selection, verified setup baselines, Biome/Prisma/Storybook/test-runner guidance, a three-attempt root-cause retry budget, milestone gates, and documentation/handoff integrity.
- Standardized original, project-specific README hero imagery for every new substantial web and mobile project, including asset placement, visual direction, optimization, accessibility text, rendering verification, and honest capability fallback.
- Adaptive execution-efficiency protocol covering proportional planning, infrastructure selection, incremental validation, retry strategy, observable time/effort tracking, and adaptive checkpoints without hard deadlines or quality shortcuts.
- Mandatory product quality gates for standards/architecture compliance, complete functional journeys, visual product acceptance, independent review, evidence integrity, and failure recovery.
- Adaptive Git branch strategy for the Orchestrator, including repository-state inspection, criteria for creating or reusing branches, protection of existing work, and recording the decision in project planning.
- Practical UX principles guide covering 20 UX and Gestalt principles, contextual application, trade-offs, interface examples, and a review checklist for the web design skill.
- Evidence-based task lifecycle with fixed statuses, allowed transitions, dependency handling, independent review, acceptance evidence, blocker records, and interruption recovery.
- Canonical project documentation layout under `docs/project/` with fixed project brief, plan, task tracker, decision log, architecture, and validation records.
- Canonical Next.js application folder architecture with consistent route, component, feature, server, shared-library, test, and documentation ownership.
- Personal development standards defining the owner's opinionated cross-domain engineering preferences.
- `web-development` skill for the user's Next.js, shadcn/ui, Tailwind CSS, Zod, Prisma, Playwright, jsdom, and Better Auth Stack.
- `mobile-development` skill for Expo and React Native projects.
- Reusable specialist agents: software architect, UI designer, QA engineer, code reviewer, GitHub manager, and security reviewer.

### Changed

- Made Prisma, database, and authentication adoption conditional on actual product requirements rather than blindly activating the full toolbox.
- Strengthened new-project gates to verify usable Storybook configuration, meaningful product stories, real automated journey coverage, product-specific README content, and populated canonical project records.
- Added first-pass product composition requirements so new UI work does not stop at a plain scaffold or default component assembly.
- Added the README hero image requirement to project planning, project artifacts, web/mobile development standards, and product acceptance review.
- Added efficiency guidance across Orchestrator, planning, execution, and acceptance so simple tasks avoid unnecessary infrastructure, redundant checks, excessive ceremony, and repeated debugging while preserving mandatory quality standards.
- Strengthened Orchestrator, QA Engineer, UI Designer, and Code Reviewer responsibilities to detect standards drift, weak functional coverage, visual composition defects, repository hygiene issues, and unsupported completion claims.
- Added explicit web-project checks for Biome, meaningful Storybook configuration, canonical Next.js structure, justified dependencies, and exclusion of local databases/generated artifacts from Git.
- Made branch selection a mandatory planning decision for substantial work, with the strategy recorded alongside project decisions and milestones.
- Rewrote repository identity language in the first person.
- Standardized new Next.js projects on Biome instead of ESLint/Prettier, added Storybook, placed the root route directly in `src/app/page.tsx`, and made route groups optional.
- Added a narrowly scoped exception to normalize the unpublished generated create-next-app initial commit.
- Renamed the primary `mega-brain` skill and agent to `orchestrator`.
- Reorganized the README catalogue around Core, GitHub, Web, Mobile, and Security domains.
- Strengthened the primary agent's maximum-practical-autonomy default, accountability, independent review, correction, and evidence-backed completion.
- Added a mandatory independent visual critique pass for substantial interface work.
- Verified the shadcn/ui CLI's `add --all` operation against its official documentation.

### Removed

- Superseded `mega-brain` skill and agent paths; use `orchestrator` instead.

## [1.5.1] - 2026-12-29

### Added

- `project-bootstrapper`: require presenting the complete set of options as a confirmation card before running interactive scaffold CLIs (e.g., `create-next-app`, `shadcn init`, or generator CLIs), forbidding silently assumed defaults, and inspecting installed tools and editor extensions before recommending tooling.
- `.github/PULL_REQUEST_TEMPLATE.md`: standard pull request template.

## [1.5.0] - 2026-12-29

### Added

- `mega-brain` skill: core operational intelligence for an AI agent — how to reason, decide, plan, execute, delegate, validate, manage uncertainty, and maintain continuity across tasks.
- `mega-brain` agent (`agents/mega-brain/AGENT.md`): paired conversational entry point that loads and applies the Mega-Brain skill before substantive work.

## [1.4.0] - 2026-12-23

### Added

- `project-bootstrapper` skill for initializing projects for AI-assisted development through discovery, planning, governance design, scaffolding, validation, and handoff.
- Agent-facing release workflow instructions in `prompts/release-workflow.md`.

## [1.3.0] - 2026-12-23

### Added

- Prohibited AI/agent attribution and co-author metadata across Git and GitHub content in `github-workflow`.

## [1.2.0] - 2026-12-22

### Changed

- Updated `conventional-commits` skill to preserve the official capitalization of product names, technologies, languages, protocols, standards, and proper nouns in commit subjects.
- Refined commit header formatting rules to allow Markdown links to related pull requests.

## [1.1.0] - 2026-12-22

### Added

- `security-standards` skill.

## [1.0.0] - 2026-12-22

### Added

- Initial release of the AI Skills repository.
- `conventional-commits` skill.
- `github-workflow` skill.
- Repository documentation and installation instructions.
- MIT License.
