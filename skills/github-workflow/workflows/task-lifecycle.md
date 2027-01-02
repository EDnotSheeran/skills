# Task lifecycle and branch cleanup

## Start a task

1. Identify repository, owner, default branch, remotes, current branch, working-tree state, worktrees, permissions, and active tasks.
2. If unrelated uncommitted changes exist, preserve them and stop before operations that could disturb them.
3. Read the project's recorded workflow decision in `docs/project/DECISIONS.md` and `docs/project/PLAN.md`, when present. If absent, apply the default: work directly on `main`.
4. **Default workflow:** work on `main`; do not create a task branch or require a PR.
5. **Advanced workflow:** only when explicitly requested by the user and recorded in project documentation, follow the selected `development`, `feat/*`, and `hot-fix/*` structure. Create only branches required for the task and follow the project's PR/integration conventions.
6. Inspect relevant Issues/PRs and repository protections. Do not assume that a branch protection rule exists; verify it.
7. Record and validate meaningful work using the project's applicable checks and Conventional Commit rules.

## Updating branches

When the advanced workflow is active and an integration branch advances, compare merge base, unique commits, working-tree state, and PR state before updating a task branch. Use the repository's established merge/rebase convention where safe. Rebase rewrites history and requires explicit authorization. Resolve only mechanical, unambiguous conflicts automatically. Stop for semantic conflicts, uncertain ownership, or potential loss. Validate after update.

When the default main-only workflow is active, do not create or update auxiliary branches as routine setup.

## Branch naming for advanced workflow

Use English type-based kebab-case names:
- `feat/user-authentication`
- `hot-fix/payment-timeout`

Use `development` as the shared integration branch when the project has opted into that structure. Do not require an Issue number. Do not create branches that are not needed.

## Cleanup

Never delete a branch that contains unique commits, pending work, or is used by an active worktree/task. Do not delete `main` or `development` as part of task cleanup.

Delete a completed feature/hot-fix branch only when:
- The advanced workflow is active.
- Its changes are confirmed integrated.
- No unique commits or pending changes would be lost.
- No active task or worktree still depends on it.

For a branch associated with a closed, unmerged PR, preserve it if it contains unintegrated work. Otherwise, cleanup may proceed only when the branch is confirmed to belong solely to that completed task and no pending work remains.

Do not delete branches merely due to age or inactivity. List candidates and evidence; the user decides.

## Recovery

For accidental branch/commit loss, inspect reflog, dangling commits, other refs, bundles, and worktrees. Preserve current state and create a recovery ref. Never overwrite existing refs. Rewriting history or force-pushing requires explicit authorization.

## Main branch integrity

The default workflow intentionally permits work on `main`. Do not treat `main` as universally read-only. Still protect it from accidental destructive operations: inspect the target and effects before resets, history rewrites, force-pushes, or other high-impact changes, and obtain the required explicit authorization.

When the advanced workflow is active, follow the project's documented protection and integration policy for `main`; do not assume the default main-only workflow applies.
