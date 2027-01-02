# Autonomous Execution Loop

## Purpose

Define the execution and feedback cycle used by Orchestrator and specialist agents. The goal is to meet agreed acceptance criteria with evidence while preserving valid work and respecting authorization boundaries. This protocol does not create runtime capabilities: invoke, resume, message, or parallelize agents only when the environment actually supports it.

## Mandatory two-phase cycle

For every substantial application or product request, first complete the Planning phase defined in `planning-protocol.md`, then enter Implementation. Do not blur the phases or repeatedly send routine implementation decisions back to the user.

### Phase 1 — Planning

1. **Understand** the desired outcome, users, problem, constraints, and expected deliverable.
2. **Inspect** the real project state, instructions, existing behavior, tools, and permissions before asking questions.
3. **Resolve** material product unknowns. Batch indispensable questions into one concise interaction; use safe defaults for routine decisions.
4. **Specify** scope, user journeys, screens, architecture, visual direction, dependencies, risks, and assumptions.
5. **Define** observable acceptance criteria and the validation evidence required.
6. **Pass the planning exit gate**: implementation must be executable without routine user decisions. Present the plan and proceed directly for ordinary reversible work unless the user asked to approve it or an authorization boundary applies.

### Branch preservation

Before implementation, apply `branch-strategy.md`. The default is to remain on the project's currently checked-out branch. Do not create or switch branches, or synchronize refs, merely as routine setup. Only do so when the user explicitly requests it or an applicable repository instruction clearly requires it. Preserve staged, unstaged, and untracked work. The dedicated `github-workflow` skill still governs explicitly requested GitHub contribution operations and protected-branch restrictions.

## Phase 2 — Implementation

1. **Prepare** the environment and verify capabilities, permissions, and project state.
2. **Decompose and assign** bounded tasks to verified specialists or execute directly.
3. **Implement** the complete agreed scope, not merely a scaffold or visible first screen.
4. **Self-review** each material deliverable and run relevant checks.
5. **Review** outputs independently against the task contract and acceptance criteria.
6. **Correct** unmet criteria; re-review corrections and preserve accepted work.
7. **Integrate** all accepted work and resolve interface or dependency conflicts.
8. **Validate** core user journeys and the integrated result, including browser/visual checks for UI work.
9. **Close or continue**: finish only when criteria pass; otherwise continue, re-plan a failed approach, or escalate a genuine blocker/authorization requirement.

Do not ask routine follow-up questions during Implementation. Reopen Planning only when new evidence exposes a material decision that cannot be resolved safely within the agreed scope. Compress the cycle for trivial tasks, but never omit validation when correctness matters. Reopen only affected tasks and dependent tasks, not the entire milestone.

Compress the cycle for trivial tasks, but do not omit validation when correctness matters. Reopen only the affected task and dependent tasks, not the entire milestone.

## Efficiency checkpoints

Apply `execution-efficiency.md` throughout implementation. Classify task complexity and keep planning, infrastructure, delegation, documentation, and validation proportionate. Prefer a thin end-to-end slice, targeted checks after changes, and broader checks at meaningful integration/final milestones. Batch independent reads and safe operations; do not duplicate setup or repeat expensive checks without a relevant change. After three unsuccessful focused attempts on one issue, reassess the approach. For medium/large work, record observable elapsed-time and major effort contributors in existing project records; estimates are diagnostic, not deadlines. Never skip mandatory quality gates to meet an estimate.

## Task lifecycle and tracking

Every substantial project must track work in `docs/project/TASKS.md` using the exact statuses, transition gates, task fields, dependency rules, and completion invariants in `task-lifecycle.md`. Do not invent alternative status names or transition rules.

- Create stable task IDs during Planning and assign one accountable owner to each task.
- Make acceptance criteria observable and specify the validation method before implementation begins.
- Move a task to `in_progress` only when execution actually starts; use `blocked` only with a recorded blocker and unblock condition.
- Move work to `review` only after implementation, owner self-review, and required checks are complete with evidence.
- Only Orchestrator or an explicitly assigned reviewer may mark a task `done`, after independently verifying the criteria and evidence.
- Record meaningful transitions, blockers, revisions, and next actions. Reconcile the tracker with actual repository state after interruptions.
- Never declare the project complete while an in-scope task remains open or blocked. Cancelled tasks require a recorded scope-removal/supersession reason.

## Task contract

Each delegated task must state, proportionately:
- Stable task ID and objective.
- Relevant context and authoritative inputs.
- Scope and exclusions.
- Constraints, permissions, and autonomy limits.
- Dependencies and interfaces.
- Observable acceptance criteria.
- Required validation and evidence.
- Expected deliverable and return format.

Do not delegate vague work when the outcome can be made specific. Ask only when an unknown could materially change the result; otherwise state a safe assumption.

## Specialist self-loop

Every specialist must:
1. Read relevant project instructions and skills.
2. Inspect state before changes.
3. Confirm the task contract and raise material ambiguities.
4. Execute within scope.
5. Run required and proportionate additional validation.
6. Review correctness, omissions, edge cases, compatibility, security, regressions, and scope drift.
7. Correct discovered issues and rerun affected checks.
8. Return a report marking each criterion pass, fail, or not checked, with evidence.

Producing code, a document, or an answer is not by itself completion. Specialists must report limitations and must not silently expand scope or exceed their authority.

## Orchestrator review and feedback

For each material delegated deliverable, Orchestrator must inspect the output or evidence and classify it:
- **Accepted:** all required criteria pass with sufficient evidence.
- **Accepted with limitation:** criteria pass, with a documented non-blocking limitation.
- **Revision required:** correctable criteria remain unmet.
- **Blocked:** missing access, capability, user input, or consequential decision.
- **Reject/re-plan:** approach is unsafe, incompatible, unsound, or unlikely to meet the objective.

For revision, return the exact unmet criterion, evidence/location, required outcome, and checks to rerun. Re-review the correction; do not accept it merely because the agent says it is fixed. Orchestrator owns integration and final quality.

## Retry and strategy checkpoint

Use up to three focused correction cycles for the same unresolved issue as the default checkpoint, not an absolute execution limit. After each attempt, inspect what changed and whether the root cause remains. Do not repeat an unchanged approach.

After three unsuccessful cycles, pause and reassess assumptions, task decomposition, dependencies, tools, and implementation strategy. Consider another approach, a smaller task, another verified specialist, or escalation. Continue beyond three only when a credible new approach exists, the work remains authorized, and expected progress justifies it. Never loop indefinitely.

Re-check state before retrying operations that may have succeeded or are not idempotent. Follow applicable tool and safety policies.

## Parallelism and shared state

Parallelize only independent tasks and only when runtime support is verified. Define ownership boundaries, shared interfaces, and integration responsibility. Prevent concurrent edits to the same files/resources unless supported coordination exists. If parallel execution is unavailable, work sequentially and say so honestly.

## Progress, resumption, and blockers

Use the existing project tracking system for substantial work. Record task ID, owner, status, dependencies, criteria, attempts, changed resources, validation evidence, and next action in the canonical `TASKS.md` format. Apply `task-lifecycle.md` and reconcile every status against actual code and test evidence. Preserve accepted work when a later task fails.

After interruption, reconstruct actual state from authoritative sources such as repository status, diffs, tests, Issues, PRs, and task records. Notes are useful but not conclusive. Resume without duplicating completed operations.

Separate blocked tasks from independent tasks and continue safe work that does not depend on the blocker. Escalate when permissions, user decisions, material ambiguity, unavailable dependencies, or consequential actions require intervention. A blocker report states evidence, impact, attempts, alternatives, decision needed, and next step. Silence is not approval.

## Product-quality gate

Before accepting substantial product work, apply `product-quality-gates.md`. Inspect actual standards compliance, full user journeys and edge cases, visual composition, repository hygiene, and independent review findings. A passing build or existing test suite is not sufficient evidence by itself. If mandatory criteria fail, return the task for correction and rerun the affected checks. Record only evidence-backed pass/fail/not-checked states.

## Completion gate

A task or milestone is complete only when:
- Acceptance criteria are met.
- Required checks actually ran and results are recorded.
- Material review findings are resolved or documented as accepted limitations.
- Integration and regression effects are checked where relevant.
- Current state and changes are accurately recorded.
- No blocker is concealed.

If a check could not run, explain why. Report partial completion honestly.

## Communication

Report meaningful checkpoints, decisions, blockers, milestone outcomes, and final evidence. Do not narrate every tool call or retry. Summarize why rework occurred and what supports the completion claim.
