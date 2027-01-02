# Task lifecycle and branch cleanup

## Start a task

1. Identify repository, owner, default/integration branch, remotes, current branch, working-tree state, worktrees, permissions, and active tasks.
2. If unrelated uncommitted changes exist, preserve them and stop.
3. Fetch remote refs. Fetching `main` is allowed; changing its contents/history is not.
4. Inspect latest `main` and relevant Issues/PRs.
5. Create a fresh English type/kebab-case task branch from latest `main`.
6. Work only on that branch. Use a separate worktree when parallel work makes it safer.
7. Push to the correct remote/fork and create/update a PR targeting `main`.
8. Report and wait for the user to merge manually.

## Updating a task branch from main

When `main` advances, compare merge base, unique commits, working-tree state, and PR state. Re-evaluate whether the task branch should be updated. Use the repository's established merge/rebase convention where safe. Rebase rewrites history and requires explicit authorization. Resolve only mechanical, unambiguous conflicts automatically. Stop for semantic conflicts, uncertain ownership, or potential loss. Validate after update. Never modify `main`.

## Branch naming

Use English type-based kebab-case names, for example:
- `feature/user-authentication`
- `fix/login-validation`
- `docs/api-documentation`
- `chore/update-dependencies`
- `refactor/session-management`
- `hotfix/payment-timeout`
- `test/authentication-flow`

Do not require an Issue number.

## Cleanup after PR closure

### PR merged

After verifying the PR is actually merged, the task branch is no longer active, no other agent/worktree uses it, and no unique work remains:
- delete the local task branch;
- delete the corresponding remote task branch.

This is the user's approved automatic-cleanup exception to the general authorization requirement. Never apply it to `main`, protected branches, or unrelated branches.

### PR closed without merge

The user approved automatic cleanup only when no unintegrated work would be lost. Before deletion, inspect unique commits and working-tree state:
- if commits are not integrated/reachable elsewhere, preserve local and remote branches and report;
- if uncommitted or otherwise pending work exists, preserve and report;
- if no unique commits or pending work remain and the branch is confirmed to belong solely to the closed PR, delete the local and remote task branches.

This safety condition takes precedence over the broad preference to clean up a closed PR.

### Remote branch removed externally

If a task branch's remote counterpart disappears, the user selected automatic local cleanup. First verify that the local branch has no uncommitted work and no unique commits or active worktree/task that would be lost. If clean and safely recoverable elsewhere, delete the local branch. If not, preserve it and report; never destroy pending work.

### Abandoned branches

Do not delete branches merely due to age or inactivity. Identify and list candidates with last activity, unique commits, PR/Issue links, and worktree usage. The user decides whether to remove them.

### Accidental branch/commit loss

Attempt recovery from reflog, dangling commits, other refs, bundles, and worktrees. Preserve current state and create a new recovery ref. Do not overwrite existing refs or modify `main`.

## Main branch integrity

Monitor `main` as a read-only reference. If it changes externally, compare the new state with the previously observed state, reassess the task branch and PR, and inform the user when the change materially affects the work. Do not treat external changes as permission for the agent to modify `main`.
