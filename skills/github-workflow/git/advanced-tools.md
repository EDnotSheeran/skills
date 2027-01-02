# Advanced Git tools

Provide complete operational support for the following features when relevant. Check Git version and official documentation before using less common flags.

## Worktrees

List, inspect, create, prune, move, lock, unlock, and remove worktrees. Prefer separate worktrees to isolate concurrent tasks. Before removal, verify no uncommitted work, no active task ownership, and no unique commits would be lost. Respect branch exclusivity: one branch cannot be checked out in multiple linked worktrees in the ordinary configuration.

## Hooks

Inspect hooks and their configuration, create or modify hooks when explicitly relevant, test and diagnose them, and remove them only with required authorization. Preserve existing project conventions. Do not duplicate `conventional-commits` rules or introduce an alternate commit-message policy. Treat hook scripts as executable code: inspect before running and apply the security policy.

## Bisect

Support start, good/bad marking, skip, run, log, reset, and result interpretation. Use automated `bisect run` only with a project-defined command or a command explicitly supplied for the investigation. Do not invent build/test commands. Always conclude/cleanly reset the bisect session and report the identified commit and evidence.

## Reflog

Inspect and interpret reflog entries to diagnose recent ref movements and recover lost commits/branches. Preserve current refs and working-tree state before recovery. Create a new recovery ref rather than overwriting an existing one. Reflog expiry and pruning can destroy recovery opportunities; do not run them casually.

## Archive

Export a selected tree from a branch, tag, or commit. Respect `.gitattributes` export rules and repository conventions. Confirm destination path and avoid overwriting existing user files. An archive is a snapshot, not a full-history backup.

## Notes

Create, read, edit, list, fetch, and push Git notes when requested or useful. Inspect notes refs and sharing conventions. Do not use notes to bypass commit-message policy or to conceal material history.

## Sparse checkout

Inspect, initialize, configure, change, disable, and diagnose sparse checkout. Check cone/non-cone mode, sparse index compatibility, submodules, and worktree interactions. Never interpret excluded working-tree paths as deleted repository content.

## Bundles

Create, verify, list refs in, and unbundle Git bundles. Verify bundle integrity and prerequisites before import. Do not overwrite refs during import without explicit authorization. A bundle may contain sensitive repository history; protect its storage and sharing destination.

## Replace refs

Inspect, create, list, and delete replace refs. Clearly disclose that replacement refs can change how history is interpreted. Never create or remove them as a hidden workaround. Preserve original objects and verify effects on log, traversal, and reachability.

## Rerere

Inspect and configure rerere, enable/disable it, inspect recorded resolutions, and clear records when authorized. Validate every reused conflict resolution; rerere is a suggestion/reuse mechanism, not proof that the result is semantically correct.

## Maintenance

Support `git maintenance`, `gc`, `repack`, `prune`, `fsck`, and related diagnostics. Run non-destructive diagnostics first. Before pruning or cleanup, consider reflogs, unreachable commits, bundles, alternate object stores, worktrees, and recovery needs. Operations that can permanently remove recoverable objects require explicit authorization. Preserve backups when practical, but backups do not replace authorization.
