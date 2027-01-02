# GitHub reference index

Load only the references relevant to the requested GitHub operation.

| Reference | Use when |
|---|---|
| `issues-pull-requests.md` | Issues, PRs, reviews, comments, templates, labels, milestones, discussions, projects |
| `releases-repository-admin.md` | SemVer, tags, Releases, changelog, Packages, Environments, Deployments, repo settings, collaborators, rulesets |
| `actions-security.md` | GitHub Actions workflows, runs, checks, permissions, CI diagnostics, workflow security |
| `integrations-security.md` | Webhooks, secrets, variables, security alerts, audit logs, Codespaces, external integrations |

## GitHub operating rules

- Confirm repository owner/name and authenticated identity before remote writes.
- Verify permissions before attempting an operation. Missing permission means stop; never bypass.
- Re-read remote state immediately before mutation and use conditional APIs when available.
- All authored GitHub content must be in English.
- Never merge PRs. The user performs the final merge.
- Never cause a direct or indirect modification of `main`.
- Use `gh` where suitable; use API endpoints only when needed and verify API versions/scopes.
