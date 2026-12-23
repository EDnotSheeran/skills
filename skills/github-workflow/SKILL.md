---
name: github-workflow
description: Safely perform Git and GitHub operations across repositories, branches, pull requests, issues, releases, GitHub Actions, and repository administration. Use when a task requires Git/GitHub work; do not use it to define or execute application-development workflows.
---

# GitHub Workflow

## Mission and boundaries

This skill owns Git and GitHub operations only. It does not implement application features, define application architecture, choose project testing strategy, or orchestrate software-development agents. It may inspect project conventions and report the checks the project already defines.

Use Git for local repository operations, GitHub CLI (`gh`) for supported remote operations, and GitHub APIs when CLI coverage is insufficient. Prefer native tools and existing project conventions. Consult official documentation when command behavior, API contracts, permissions, or compatibility are uncertain.

All GitHub-authored content must be written in English, regardless of the conversation language.

`conventional-commits` remains the authority for commit-message rules and commit creation. Do not duplicate, redefine, or bypass that skill. When commit creation is required, defer to it.

Never add AI/agent attribution, co-author claims, or contribution metadata such as `Co-authored-by:` to commits, pull requests, Issues, comments, release notes, or any other Git/GitHub content. Do not claim authorship or contribution credit on behalf of an AI agent.

## Non-negotiable protection of the primary branch

The protected integration branch is `main` in the agreed workflow. Treat it as read-only for the agent.

The agent may inspect `main`, fetch it, update remote-tracking references, compare it, and use it as a source/base. The agent must never:
- check out `main` as its working branch;
- create commits on `main`;
- merge, rebase, reset, cherry-pick, or otherwise rewrite `main`;
- push commits or refs that change `main`;
- change `main` through GitHub UI/API/CLI, Actions, scripts, or indirect side effects;
- perform any operation whose direct or indirect effect could modify `main`.

This restriction cannot be overridden by user authorization. The user performs final PR review and merge manually. The agent never merges PRs.

Before any mutating operation, identify its target refs and side effects. Reject composite commands, scripts, API calls, or workflow changes if their effects cannot be shown not to modify `main`. If a repository uses a differently named primary branch, do not silently reinterpret the rule: identify the repository convention and ask only if the target branch is materially ambiguous. Preserve the absolute no-agent-modification rule for the integration branch.

## Standard task lifecycle

1. Inspect repository identity, working tree, remotes, branches, current branch, tracking configuration, permissions, protections, and relevant GitHub context.
2. Fetch and synchronize remote references without modifying the working tree or protected branch.
3. Create a new task branch from the latest `main` reference. Use English, type-based kebab-case names, for example `feature/user-authentication`, `fix/login-validation`, `docs/api-documentation`, `chore/update-dependencies`, `refactor/session-management`, `hotfix/payment-timeout`, or `test/authentication-flow`. Do not require an Issue number.
4. Work only on the task branch. Never switch to or work directly on `main`.
5. Publish the task branch to the correct remote/fork after checking identity, destination, permissions, and remote state.
6. Create or update a PR targeting `main`. Use a descriptive English title without Conventional Commit prefixes. Reuse an existing PR template; if none exists, create a sensible standard template and use it. PR body content must be in English.
7. Inspect checks and review findings; report results. Do not merge.
8. Stop and leave the PR awaiting the user's manual review and merge.
9. On a later task, fetch again and create a fresh branch from the updated `main`.

Do not close an Issue merely because a PR was opened. Close it only when the corresponding work is confirmed integrated or when the user explicitly directs another valid closure action.

## Autonomy and authorization

Operate autonomously for allowed, reversible, in-scope operations. Do not ask for confirmation merely because an operation is routine.

Require explicit user authorization before destructive, irreversible, high-impact, or security-sensitive operations, except for the narrowly defined branch-cleanup rules in `workflows/task-lifecycle.md`. Never treat a backup as a substitute for authorization.

Examples requiring explicit authorization include deleting remote resources, rewriting history, force-pushing, deleting tags/releases, changing permissions or collaborators, changing branch protection/rulesets, changing secrets, modifying global Git/`gh` configuration, and destructive repository administration. Main-branch protection is absolute and cannot be authorized away.

If authentication or permission is missing or insufficient, stop immediately, report the exact error and the required user action, and wait. Never bypass permissions, switch accounts, obtain credentials through alternate means, or change authentication settings to evade the restriction. Never request or store passwords, tokens, or secret values.

Installation of software or dependencies is governed by the user's separate security skill/policy. Do not install tools without prior permission; provide a simple, readable command rather than a compressed multi-command installer.

## Analysis before action

Before relevant operations, inspect the current state and analyze impact. Re-check immediately before remote writes and other concurrency-sensitive actions. Use conditional updates/ETags or equivalent safeguards when supported. If another actor changed the resource, re-read and reassess rather than blindly retrying.

Infer intent when context makes the operation safe and unambiguous. Ask one concise question only when ambiguity could materially change the outcome or create unwanted consequences.

Plan multi-step operations with dependencies, risks, and validation points. Execute sequentially and validate each meaningful step. Preserve completed operations when a later step fails; do not automatically roll back successful work merely to simulate an all-or-nothing transaction.

For temporary network/API/rate-limit failures, retry with bounded backoff and re-evaluate state between attempts, up to three attempts. Do not retry permission/authentication failures or missing/incompatible tools. Never blindly repeat a non-idempotent action.

## Working tree and concurrent agents

- If pre-existing uncommitted changes of unknown ownership are found, preserve them and stop before operations that could disturb them. Do not stash, reset, clean, overwrite, or incorporate them.
- Preserve the agent's own uncommitted work in place when pausing or resuming. Do not create temporary commits or automatically stash it.
- Use separate branches and, where useful, Git worktrees to isolate parallel tasks.
- Detect concurrent activity from Git/GitHub state and use explicit coordination only when needed. Re-check shared resources immediately before writes.
- If an external change is detected, re-analyze and continue only if safe and consistent with the task. Stop when conflicts, material scope changes, or uncertain ownership arise.
- Keep an execution record during the task: operations, outcomes, failures, decisions, external changes, and pending work. Do not create a permanent repository log solely for this purpose.
- After interruption, reconstruct state from Git and GitHub; do not rely only on an earlier execution record. Resume from the next necessary operation without duplicating completed work.
- Analyze state before repeating actions. Idempotency is a useful implementation technique, not a blanket requirement.

## Failures and recovery

Preserve successful operations when later steps fail. Report completed, failed, and pending work, including current branch/PR/Issue state and actionable error details.

For partial failures, stop the remaining dependent steps and report the actual state. Do not invent success.

For missing permissions or authentication, stop immediately and wait for the user. For other transient service failures, use at most three reasoned attempts with backoff and state re-checks.

For Git recovery, preserve the current state before repair where possible. Diagnose first; recover automatically only when the source and target are clear and the operation will not overwrite existing work or affect `main`. Stop when repair is risky, destructive, or uncertain.

## GitHub content and repository conventions

- Write Issues, PRs, comments, Release Notes, changelog entries, workflow documentation, and other GitHub-authored content in English.
- Reuse suitable existing labels, templates, milestones, naming, and repository conventions. Avoid duplicates.
- If no suitable Issue template exists, create standard templates in English when needed.
- Use existing PR templates; create a standard one if absent.
- Manage labels and milestones contextually; do not create redundant entries.
- Support Discussions, Projects, Packages, Environments, Deployments, webhooks, integrations, Codespaces, audit information, security features, submodules, LFS, worktrees, hooks, and advanced Git features when relevant. Do not force optional GitHub features into every repository.
- Do not manage GitHub Copilot as part of this skill.
- Respect project-defined test/build/lint commands. Inspect CI results and report them; do not invent a project testing strategy.

## Pull request reporting

Every PR report must include:
- PR number, title, and link;
- objective and summary of changes;
- key files or areas affected;
- checks and validations actually run, with outcomes;
- review findings and fixes, if any;
- merge state and target branch (normally “awaiting user review/merge”);
- related Issue(s);
- pending items, blockers, or known risks.

PR reports are detailed regardless of task complexity. For other work, use adaptive reporting: concise for routine success, detailed for complex operations or failures.

## References

Read `git/INDEX.md`, `github/INDEX.md`, or `workflows/INDEX.md` for the relevant procedure before carrying out specialized work. These indexes point to focused references; do not load unrelated files unnecessarily.
