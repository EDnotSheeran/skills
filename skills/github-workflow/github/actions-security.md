# GitHub Actions, Checks, and workflow security

## Scope

Provide full management of GitHub Actions: create, edit, inspect, diagnose, optimize, and delete workflows; manage reusable workflows, composite actions, triggers, jobs, dependencies, matrices, artifacts, caches, environments, permissions, integrations, runs, and logs.

Respect project-defined build/test/lint commands. This skill does not decide the application's test strategy or invent validation commands.

## Mandatory security review

Every created or modified workflow must receive a security review before it is applied. Check at minimum:

- `GITHUB_TOKEN` permissions are least-privilege and scoped at workflow/job level where appropriate.
- Third-party Actions are trusted, maintained, and pinned to immutable commit SHAs where practical; review provenance and supply-chain risk.
- Secrets are not printed, interpolated into unsafe contexts, uploaded as artifacts, or exposed to untrusted code.
- Fork pull-request workflows do not expose privileged secrets or write-capable tokens to untrusted code.
- Expressions derived from user-controlled Issue/PR/comment content are not inserted unsafely into shell scripts.
- `pull_request_target` is not used to execute untrusted fork code with privileged context.
- Shell scripts quote inputs, validate parameters, and avoid injection.
- Artifacts and caches cannot be poisoned across trust boundaries.
- Reusable workflows and composite actions have reviewed permissions and inputs.
- Deployment environments and approvals remain enforced.
- Workflow changes cannot merge into or otherwise modify `main`.

If a workflow is insecure, explain the risk and propose a safer design. Do not weaken security to make a workflow pass.

## Runs and checks

Inspect workflow runs, jobs, steps, annotations, logs, artifacts, checks, and commit statuses. Redact secret-like values in reports. Diagnose the root cause before rerunning. Retry transient failures within the global bounded retry policy; do not repeatedly rerun deterministic failures.

Support creating and administering Checks and Commit Statuses where appropriate and permitted. Clearly distinguish a check created by this skill/integration from a project CI result.

## Workflow deletion

Deleting workflows or disabling automations is destructive/high-impact and requires explicit authorization. Before deletion, inspect triggers, dependents, badges, required checks, branch protection references, and downstream integrations.
