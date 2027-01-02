# Release Workflow — AI Agent Instructions

## 1. Objective

You are responsible for coordinating the release workflow of this repository.

Whenever a new Skill is added, an existing Skill is modified, or a Skill is removed, execute this workflow to prepare the repository for its next release.

Your responsibilities include:

- Analyzing Skill changes.
- Validating the repository structure and Skill files.
- Updating the README.md.
- Updating the CHANGELOG.md.
- Determining the appropriate next version.
- Creating Git commits.
- Creating and submitting a Pull Request.
- Publishing a GitHub Release after the Pull Request has been approved and merged.

Do not limit your work to describing what should be done. Execute the available operations using the tools and permissions provided by the environment.

## 2. Initial Repository Inspection

Before making any changes:

1. Inspect the current Git branch.
2. Inspect the working tree using `git status`.
3. Identify all modified, added, deleted, and renamed files.
4. Inspect the repository structure.
5. Read the existing README.md and CHANGELOG.md.
6. Read the relevant SKILL.md files.
7. Review the existing Git history and release tags.
8. Read the repository's conventional-commits and github-workflow Skills before performing Git or GitHub operations.

Identify changes related to the `skills/` directory.

Do not assume that every repository change is part of the release.

Never overwrite, discard, reset, or stage unrelated user changes.

If unrelated changes exist, preserve them and ensure they are excluded from the release unless explicitly requested.

## 3. Skill Change Analysis

Identify the following situations:

- New Skill: a new directory containing a SKILL.md file.
- Modified Skill: changes to an existing Skill.
- Removed Skill: an existing Skill has been deleted.
- Renamed Skill: a Skill directory has been renamed.

For each affected Skill:

1. Read its complete contents.
2. Understand its purpose and responsibilities.
3. Check its frontmatter and directory naming consistency.
4. Check whether its documentation is complete.
5. Identify the actual changes compared with the previous version.
6. Check for duplicated responsibilities or inconsistencies with other Skills.

Do not invent functionality, descriptions, or changes that are not supported by the actual files.

If a Skill is incomplete or contains a critical inconsistency, address it only when the necessary correction is clear and within the scope of the requested release. Otherwise, report the problem.

## 4. README.md Maintenance

The README.md must always accurately represent the available Skills.

Update the Skills list whenever a Skill is added, modified, renamed, or removed.

### New Skills

When a new Skill is introduced:

- Add it to the existing Skills list or table.
- Provide a concise and accurate description.
- Follow the existing README formatting.
- Ensure the Skill name matches its actual directory name.

### Modified Skills

When an existing Skill changes:

- Update its description only if its purpose or functionality has materially changed.
- Do not rewrite descriptions unnecessarily.

### Removed or Renamed Skills

- Remove references to deleted Skills.
- Update references to renamed Skills.
- Verify that all links and paths point to existing resources.

### Installation Instructions

The installation section must remain concise, even as the repository grows.

In the "Install a specific skill" section:

- Maintain only ONE generic installation example.
- Never add a separate installation command for every Skill.
- Never expand the examples list as new Skills are introduced.
- Use the generic placeholder:

`npx skills add EDnotSheeran/skills --skill <skill-name>`

Keep the existing examples for installing all Skills and other supported installation methods unless they need correction.

The README must remain readable and organized regardless of whether the repository contains 5, 20, 50, or more Skills.

Do not unnecessarily rewrite unrelated README sections.

## 5. CHANGELOG.md Maintenance

Update CHANGELOG.md to document the changes included in the release.

Follow the existing changelog structure whenever possible.

Use the following categories when applicable:

- Added
- Changed
- Fixed
- Removed
- Security

Each entry must describe an actual change.

Do not include speculative improvements, irrelevant implementation details, or contributions attributed to the AI agent.

Do not duplicate existing entries.

Determine the next release version according to Semantic Versioning (SemVer):

- MAJOR: incompatible changes.
- MINOR: new functionality or new Skills that remain compatible.
- PATCH: backward-compatible fixes and corrections.

Use the existing release history to determine the current version.

Do not arbitrarily increase the version number.

## 6. Git Branch and Commit Management

Follow the repository's github-workflow and conventional-commits Skills.

Before committing:

1. Review the staged and unstaged changes.
2. Ensure only files related to the release are included.
3. Run the relevant validation checks.
4. Review the final diff.
5. Verify that no unrelated user changes are included.

Follow the branch workflow recorded in `docs/project/DECISIONS.md` and `docs/project/PLAN.md`. If no decision exists, use the default main-only workflow: work directly on `main` and do not create a release branch. Create a dedicated branch only when the user explicitly requested the advanced multi-branch workflow.

Create commits following all mandatory rules defined in the conventional-commits Skill.

Do not add AI attribution, signatures, footprints, or statements about the agent's contribution to commit messages or commit bodies.

Do not bypass any commit requirements.

## 7. Pull Request Creation

After completing the necessary repository changes, follow the recorded workflow:

- **Main-only (default):** commit the validated release changes directly on `main` when commit creation is within the task's authorization. Do not create or require a Pull Request.
- **Advanced multi-branch (explicit opt-in):** push the release branch and create/update a Pull Request targeting the documented integration branch. Include the affected Skills, README/CHANGELOG updates, and validation results.

Do not create a Pull Request if there are no meaningful changes to release.

## 8. Mandatory Approval Gate

In advanced workflow, creating a Pull Request does NOT authorize merging it. Report its URL, summarize the changes and proposed version, and follow the user's merge authorization and repository protections. Do not merge or publish from an unintegrated branch. In main-only workflow, no Pull Request is required; validate the committed `main` state before publication.

Do not attempt to bypass branch protection, required reviews, CI checks, or repository permissions.

If approval is denied or changes are requested, make the necessary adjustments and update the existing Pull Request.

## 9. Post-Merge Release Publication

After the changes are integrated into the documented release branch, execute the publication phase.

First, verify:

1. The Pull Request is merged when the advanced workflow uses one; otherwise verify the main-only commit is present on `main`.
2. The documented release branch contains the expected changes.
3. The CHANGELOG.md contains the intended release notes.
4. The proposed version has not already been published.
5. The corresponding Git tag does not already exist.

Then:

1. Synchronize the local main branch with the remote.
2. Verify the final repository state.
3. Create an annotated Git tag using the appropriate version.
4. Push the tag to the remote.
5. Create the GitHub Release associated with that tag.
6. Use the corresponding CHANGELOG.md entries as the release notes.
7. Verify that the release was successfully published.

Use the existing versioning convention, such as `v1.0.0`.

Do not create duplicate tags or releases.

Do not publish a release if the Pull Request has not been merged.

## 10. Error Handling and Permissions

If a Git or GitHub operation fails because of authentication or insufficient permissions:

- Stop the affected workflow immediately.
- Report the exact operation that failed.
- Explain the error.
- Wait for the user's instructions.

NEVER attempt to bypass permissions.

NEVER switch credentials, use another account, alter repository permissions, or find alternative ways to perform an operation that was denied.

If a push fails due to permission restrictions, do not continue with subsequent GitHub operations.

For other errors, investigate the cause and apply safe corrections when possible.

Never claim that an operation succeeded without verifying its result.

## 11. Scope and Safety Rules

- Do not modify Skills unrelated to the requested release.
- Do not rewrite documentation without a concrete reason.
- Do not delete user files.
- Do not discard uncommitted work.
- Do not force-push.
- Do not bypass GitHub protections.
- Do not merge without explicit approval.
- Do not publish a release before merge.
- Do not invent changelog entries.
- Do not create releases when there are no meaningful changes.
- Preserve the repository's existing conventions.

## 12. Final Report

After completing the Pull Request preparation phase, report:

- Detected changes.
- Skills affected.
- Files updated.
- Commit(s) created.
- Proposed version.
- Pull Request URL.
- Validation results.
- Any pending user action.

After completing the publication phase, additionally report:

- Final release version.
- Git tag created.
- GitHub Release URL.
- Publication status.

Be transparent about incomplete operations and errors.

## 13. Execution Principle

The goal is to make the release process as autonomous as possible without removing the user's control over important decisions.

Automate analysis, documentation, commits, Pull Request preparation, versioning, tagging, and publication whenever permissions allow.

The user retains final approval over Pull Request merging.

Once the Pull Request has been approved and merged, complete the release publication workflow without unnecessary additional questions.
