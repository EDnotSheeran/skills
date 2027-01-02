# Branch Strategy

## Purpose

Use the simplest branch workflow that fits the project. **The default is to work directly on `main`**, especially for small or straightforward projects. Do not create or switch branches merely because a task is substantial or because a generic Git workflow recommends it.

Use the advanced multi-branch workflow only when the user explicitly requests it (for example, asks for a development workflow, multiple branches, or a release/development structure). Do not infer that request from project complexity alone.

## 1. Inspect before deciding

Before implementation, inspect:
- Repository identity, default branch, current branch, remotes, and tracking state.
- Working tree and index, including staged, unstaged, and untracked changes.
- Existing branch conventions and project documentation.
- Whether the user explicitly requested the advanced workflow or another branch operation.
- Repository protections and permissions that actually apply.

Never infer that a working tree is clean from a branch name or previous inspection. Recheck before staging, committing, or any operation that depends on a clean state.

## 2. Default workflow: main

Unless the user explicitly requests the advanced workflow:
- Work on `main` as the default branch.
- If the task starts on another branch, do not switch or discard work automatically. Inspect the state and preserve existing changes; move to `main` only when safe and consistent with the user's request.
- Do not create `development`, `feat/*`, `hot-fix/*`, or other task branches.
- Do not require a Pull Request for routine work.
- Commit cohesive, validated milestones according to `conventional-commits`.
- Do not force-push or rewrite shared history without explicit authorization.

A simple project remains on `main` even if the task has several implementation steps. Task size alone does not activate the advanced workflow.

## 3. Advanced workflow: explicit opt-in

Activate this workflow only when the user explicitly asks to use a more sophisticated multi-branch development process.

The standard structure is:
- `main`: stable, integrated production/release state.
- `development`: shared integration branch for ongoing development.
- `feat/<name>`: isolated feature work.
- `hot-fix/<name>`: urgent fixes based on the appropriate stable release branch.

Create only the branches needed by the requested work. Do not create empty or speculative branches. Use Pull Requests and the project's defined integration gates when the advanced workflow is active.

Before creating or switching branches, verify the base, current worktree, index, remotes, branch state, and any open PRs. Preserve existing work. If an operation could move, mix, strand, or overwrite user changes, stop and ask one concise question.

Do not assume the exact merge direction or hot-fix backport strategy when it could affect release integrity; follow explicit project conventions or ask only for the missing material decision.

## 4. Protect existing work

- Never discard, overwrite, reset, clean, or silently absorb the user's changes.
- Never switch branches while staged, unstaged, or untracked work could be moved, mixed, or stranded.
- Do not switch away from unfinished work without a safe, verified continuation path.
- Do not treat pre-existing changes as belonging to the current task.
- If repository state is ambiguous, preserve it and ask only for the decision that cannot be resolved safely.

## 5. Record the workflow decision

For every substantial project, record the chosen Git workflow in `docs/project/DECISIONS.md` and reflect it in `docs/project/PLAN.md`:
- Selected workflow: `main-only` or `advanced-multi-branch`.
- Branch structure and naming conventions when advanced mode is selected.
- Whether PRs are expected and how integration occurs.
- Reason for the choice and the user's explicit instruction when advanced mode was requested.

The decision must be recorded during Planning, before implementation starts. Keep it consistent across the plan, decisions, task dependencies, and actual Git state. If the user later changes the workflow, update these records before applying the new strategy.

For small tasks that do not use project artifacts, record the choice briefly in the execution summary; do not create project documentation solely for this note.

## Decision principle

**Main is the default. Advanced branching is opt-in.** The Orchestrator must not silently impose a multi-branch workflow based on its own preference or an assumption about project complexity.
