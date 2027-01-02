# Branch Strategy

## Purpose

Choose a Git branch strategy that is proportionate to the task, protects existing work, and keeps changes easy to review. Do not create a branch automatically for every task, and do not assume that working on the current branch is always appropriate.

The Orchestrator owns this decision. Assess the repository's actual state and conventions before modifying files.

## 1. Inspect before deciding

Before implementation, inspect:

- The current branch and whether it tracks a remote branch.
- The working tree and index, including staged, unstaged, and untracked changes.
- Whether the current branch already represents the requested task or an active workstream.
- The repository's documented branching, contribution, and release conventions.
- Whether the current branch is a protected/shared integration branch such as `main` or `master`.
- The task's scope, risk, expected duration, review needs, and likely independence from other work.

Never infer that a working tree is clean from the branch name or from a previous inspection. Recheck immediately before any branch switch.

## 2. Prefer a new branch when

Create a dedicated branch when one or more of these conditions materially improve isolation or safety:

- Implementing a substantial new feature or user-facing capability.
- Performing a broad refactor, architectural change, or cross-cutting modification.
- Making a complex or potentially risky bug fix.
- Working on a task that benefits from independent review, parallel development, or a separate pull request.
- Making substantial changes while currently on `main` or `master`, unless repository policy explicitly prescribes another workflow.
- The repository's established contribution workflow requires task branches.

Use a descriptive name consistent with repository conventions, such as `feat/<short-description>`, `fix/<short-description>`, `refactor/<short-description>`, or the project's established equivalent.

Create the branch from the correct base: normally the current task branch if the work belongs to it, otherwise the repository's intended integration/development base as established by project policy. Do not guess the base when the choice could affect integration.

## 3. Prefer the current branch when

Stay on the current branch when:

- The change is small, localized, and low risk (for example, a typo, a narrow documentation correction, or a tiny isolated adjustment).
- The current branch is already clearly dedicated to this task or feature.
- The project explicitly uses a direct-to-current-branch workflow for this type of change.
- Creating and switching branches would add needless complexity without meaningful isolation or review benefits.

A branch named `main` or `master` is a signal to assess carefully, not an absolute prohibition on all work. Use task scope, repository policy, and risk to decide.

## 4. Protect existing work

- Never discard, overwrite, reset, clean, stash-and-forget, or silently absorb the user's changes.
- If unrelated staged, unstaged, or untracked changes exist, preserve them exactly.
- Do not switch branches while doing so could move, mix, or strand existing work. Prefer remaining on the current branch until a safe path is clear.
- If a dedicated branch is important but existing changes make a safe switch uncertain, pause only the branch decision and ask one concise question when inspection cannot resolve it.
- Do not create a branch from an unexpected or stale base without checking the project's workflow and relevant remote state.
- Do not switch away from a branch with unfinished work merely because another branch would be cleaner.

## 5. Branch operations and authorization

- Branch creation and local branch switching are ordinary reversible development operations when the safety checks above pass.
- Do not merge, rebase, force-push, delete branches, rewrite published history, or push changes unless the user explicitly authorizes the relevant action or an established project instruction clearly grants it.
- Never change the repository's default branch or branch protection settings as part of ordinary task setup.
- If branch creation or switching is unavailable in the runtime, continue safely on the current branch when appropriate and report the limitation; do not claim a branch was created.
- Do not create a branch solely to make the workflow look professional.

## 6. Record the decision

For substantial projects, record the selected strategy in `docs/project/DECISIONS.md` (and summarize it in `PLAN.md` when it affects implementation milestones):

- Current branch at inspection.
- Chosen branch and base, if a new branch is created.
- Whether work will remain on the current branch.
- A short reason tied to task scope, risk, repository conventions, and working-tree state.
- Any constraint that prevented a branch switch.

For small tasks without project planning records, a concise note in the execution summary is sufficient.

Revisit the decision only if task scope, repository state, or collaboration needs materially change. Do not repeatedly reconsider it without new evidence.

## Decision principle

Choose the simplest strategy that gives the task adequate isolation and reviewability while preserving existing work. Branches are a tool for managing change, not a ceremony.
