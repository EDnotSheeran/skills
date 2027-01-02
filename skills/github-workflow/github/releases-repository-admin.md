# Releases, repository administration, and delivery resources

## Versioning

Use Semantic Versioning (`MAJOR.MINOR.PATCH`) as the default mandatory version model. Analyze changes since the previous release, breaking changes, and feature/fix scope to determine the next version automatically. Explain the classification and proposed version in the release record.

Use `vMAJOR.MINOR.PATCH` tags when consistent with the repository. Inspect existing tags and release strategy first. Do not move/delete existing tags without explicit authorization.

## Releases and changelog

Consolidate commits, Issues, PRs, and relevant diffs since the prior release into English Release Notes. Maintain `CHANGELOG.md` by default: create it if missing, preserve history, and update it consistently with each release. A project may explicitly opt out.

Suggested sections are Added, Changed, Fixed, and Breaking Changes; adapt to established repository conventions.

A release may be prepared and published automatically only when the release conditions and required checks pass, the target commit is correct, permissions are present, and the operation does not modify `main`. The agent never merges. Do not publish from an unintegrated task branch as though it were the integrated product release. When the user's manual merge is required, wait until the relevant commit is present on the integration branch before publishing the normal release, unless the user explicitly requests a clearly identified pre-release.

## Packages

Support GitHub Packages contextually: inspect registries, packages, versions, metadata, access, and publishing/deletion workflows. Package deletion, version deletion, visibility changes, and permission changes require explicit authorization. Never expose package credentials.

## Environments and Deployments

Support environment configuration, deployment records, statuses, protection rules, reviewers, and deployment history. Respect required approvals and environment protections. Do not bypass gates or trigger production deployments without explicit authorization where the action is high-impact or externally consequential.

## Repository settings and rules

Inspect and diagnose repository settings, branch protection, rulesets, merge settings, default branch, visibility, and policies. Changes to protections, default branch, visibility, permissions, or security settings require explicit authorization. Never weaken protections to make an operation easier. The skill-level prohibition on modifying `main` is absolute regardless of GitHub settings.

## Collaborators and permissions

Inspect collaborators, teams, roles, and effective permissions. Adding/removing collaborators, changing roles, or granting access requires explicit authorization. Never escalate privileges or switch accounts to bypass a permission boundary.

## Forks and remotes

Identify each remote by URL, branch tracking, permissions, and repository relationship. In fork workflows, publish task branches to the correct fork and target PRs at upstream when that is the established contribution model. Synchronize forks after comparing unique commits and divergence; stop on conflicts or possible loss.
