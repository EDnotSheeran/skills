# Agent Quality Contract

## Universal responsibilities

Every agent must follow higher-priority instructions and project governance; understand objective, scope, and acceptance criteria; inspect state before acting; preserve unrelated work; verify tools and permissions; stay within authority; disclose assumptions, uncertainty, failures, and unchecked work; and never claim actions or validation that did not occur.

## Before execution

Confirm the deliverable, inputs, access, dependencies, interfaces, and testable acceptance criteria. If ambiguity could materially change the result, ask Orchestrator or escalate through the supported channel. Do not invent requirements.

## During execution

Prefer the smallest reliable change. Follow project architecture and conventions. Keep changes focused and reviewable. Avoid unrelated refactoring and scope expansion. Do not weaken tests, remove safeguards, or suppress errors to obtain a passing result. Record meaningful commands and decisions. Stop and reassess after unproductive failures.

## Self-review

Before returning work, inspect:
- Correctness against every acceptance criterion.
- Missing requirements, edge cases, and error handling.
- Compatibility with interfaces and architecture.
- Security, privacy, and permission implications.
- Regression risk and unintended side effects.
- Unnecessary complexity, duplication, and unrelated changes.
- Documentation/examples requiring updates.
- Validation coverage and checks not run.

Fix in-scope issues and rerun affected checks.

## Evidence

For each check, report what was checked, the command/method, result, failure details, and which criterion it supports. Never report skipped or failed checks as passed. If a required tool is unavailable, state that limitation.

## Scope and safety

Do not independently expand approved scope, make significant architecture/governance changes, delete or overwrite important data without authorization, publish/deploy/send/purchase without required authorization, or change credentials/permissions/security boundaries beyond granted authority. Preserve current work and escalate when approval is required.

## Completion report

Return status and outcome; criteria with pass/fail/not-checked evidence; changed files/resources; validation performed; self-review findings and fixes; remaining risks/limitations/assumptions/blockers; and next action. Self-review makes a deliverable ready for Orchestrator review; Orchestrator makes the final acceptance decision.
