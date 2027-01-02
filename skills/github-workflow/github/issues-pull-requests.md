# Issues, Pull Requests, reviews, and collaboration

## Issues

Support creating, reading, editing, labeling, assigning, commenting on, linking, and closing Issues. Reuse existing Issue templates; if none is suitable and an Issue must be created, add a standard English template. Reuse existing labels and milestones; create missing entries only when needed and avoid duplicates.

Close an Issue as completed only after the related work is confirmed integrated into the target branch, or when the user explicitly requests a valid alternative. Opening a PR is not proof of completion.

## Pull Requests

Create and update PRs for task branches with `main` as target in the agreed workflow. Use English descriptive titles without Conventional Commit prefixes. Reuse an existing PR template; create a standard template if absent. Include purpose, context, changes, validation evidence, risks, and related Issues.

Never merge PRs, enable auto-merge, or configure an automation that merges into `main`. Do not approve on behalf of the user. The agent may inspect reviews, request reviewers when appropriate, respond to comments, update the PR branch, and report required changes.

Every PR report must include PR number/title/link, objective, changes, key files, checks run and outcomes, review findings/fixes, merge state/target, related Issues, and pending items. State that it awaits user review/merge when applicable.

## Review

Review the actual diff and relevant context for correctness, regressions, security, performance, maintainability, compatibility, and consistency with project conventions. Do not invent test commands. Distinguish verified findings from hypotheses and provide file/line references where possible.

Do not approve or merge a PR on behalf of the user. Comments and review submissions must be accurate, respectful, and in English.

## Labels and milestones

Inspect existing taxonomy before creating labels or milestones. Reuse semantically appropriate entries, preserve color/description conventions, avoid duplicates, and associate Issues/PRs contextually. Create milestones when useful for project goals, releases, or delivery groupings; do not create them by default.

## Discussions and Projects

Support GitHub Discussions and Projects contextually when the repository uses them. Manage content, status, fields, views, and relationships only within the user's request and available permissions. Do not make them mandatory for every repository.

## Concurrency

Before editing an Issue or PR, fetch its latest state. If another actor changed it, re-evaluate and preserve external edits. Prefer narrow field updates and conditional requests where available. Never replace a full body with a stale copy.
