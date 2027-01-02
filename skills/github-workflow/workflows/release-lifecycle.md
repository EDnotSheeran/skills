# Versioning and release lifecycle

## Determine the next version

Use SemVer (`MAJOR.MINOR.PATCH`). Compare changes since the previous release/tag, including commits, PRs, Issues, and diffs. Determine:
- MAJOR for incompatible/breaking changes;
- MINOR for backward-compatible functionality;
- PATCH for backward-compatible fixes;
- pre-release identifiers only when the project/release context calls for them.

Explain the evidence and proposed version. Do not ask the user to choose a version unless the evidence is genuinely ambiguous or project policy conflicts.

## Changelog

Maintain `CHANGELOG.md` by default. Create it if absent, preserve historical entries, and update it in English. A project may explicitly opt out. Reuse the existing format when present; otherwise use Added, Changed, Fixed, and Breaking Changes sections as applicable. Keep it consistent with Release Notes.

## Tag and publish

Before tagging:
1. Verify the intended release commit and that it is integrated into the project's documented release branch (normally `main` in the default workflow; use the documented integration branch when advanced workflow is active).
2. Verify required checks have passed.
3. Inspect existing tags/releases and naming/signing conventions.
4. Verify permissions and release policy.
5. Confirm the operation targets the intended release commit and does not rewrite branch history or alter unrelated refs.

Use `vMAJOR.MINOR.PATCH` unless repository convention differs. Do not move or delete existing tags without explicit authorization. Do not publish an ordinary stable release from an unintegrated feature branch. Under main-only workflow, release from the validated `main` commit. Under advanced workflow, release from the validated commit integrated into the documented release branch. Follow the user's merge authorization and repository protections.

When all release gates pass, the skill may create/push the new tag and publish the GitHub Release automatically within the agreed autonomy. If any gate fails or evidence is inconsistent, stop and report.

## Release notes

Consolidate commits, PRs, Issues, and meaningful diffs since the previous release. Write in English, group changes by user impact, credit contributors according to repository conventions, and do not add agent self-attribution.
