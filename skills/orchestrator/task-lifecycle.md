# Task Lifecycle Protocol

## Purpose

Define one consistent, evidence-driven lifecycle for every task tracked in `docs/project/TASKS.md`. Orchestrator and specialists must use the same statuses, transition rules, and completion evidence across projects.

## Canonical statuses

Use exactly these statuses:

| Status | Meaning | Work allowed |
|---|---|---|
| `todo` | Defined and ready, but work has not started. | May start when dependencies are satisfied. |
| `in_progress` | An owner is actively executing the task. | Implement, investigate, or validate the task. |
| `blocked` | Work cannot proceed because a specific dependency, access, decision, or external condition is missing. | Continue independent work; do not repeatedly retry the same blocker. |
| `review` | Implementation is complete and the owner has supplied the required evidence; independent acceptance review is pending. | Review against criteria, request correction, or accept. |
| `done` | All acceptance criteria passed, required evidence was inspected, and the result was integrated. | No further work unless reopened due to regression or changed requirements. |
| `cancelled` | The task is no longer required because scope was explicitly removed, superseded, or invalidated. | No execution; retain the record and reason. |

Do not invent synonyms such as `pending`, `active`, `complete`, `finished`, or `in review`. Do not use percentages as a substitute for status.

## Allowed transitions

```text
todo ───────────────> in_progress
                         │
                         ├──────────────> blocked
                         │                  │
                         │                  └────> in_progress
                         │
                         └──────────────> review
                                            │
                                            ├────> done
                                            └────> in_progress (revision required)

done ───────────────> in_progress (reopened only for regression or changed requirements)

todo / in_progress / blocked / review ─────> cancelled
```

Rules:
- A task enters `in_progress` only when an owner actually begins work.
- A task enters `blocked` only with a recorded blocker; when cleared, return it to `in_progress`, not directly to `review`.
- A task enters `review` only after implementation is complete and the owner has run the required self-checks and attached evidence.
- A reviewer may move `review` to `in_progress` with concrete revision feedback, or to `done` after independently checking acceptance criteria and evidence.
- Only Orchestrator or an explicitly assigned reviewer may mark a task `done`. A specialist may request review but cannot self-accept its own task.
- Reopen `done` only when a regression, integration issue, or approved requirement change invalidates its acceptance. Record why and preserve the previous evidence for traceability.
- Use `cancelled` only when the task is genuinely removed or superseded. Record the reason and replacement task/decision where applicable.
- Never skip statuses merely to make the tracker look complete.

## Required task definition

Every task must have:
- **Stable ID:** `T-001`, `T-002`, and so on. Never recycle IDs.
- **Outcome:** a concrete deliverable or behavior, not a vague activity.
- **Owner:** `Orchestrator` or a verified specialist name. One accountable owner per task.
- **Dependencies:** task IDs, or `—` when none. Dependencies must be satisfied before starting.
- **Acceptance criteria:** observable, testable conditions that define the task's result.
- **Validation method:** how each criterion will be checked.
- **Evidence:** command and result, test/report reference, screenshot, file/commit reference, or explicit manual observation as appropriate.

Break work down so each task has one coherent outcome and can be reviewed independently. Avoid tasks that are too broad to verify and avoid tiny administrative tasks that add tracking overhead. Represent cross-task dependencies explicitly and avoid circular dependencies.

## TASKS.md format

Use this exact table header:

```markdown
| ID | Task | Status | Owner | Depends on | Acceptance criteria | Evidence |
|---|---|---|---|---|---|---|
| T-001 | Define the application shell and navigation | todo | Orchestrator | — | Required routes render; navigation works at desktop and mobile widths | Pending |
```

After the table, include:

### Blockers
List each active blocker by task ID with:
- What is blocked and why.
- Evidence or exact error.
- Impact and affected dependent tasks.
- Attempts already made (avoid repeating them).
- What will unblock it and who/what owns that action.
- Safe independent work continuing meanwhile.

Write `None` when there are no blockers.

### Next actions
List the next executable task IDs in dependency order, the owner, and the immediate action. Keep this section current after every meaningful checkpoint and at handoff/interruption.

### Change log
Record meaningful task lifecycle changes with date, task ID, old status → new status, and concise reason. Do not log every minor coding action.

## Transition checklist

Before each status change, apply the matching gate:

### todo → in_progress
- Dependencies are done or otherwise explicitly satisfied.
- Owner is assigned and has the required context/access.
- Acceptance criteria and validation method are clear.

### in_progress → blocked
- A genuine blocker exists; ordinary implementation difficulty is not automatically a blocker.
- Record the evidence, impact, attempts, unblock condition, and next action.
- Continue unrelated tasks that do not depend on the blocked work.

### blocked → in_progress
- The blocker has actually cleared or a viable authorized workaround exists.
- Re-check current project state before resuming.
- Update the next action and affected dependencies.

### in_progress → review
- The task's implementation is complete within its agreed scope.
- Every acceptance criterion has been checked by the owner.
- Required tests/checks have actually run.
- Evidence is recorded; failures and skipped checks are disclosed.
- Self-review findings are fixed or explicitly raised as limitations.

### review → done
- Reviewer independently inspects the changed output and relevant evidence.
- Every acceptance criterion passes.
- Integration/regression impact is acceptable.
- No unresolved high-impact defect or hidden blocker remains.
- Reviewer records the acceptance evidence.

### review → in_progress
- Review found an unmet criterion, defect, or insufficient evidence.
- Record the exact criterion, evidence/location, expected correction, and checks to rerun.
- Keep the same owner unless reassignment is justified.

### any active status → cancelled
- Scope removal or supersession is explicit and justified.
- Record the reason and replacement reference if one exists.
- Check whether dependent tasks must also be cancelled or re-planned.

## Dependency-aware scheduling

- Start only tasks whose dependencies are satisfied.
- Prioritize critical-path work and tasks that unblock multiple dependents.
- Parallelize only independent tasks and only when the runtime supports it.
- Assign one owner per task and prevent conflicting edits to shared files.
- When a task is blocked, continue ready independent tasks.
- If a dependency changes, re-evaluate affected downstream tasks and acceptance criteria.

## Resumption after interruption

When resuming:
1. Inspect the repository, working tree, diffs, actual implementation, and available test evidence.
2. Read `TASKS.md`, `PLAN.md`, and relevant decision/validation records.
3. Compare recorded statuses with actual state; correct stale or inaccurate statuses.
4. Check whether dependencies and blockers still apply.
5. Resume the first ready task on the critical path, without repeating completed work.
6. Update `Next actions` and the change log.

The tracker is a coordination aid, not proof that code exists or tests passed. Actual project state and inspectable evidence are authoritative.

## Product-quality acceptance invariant

For substantial product work, apply `product-quality-gates.md` before moving a task from `review` to `done`. The reviewer must inspect actual repository state and evidence. A task cannot be accepted solely because its implementation exists, a build is green, or the owner reports success. Applicable mandatory Stack, architecture, functional, visual, and repository-hygiene criteria must pass or have a documented, explicitly authorized exception. Record pass/fail/not-checked evidence for each material criterion.

## Completion invariants

- A project cannot be reported complete while any in-scope task is `todo`, `in_progress`, `blocked`, or `review`.
- Every `done` task has passing acceptance evidence.
- Every `cancelled` task has a reason.
- Every active blocker has an owner or explicit external dependency and an unblock condition.
- A task cannot be `done` because a commit exists, a build passed, or an implementation was merely written.\n- A substantial product task cannot be `done` while any applicable mandatory product-quality gate fails or remains unchecked.
- Orchestrator owns the final review and ensures all completed tasks integrate into the user-visible outcome.
