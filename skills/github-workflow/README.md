# github-workflow

A modular Agent Skill for Git and GitHub operations.

## Structure

- `SKILL.md`: mission, global rules, safety boundaries, task lifecycle, and routing.
- `git/`: core and advanced Git operations, recovery, and maintenance.
- `github/`: Issues, PRs, Releases, Actions, repository administration, and integrations.
- `workflows/`: operational procedures for task branches, concurrency, failures, and releases.

All skill-authored GitHub content is in English. The skill never modifies or merges into `main`; the user performs final integration manually.

This is an initial complete working draft. Validate it against the target Agent Skills runtime and the repository's actual conventions before publishing.
