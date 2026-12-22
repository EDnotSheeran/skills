# Git reference index

This directory documents Git operations. Load only the reference relevant to the current task.

| Reference | Use when |
|---|---|
| `core-operations.md` | Repository inspection, remotes, branches, fetch/pull/push, diff, log, merge/rebase, cherry-pick, stash, tags, submodules, LFS |
| `advanced-tools.md` | Worktrees, hooks, bisect, reflog, archive, notes, sparse checkout, bundle, replace, rerere, config, aliases |
| `recovery-maintenance.md` | Object integrity, fsck, lost commits, corruption, garbage collection, repack, maintenance, safe recovery |

## Global Git rules

- Inspect `git status --short --branch`, current branch, remotes, upstream configuration, and repository state before mutation.
- Never work on or modify `main`; see the root `SKILL.md`.
- Preserve unknown local changes. Never use `reset --hard`, `clean`, destructive checkout/restore, or stash on user-owned changes.
- Prefer explicit ref names and fully qualified remote destinations when ambiguity exists.
- Do not use force push or history rewriting without explicit authorization; never use them if they could affect `main`.
- Validate the result after every meaningful mutation.
- Use the installed Git version's supported syntax; check `git --version` and official documentation when uncertain.
- Full support is intended for Git's standard and advanced features. A feature's availability still depends on the installed Git version, platform, repository format, and remote provider.
