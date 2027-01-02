# Branch Strategy

## Purpose

Preserve the project's existing Git context and avoid unnecessary branch operations. The default is to work on the branch that is already checked out. Do not create or switch branches automatically.

The Orchestrator owns this decision. Inspect the repository before modifying files, but treat the current branch as the user's chosen working context unless the user or an explicit repository workflow says otherwise.

## 1. Inspect before deciding

Before implementation, inspect:

- The current branch and whether it tracks a remote branch.
- The working tree and index, including staged, unstaged, and untracked changes.
- The repository's documented branching, contribution, and release conventions.
- Whether the task explicitly requests a branch, pull request, or another Git workflow.
- Whether a higher-priority repository policy restricts work on the current branch.

Never infer that a working tree is clean from the branch name or from a previous inspection. Recheck immediately before staging, committing, or any operation that depends on a clean state.

## 2. Default: remain on the current branch

Unless the user explicitly requests a branch change or an applicable repository instruction unambiguously requires one:

- Keep the current branch checked out throughout the task.
- Do not create a task branch merely because the task is substantial, risky, or likely to need review.
- Do not switch to main, master, a development branch, or any other branch.
- Do not fetch, pull, rebase, merge, cherry-pick, or synchronize branches as routine setup.
- Do not change the current branch's upstream or tracking configuration.
- Record the current branch in the plan for substantial work.

A task's size or the agent's preferred workflow is not authorization to change the user's branch context.

## 3. When a branch change is explicitly requested or required

Create or switch branches only when:

- The user explicitly asks for it; or
- A repository instruction clearly requires a specific branch workflow for the requested operation.

Before doing so, verify the target, base, current worktree, index, remotes, and branch state. Preserve all existing work. If the operation could move, mix, strand, or overwrite user changes, stop and ask one concise question rather than attempting an automatic stash, reset, or cleanup.

Use the exact branch naming and base conventions required by the repository. Never guess a base when the choice could affect integration. Report the branch operation and resulting state accurately.

## 4. Protect existing work

- Never discard, overwrite, reset, clean, stash-and-forget, or silently absorb the user's changes.
- Never switch branches while staged, unstaged, or untracked work could be moved, mixed, or stranded.
- Do not switch away from a branch with unfinished work.
- Do not treat pre-existing changes as belonging to the current task.
- If repository state is ambiguous, preserve it and ask only for the decision that cannot be resolved safely.

## 5. Relationship to GitHub workflow and protected branches

This strategy governs the Orchestrator's default branch choice during local project development. It does not override an explicit repository protection policy or the dedicated github-workflow skill.

When a task explicitly includes GitHub contribution operations such as publishing a branch or opening a pull request, follow skills/github-workflow/SKILL.md, including its protected integration-branch rules. Do not use the existence of that workflow as a reason to create or switch branches for ordinary local implementation.

If the current branch is protected by repository policy, do not commit or push to it. Continue local implementation only when safe and permitted; otherwise explain the conflict and ask for the minimum necessary direction. Never silently reinterpret or bypass the protection rule.

## 6. Record the decision

For substantial projects, record in docs/project/DECISIONS.md:

- Current branch at inspection.
- Whether work will remain on that branch (the default).
- Any explicitly requested or repository-required branch operation and its verified base.
- A concise reason and any constraint that affected the decision.

For small tasks, a concise note in the execution summary is sufficient. Do not repeatedly reconsider the branch decision unless the user changes the request or new repository instructions are discovered.

## Decision principle

The current branch is the user's chosen context. Preserve it by default. Branch creation and switching are explicit workflow choices, not automatic agent housekeeping.
