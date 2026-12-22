# Git core operations

## Repository discovery

Inspect repository root, `.git` directory/worktree metadata, current branch, status, remotes, tracking refs, recent history, configured identity, Git version, and relevant attributes/configuration. Distinguish a normal repository from a bare repository, linked worktree, submodule, or nested repository.

Do not assume `origin` is the correct remote. Identify each remote from URL, fetch/push configuration, branch tracking, fork/upstream relationship, and project conventions.

## Branch lifecycle

Use the task lifecycle in the root skill. Branch names are English type-based kebab-case. Create each task branch from the latest fetched `main`; never create or commit on `main`.

Before deleting any branch, inspect:
- whether it is current or checked out in another worktree;
- whether it contains uncommitted work;
- commits unique to the branch and whether they are reachable elsewhere;
- associated PRs, Issues, and other agents/tasks;
- remote tracking and whether the remote branch still exists.

Do not delete abandoned branches merely because they are old. Report candidates only.

## Fetch, pull, and push

Fetch updates remote-tracking refs and is allowed for `main`. Fetching must not alter the checked-out working tree.

For push, confirm the branch, remote, destination ref, permissions, and whether the operation is a fast-forward. Never push to `main`. Never force-push without explicit authorization; reject any force operation that could affect `main`.

For pull, identify the intended upstream and integration strategy. Do not pull into `main` as a working branch. If updating a task branch from `main`, analyze divergence first and follow `workflows/task-lifecycle.md`.

## Diff, history, and inspection

Use focused diffs and history ranges to understand changes. Inspect rename detection, binary files, submodule changes, LFS pointers, merge bases, and untracked files as relevant. Distinguish committed changes from working-tree changes.

Never infer that a commit is safe to remove merely because it is not visible in the current branch.

## Merge, rebase, cherry-pick, revert

These operations are permitted only on task branches and only when their effects cannot modify `main`. Choose merge or rebase based on repository conventions and history safety. Rebase rewrites history and requires explicit authorization under the root policy. Cherry-pick and revert must preserve provenance and avoid duplicate or unintended changes.

The agent never merges a PR and never integrates a task branch into `main`.

## Tags

Inspect tag names, target commits, signing conventions, and existing releases before creating tags. Use SemVer tags in `vMAJOR.MINOR.PATCH` form when consistent with the repository. Never move or delete an existing tag without explicit authorization. A tag pointing at an existing `main` commit does not itself modify `main`, but verify the target and release authorization policy.

## Submodules

Support inspection, initialization, synchronization, update, addition, removal, and troubleshooting. Inspect `.gitmodules`, pinned commit IDs, URL changes, nested submodules, and dirty submodule worktrees. Treat each submodule as a separate repository with its own working-tree ownership and authorization boundaries. Do not silently advance pinned commits.

## Git LFS

Inspect `.gitattributes`, LFS filters, tracked patterns, pointer validity, remote availability, quotas, and authentication. Support setup, tracking, fetch, pull, push, migration, and diagnostics. Installation is governed by the separate security policy and requires prior user permission. LFS migration rewrites history and therefore requires explicit authorization and must never affect `main`.

## Git configuration

Manage repository-local config and aliases when safe. Inspect scope (`local`, `worktree`, `global`, `system`) before changing anything. Global/system changes, identity changes, credential helpers, signing, safe-directory, hooks paths, and other security-sensitive settings require explicit authorization. Never expose credential values.
