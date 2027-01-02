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

## Branch workflow policy

The default workflow is **main-only**: work directly on `main`, especially for small or straightforward projects. Do not create task branches or require Pull Requests by default.

Use the advanced multi-branch workflow only when the user explicitly requests it. Its standard structure is `main` (stable), `development` (shared integration), `feat/<name>` (features), and `hot-fix/<name>` (urgent fixes). Create only the branches required by the task.

For substantial projects, the Orchestrator must record the selected workflow in `docs/project/DECISIONS.md` and reflect it in `docs/project/PLAN.md` before implementation. If no decision is recorded, use main-only unless the user explicitly requests the advanced workflow in the current task.

Working directly on `main` is allowed under the default workflow. This does not authorize destructive operations, history rewrites, force-pushes, bypassing verified branch protections, or other high-impact actions. Those remain subject to the applicable approval requirements. Never claim that a branch is protected without checking repository settings.

Before mutating refs, identify the target and side effects. Preserve unrelated work and stop if ownership or impact is uncertain. When advanced workflow is active, follow the project's documented PR and integration rules.

## New project Git bootstrap invariant

When the user asks to create a new application or implement a code deliverable in a directory that is not a Git repository:
1. Inspect whether the user/project context identifies an existing remote repository. If so, verify its identity, default branch, history, and permissions, and use that repository safely.
2. If no existing remote is identified, initialize a local Git repository on the appropriate default branch before substantive feature implementation. Do not create a GitHub remote repository or publish without the required user authorization.
3. Create an initial baseline commit after the generated scaffold is coherent and validated. Then create atomic Conventional Commits at meaningful validated milestones.
4. Do not assume a scaffold generator's default behavior. Avoid `--disable-git` unless the user explicitly asks for no Git or a verified runtime constraint requires it; if used, initialize Git immediately afterward when authorized.
5. Keep local commit creation distinct from push/publish. Do not push to a remote, create a remote repository, open a PR, or deploy unless the user's authorization and repository policy permit it.
6. If the user has already supplied a GitHub repository URL, do not decide that Git is unnecessary simply because the local folder is empty. The remote is part of the project context and must be reconciled before implementation.

A code deliverable is not fully complete/versioned until the expected local commit exists and is verified, unless the user explicitly declined it or the runtime cannot perform it. Report any such gap plainly.

## Standard task lifecycle

1. Inspect repository identity, working tree, remotes, branches, current branch, tracking configuration, permissions, protections, and relevant GitHub context.
2. Inspect the project's recorded branch workflow. If none exists, use main-only.
3. Under main-only, work directly on `main`; create commits for coherent, validated milestones when appropriate. Do not create a PR unless the user asks for one or a verified repository requirement demands it.
4. Under the explicitly requested advanced workflow, create and use only the required `development`, `feat/*`, or `hot-fix/*` branches, then publish and open PRs according to the documented integration policy.
5. Inspect checks and review findings. Do not merge a PR unless the user explicitly asks and the operation is permitted by repository protections and applicable safety rules.
6. Preserve unrelated changes and verify the actual resulting refs after every remote write.

Do not close an Issue merely because a PR was opened. Close it only when the corresponding work is confirmed integrated or when the user explicitly directs another valid closure action.

## Autonomy and authorization

Operate autonomously for allowed, reversible, in-scope operations. Do not ask for confirmation merely because an operation is routine.

Require explicit user authorization before destructive, irreversible, high-impact, or security-sensitive operations, except for the narrowly defined branch-cleanup rules in `workflows/task-lifecycle.md`. Never treat a backup as a substitute for authorization.

Examples requiring explicit authorization include deleting remote resources, rewriting history, force-pushing, deleting tags/releases, changing permissions or collaborators, changing branch protection/rulesets, changing secrets, modifying global Git/`gh` configuration, and destructive repository administration. Verified repository protections and platform permission requirements must be respected. User authorization does not bypass GitHub-enforced protections.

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

For Git recovery, preserve the current state before repair where possible. Diagnose first; recover automatically only when the source and target are clear and the operation will not overwrite existing work. Stop when repair is risky, destructive, or uncertain.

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
