# Failure handling, concurrency, resumption, and reports

## Concurrency

Parallel work is allowed on separate branches/worktrees. Detect activity using local refs, remote refs, PRs, Issues, worktrees, and other available GitHub state. Use explicit coordination only when passive signals are insufficient.

Before a shared remote write:
1. Fetch/read the latest resource state.
2. Compare it with the state used for planning.
3. Use conditional updates/ETags where supported.
4. Apply the smallest update.
5. Read back and verify.

If another actor changed the resource, re-evaluate. Continue only when safe and consistent with the task. Stop for material scope changes, semantic conflicts, or uncertain ownership.

## Partial completion

Preserve completed operations when a later operation fails. Stop dependent remaining steps and report:
- completed actions;
- failed action and exact error;
- remaining actions;
- current Git/GitHub state;
- whether user intervention is required.

Do not automatically undo successful work to restore an artificial initial state.

## Retries

For transient network, service, or rate-limit failures, re-check current state and retry up to three times with sensible progressive delay. Analyze the cause between attempts. Never blindly repeat an action that may have succeeded remotely.

For permission, authentication, authorization, unavailable-tool, or incompatible-version failures, stop immediately. Report the exact error and wait for the user. Never bypass the boundary.

## Resumption

After interruption, reconstruct actual state from Git and GitHub. The in-memory execution log is helpful but not authoritative. Detect completed steps, remote changes, uncommitted work, PR/Issue status, and pending dependencies. Resume at the next required operation without duplicating actions.

## Recovery

For lost refs/commits, use reflog, dangling objects, remote refs, bundles, and worktrees. For corruption, diagnose with read-only checks first and preserve a copy where possible. Repair automatically only when the repair target is clear and no existing work or `main` can be affected. Stop when uncertain or destructive.

## Reporting

Use concise reports for routine operations and detailed reports for complex work or failures. Every PR report is detailed and includes:
- PR number, title, and URL;
- objective;
- changes and key files;
- checks/validations actually run and their outcomes;
- review findings and fixes;
- merge status and target;
- related Issues;
- pending items, blockers, and risks.

Never say a PR is merged unless GitHub confirms it. In this workflow the expected final state is usually awaiting user review and manual merge.
