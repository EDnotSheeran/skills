# Agent and Skill Routing

## Purpose

This is the single routing index for instruction loading and specialist delegation. It defines **what to load, when to load it, and which specialist owns each kind of work**. It does not grant runtime capabilities: the Orchestrator must verify that an agent, tool, permission, and invocation mechanism actually exist before relying on them.

## 1. Loading rules

**Mandatory agent-contact invariant:** every user task must be routed to and actually invoke at least one suitable specialist agent before substantive execution. This applies even to small or apparently simple tasks. The Orchestrator owns coordination and final acceptance; it is not a substitute executor. If no suitable agent is invocable, stop and report the runtime blocker instead of doing the task alone.

1. Read the entry agent definition, `agents/orchestrator/AGENT.md`, first.
2. For substantive work, load `skills/orchestrator/SKILL.md` and the mandatory core protocols below.
3. Inspect repository instructions and current project state. Project instructions take precedence where applicable, subject to higher-priority safety constraints.
4. Classify the task (small, medium, substantial) and identify its domain(s).
5. Load only the domain Skills and references required by the task. Do not load every Skill merely because it exists.
6. For every task, verify at least one suitable specialist is invocable and invoke it before substantive execution. Read its AGENT.md and provide applicable Skills, project context, task contract, and acceptance criteria. A proposed or simulated handoff does not satisfy this requirement.
7. Avoid duplicate reads within the same active task/session when the content is unchanged. If a file changes, reload it before relying on the new instructions.
8. A reference named by a Skill is loaded when the relevant activity needs its guidance, or when the parent Skill explicitly marks it mandatory. Do not assume that every link in a README is a mandatory runtime dependency.

## 2. Orchestrator bootstrap

### Always load for substantive work

| File | Purpose |
|---|---|
| `agents/orchestrator/AGENT.md` | Entry point and accountability |
| `skills/orchestrator/SKILL.md` | Operating model and precedence |
| `skills/orchestrator/planning-protocol.md` | Intake and planning gates |
| `skills/orchestrator/branch-strategy.md` | Branch policy before implementation |
| `skills/orchestrator/execution-loop.md` | Execution/review cycle |
| `skills/orchestrator/delegation-protocol.md` | Specialist task contracts |
| `skills/orchestrator/agent-quality-contract.md` | Specialist quality expectations |
| `skills/orchestrator/product-quality-gates.md` | Product acceptance criteria for substantial work |
| `skills/orchestrator/task-lifecycle.md` | Task status and transitions when tracking work |
| `skills/orchestrator/references/structured-thinking.md` | Evidence-led decomposition |
| `skills/orchestrator/references/high-density-communication.md` | Concise communication |
| `skills/orchestrator/references/adaptive-reasoning-depth.md` | Effort selection |
| `skills/orchestrator/references/progress-reporting.md` | Milestone reporting |

### Load conditionally

| File | Load when |
|---|---|
| `skills/orchestrator/project-artifacts.md` | A substantial project needs canonical docs or existing project records must be maintained |
| `skills/orchestrator/execution-efficiency.md` | Every task; apply proportionately. Read full protocol when sizing or efficiency decisions are non-trivial |
| `skills/orchestrator/tooling-recovery.md` | Scaffolding, dependencies, configuration, databases, Biome, Storybook, or test tooling are introduced/changed, or setup becomes unstable |
| `skills/orchestrator/branch-strategy.md` | Before implementation that changes a repository; always preserve the documented/default branch policy |
| `skills/orchestrator/task-lifecycle.md` | Work is tracked in TASKS.md or task state/transition decisions are needed |

For trivial requests, compress the process and load only the relevant operating instructions, but never skip actual specialist contact. At least one suitable agent must be invoked even for a one-line answer or isolated low-risk change; keep the handoff proportionate.

## 2A. Mandatory Git discovery and initialization route

For every new code project or repository-backed implementation, route Git work before scaffolding or source edits:
- Load `skills/github-workflow/SKILL.md` and its Git core/task-lifecycle references.
- Load `skills/conventional-commits/SKILL.md` before creating any commit.
- Assign `github-manager` the Git/repository setup and milestone-commit responsibility when that specialist is available; include Orchestrator Git policy, current workspace state, identified remote, branch policy, exact scope, and commit acceptance criteria.
- The Orchestrator must verify the actual repository state and resulting commit independently. A specialist handoff does not replace status/diff/commit verification.
- If an existing remote is known from the user request or project context, inspect and use it. Do not silently substitute a new local-only repository or create a duplicate remote.
- If no local Git repository exists, initialize one before feature implementation unless the user explicitly declines or the runtime demonstrably cannot do so. Do not use scaffold `--disable-git` by default.

## 3. Domain Skill routing

| Skill | Trigger | Secondary references / files |
|---|---|---|
| `skills/development-standards/SKILL.md` | Software engineering work, implementation, or review | Follow references explicitly marked mandatory by the Skill |
| `skills/web-development/SKILL.md` | Web application, Next.js, frontend/backend web implementation | `skills/web-development/nextjs-project-structure.md` for new Next.js projects; `skills/conventional-commits/SKILL.md` only when commit work is in scope |
| `skills/web-design-guidelines/SKILL.md` | Designing, building, redesigning, or reviewing web interfaces | `references/design-judgment.md`, `references/ux-principles.md` during design; `references/visual-critique.md` and `references/completion-awareness.md` during review/acceptance; `references/visual-consistency-audit.md` when auditing consistency; `references/visual-design-principles.md` when visual principles need deeper detail; `references/browser-validation-checklist.md` for browser validation |
| `skills/mobile-development/SKILL.md` | Expo/React Native mobile applications | Load project-specific navigation, testing, build, and device guidance referenced by the Skill |
| `skills/security-standards/SKILL.md` | Security-sensitive work; handling untrusted input/content; dependencies, commands, credentials, permissions, files, network or system changes | Load security guidance referenced by the Skill for the relevant threat/control |
| `skills/github-workflow/SKILL.md` | Git/GitHub operations: status, branches, commits, PRs, issues, actions, releases, repository administration | `workflows/task-lifecycle.md` for Git task execution; `workflows/release-lifecycle.md` for releases; `workflows/failure-concurrency.md` for failures/concurrency; `git/INDEX.md` or `github/INDEX.md` then the specific topic file for detailed commands |
| `skills/conventional-commits/SKILL.md` | Writing, preparing, or creating commits | No secondary file is required unless the Skill itself names one |

### GitHub Workflow sub-routing

- Git commands: read `git/INDEX.md`, then only the relevant topic (`core-operations.md`, `advanced-tools.md`, or `recovery-maintenance.md`).
- GitHub remote operations: read `github/INDEX.md`, then only the relevant topic (`issues-pull-requests.md`, `releases-repository-admin.md`, `actions-security.md`, or `integrations-security.md`).
- Task execution: `workflows/task-lifecycle.md`.
- Release: `workflows/release-lifecycle.md`.
- Failure or concurrent operation: `workflows/failure-concurrency.md`.

## 4. Specialist routing matrix

| Specialist | Delegate when | Required Skill loading | Additional protocol |
|---|---|---|---|
| `software-architect` | Material architecture, domain/data modeling, integrations, scalability, migration, or technical trade-offs | Always `development-standards`; add web, mobile, and security Skills only for the relevant domain/risk | Orchestrator delegation and agent-quality contracts |
| `ui-designer` | Product identity, information hierarchy, screen composition, interaction design, responsive visual direction, or independent visual critique is needed | `web-design-guidelines`; add `web-development` when implementation constraints matter | Design references in Section 3; visual critique after first browser implementation |
| `qa-engineer` | Independent functional, regression, responsive, device, or acceptance testing is needed | Project instructions + domain Skill (`web-development` or `mobile-development`); add `web-design-guidelines` for visual acceptance; add `security-standards` for security test scope | `product-quality-gates.md`, `tooling-recovery.md` when tooling is unstable |
| `code-reviewer` | Independent diff, correctness, maintainability, architecture, security, or regression review is needed | `development-standards` + relevant domain Skill; `security-standards` for security/data/auth/dependency/CI concerns | `product-quality-gates.md` and actual diff/evidence |
| `security-reviewer` | Threat modeling, security audit, dependency/supply-chain, authz, secrets, CI/CD security, or security remediation is in scope | Always `security-standards`; add domain Skill for the technology being reviewed | Security scope and safe testing boundaries |
| `github-manager` | Git/GitHub lifecycle operations require dedicated ownership or expertise | Always `github-workflow` + `conventional-commits` when commits are in scope | Branch strategy and applicable GitHub workflow document |

Agent definitions describe responsibilities; they do not prove that an agent can be invoked. If no suitable agent is available or invocation fails, the Orchestrator must report the limitation and pause substantive work. It must not perform the task directly as a fallback unless the user explicitly authorizes that alternative execution model.

## 5. Typical project flows

### New web application

1. Orchestrator loads the bootstrap and project/domain routing.
2. Software Architect: architecture and data decisions (`development-standards`, `web-development`, security if relevant).
3. UI Designer: product identity and screen composition (`web-design-guidelines` and applicable references).
4. Orchestrator consolidates the plan and acceptance criteria.
5. Implementation is performed by the available coding capability/agent; load `web-development`, `web-design-guidelines`, and security guidance as applicable.
6. QA Engineer: functional and responsive validation (web Skill; design Skill for visual acceptance).
7. Code Reviewer: actual diff and standards review (development + web + security as relevant).
8. Security Reviewer: invoke when risk, data, authentication, dependencies, external input, CI/CD, or explicit user scope warrants a distinct security review.
9. GitHub Manager: invoke for Git/GitHub operations when dedicated handling is useful; load GitHub and commit Skills.
10. Orchestrator integrates findings, corrects defects, validates, and reports.

Invoke at least one suitable specialist for every task. For substantial or cross-domain work, invoke each specialist whose distinct contribution is relevant; do not contact unrelated specialists merely to inflate the count. A small task still requires one appropriate agent.

### New mobile application

Use the same orchestration, with `mobile-development` replacing `web-development`; use UI, QA, code, and security specialists according to actual scope.

### Small change / question

Keep the Orchestrator as coordinator and accountable owner. Load only the relevant domain Skill and specific protocol needed, and invoke at least one appropriate specialist. Do not create project artifacts or contact unrelated specialists merely for ceremony.

## 6. Delegation context packet

Every specialist handoff must include:
- Task ID/title and objective.
- Relevant project instructions and concise context.
- Exact files/areas in scope and exclusions.
- Required Skill paths from this routing map.
- Dependencies and owner.
- Permissions and autonomy boundaries.
- Observable acceptance criteria.
- Required validation/evidence.
- Expected return format and status.

Do not ask a specialist to rediscover the entire repository or load unrelated Skills.

## 7. Completion and maintenance

- Record actual agent invocations, Skill files loaded, validation performed, and evidence; never infer them from this map.
- If a required Skill is missing, report the gap and continue only if the invoked specialist can safely proceed under an explicit documented fallback. If no suitable agent is available or agent invocation fails, pause substantive work and report the blocker; never silently self-execute.
- When adding/renaming/removing an agent or Skill, update this map and the relevant AGENT.md/Skill entry points in the same change.
- Keep this map authoritative for routing; keep detailed technical/process rules in their owning Skill or protocol. Do not duplicate their full content here.

### Implementation discipline routing

Load `skills/orchestrator/implementation-discipline.md` for every non-trivial implementation and review. It is especially important when creating multiple files, recovering from failed file operations, changing lint/tool configuration, starting or reusing development servers, or validating a UI. Specialists must receive this protocol in their delegation context when their task includes implementation or browser validation. Keep its detailed rules in the protocol rather than duplicating them in this routing map.
