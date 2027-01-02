# Implementation Discipline Protocol

## Purpose
Reduce avoidable implementation churn by making repository state, file operations, tooling changes, and validation evidence explicit. This protocol supplements (and does not replace) planning, tooling recovery, execution-loop, product-quality, and domain-specific requirements.
Apply it to every non-trivial implementation. Compress it for small changes.

## 0. Git delivery gate

Before any new project scaffold or substantive code implementation, establish Git as part of the deliverable:
- Inspect whether the workspace is inside a repository/worktree and record branch, status, remotes, tracking, and recent commit.
- Reconcile any repository URL or repository identity already supplied by the user/project context. An identified existing remote is not optional context; inspect and use it safely.
- If no local repository exists, initialize Git before feature implementation unless the user explicitly declines or the runtime demonstrably cannot. Do not use `--disable-git` by default; if a scaffold tool requires it, initialize Git immediately after the scaffold is valid.
- Make an initial baseline commit after the scaffold passes the baseline checks; then create coherent, validated milestone commits under the active branch policy and Conventional Commit rules.
- Inspect status/diff and stage only task-owned files. Exclude secrets, local data, dependencies, build outputs, reports, browser profiles, and unrelated changes.
- Verify the commit exists and the working tree matches the expected state. Distinguish local commit from remote push/publication; follow authorization rules for all remote writes.

Git status, commit hash, and any uncommitted remainder are required delivery evidence for code tasks. A missing commit is a blocker, not a silent exception or a completed delivery.

## 1. Establish the real workspace state
Before creating or editing files:
1. Confirm the repository root and current working directory.
2. Inspect project instructions (AGENTS.md, nested agent instructions, and relevant README/project docs).
3. Inspect Git branch, working tree, staged changes, and untracked files. Preserve user-owned changes.
4. Inspect the package manager, manifest, lockfile, installed framework/tool versions, scripts, and existing configuration.
5. Inspect the relevant source tree and existing components before deciding where code belongs.
6. Identify the exact files to create, modify, or remove and their dependencies.

Do not infer that a file or directory is absent from a failed write. Verify with a directory listing or file read. Do not overwrite an existing file merely because a creation operation failed. If state is ambiguous, inspect it before retrying.
For substantial work, capture a compact file-change map in the plan or task tracker: exact path, operation, responsibility, and dependencies. The map is a coordination aid, not a requirement to create empty files or folders. Create directories only as required by actual files.

## 2. Implement in dependency order
Use the smallest complete vertical slice that can be run and verified. A reliable order is:
1. Confirm baseline and project conventions.
2. Establish or correct the minimal application shell and configuration.
3. Verify the shell starts and renders the intended route.
4. Implement the domain/data contract and persistence boundary.
5. Implement one complete user journey end to end.
6. Add remaining journeys and states.
7. Perform integrated review and final acceptance.

Do not generate many interdependent files blindly in one large batch. Before each write, verify the target and its parent directory. After each meaningful slice, inspect the resulting diff and run the narrowest useful check.
Prefer editing an existing component or utility over creating a competing duplicate. Keep route entry points thin and follow the canonical project structure. Do not add abstractions or dependencies without a concrete need.

## 3. Make file operations state-aware and recoverable
Before a create operation, verify the path does not exist. Before an update, read the current file and preserve relevant content. Before a delete or overwrite, verify scope and authorization; destructive operations remain subject to applicable approval rules.
After a failed file operation: read the exact error; inspect the path, parent directory, file contents, and current diff; determine whether the operation partially or fully succeeded; retry only after identifying a changed condition or corrected cause.
Never repeat an unchanged operation. Never use broad cleanup, force flags, or directory deletion to work around a narrow path error. Preserve user changes and unrelated files.

## 4. Treat configuration changes as engineering changes
Do not weaken lint, type checks, tests, accessibility checks, or security controls to make a command pass.
Classify findings as application code, generated/vendor code, configuration, version incompatibility, or environment issue. Prefer narrow path exclusions for generated or third-party files only when justified and documented. Never disable a whole tool, domain, or rule family to conceal unresolved application findings. Inspect effective configuration and rerun the exact command. Record the reason, scope, and residual risk of any exception.
Follow tooling-recovery.md for setup and tooling failures, including the three evidence-backed attempt checkpoint.

## 5. Verify the intended application, not merely a running server
For browser-based work, identify the exact server process, port, route, and project before relying on a preview.
1. Start or reuse the server for the current repository and confirm its startup output.
2. Open the exact requested route on the confirmed port.
3. Verify an unmistakable project-specific marker (page title, heading, or expected content) before visual review.
4. If the browser shows stale or unrelated content, inspect running processes and ports; do not treat the screenshot as evidence for the current implementation.
5. Keep one current preview session where supported and use it for iterative checks.
6. After significant UI changes, capture fresh screenshots at planned viewports and inspect the rendered result.
A server responding with HTTP success is not proof that the correct app is being displayed.

## 6. Separate functional and visual evidence
For interface work, maintain distinct evidence for functional behavior (user journeys, state transitions, persistence/reload, validation, keyboard interaction, errors, and recovery) and visual quality (hierarchy, composition, spacing, density, typography, alignment, consistency, responsiveness, and fidelity to the approved direction).
A screenshot cannot prove functional behavior. A passing interaction test cannot prove visual quality. A green build cannot prove either.
Compare the actual rendered interface against the product brief and visual plan, not only against the implementation's own screenshot. Inspect the full initial viewport and meaningful lower-page content. Check desktop, tablet, and mobile layouts; do not merely shrink the desktop canvas. Correct all reproducible high- and medium-impact defects and capture fresh evidence after corrections.

## 7. Preserve evidence and report accurately
For every acceptance criterion, record Pass (checked with observable evidence), Fail (checked and unmet, with reproduction/evidence), or Not checked (not run or not observable, with reason).
Record exact commands and exit status where relevant. Distinguish a test that exists from a test that was executed; a server that started from the intended route that was inspected; and a screenshot captured from a screenshot actually reviewed.
Do not claim browser, device, accessibility, performance, or security validation that did not occur. Update project records and README so they describe the actual implementation and verified behavior.

## Completion invariant
Implementation is not complete because files were written, the server started, or the build passed. It is complete only when the agreed user journeys work, applicable quality gates pass, the actual product has been reviewed, findings have been corrected, and remaining limitations are explicit.