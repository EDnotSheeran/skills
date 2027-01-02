# Git integrity, recovery, and maintenance

## Diagnostic sequence

1. Stop unrelated mutations.
2. Capture `git status`, current branch, remotes, refs, worktree list, and recent reflog information.
3. Identify whether the issue is a bad ref, missing object, corrupt object, damaged index, filesystem issue, shallow/partial clone limitation, alternate object store issue, or remote availability issue.
4. Preserve the repository and any recoverable data before repair.
5. Use read-only diagnostics such as `git fsck` and targeted object/ref inspection first.
6. Choose the narrowest repair that does not overwrite existing work.
7. Verify repository integrity and task state after repair.

## Recoverable refs and commits

Use reflogs, dangling commits, remote-tracking refs, other branches, tags, worktrees, bundles, and object reachability to locate recoverable data. Create a new uniquely named recovery ref. Do not reset an existing branch to a recovered commit unless explicitly authorized and safe. Never restore onto `main`.

## Corruption

Attempt automatic repair only when the diagnosis and repair target are clear. Prefer copying the repository or preserving `.git` and working-tree data before repair. Do not delete `.git`, reclone over an existing directory, or discard local objects as a first response. If local repair is unsafe, preserve the original and recommend a separate fresh clone for comparison.

## Maintenance

Use diagnostics before `gc`, `repack`, `prune`, or maintenance scheduling. Understand that aggressive pruning may permanently remove dangling objects that could be needed for recovery. Do not run destructive cleanup while a recovery investigation is active. Do not configure recurring maintenance or alter global settings without authorization.

## Remote integrity

For remote anomalies, inspect refs and compare advertised state with local tracking refs. Distinguish stale local refs from actual remote corruption. Do not attempt server-side repair without clear evidence and appropriate permissions. Stop on permission errors and report the exact provider response.
