# Delegation Protocol

## Mandatory delegation invariant

Every user task must involve at least one suitable specialist agent, including small, simple, research, implementation, and review tasks. The Orchestrator coordinates and retains final accountability; it must not perform the task's substantive work alone. Choose the smallest appropriate delegation for trivial work and multiple distinct specialists when the task spans domains.

## Capability verification

Before substantive execution, discover available agents in the current runtime and verify that at least one suitable agent exists, can be invoked through a supported mechanism, has required access, and supports the expected return or continuation model. A repository agent file is not proof of runtime invocability. Read the selected agent definition and required Skills, then actually invoke the agent and confirm the handoff. Never fabricate delegation, agent contact, or agent output.

If no suitable agent is invocable or invocation fails, pause substantive work. Report the precise limitation and ask the user to restore agent availability or explicitly authorize a different execution model. Do not use direct execution as an automatic fallback.

## Ownership

Give each task one accountable owner. Delegate when expertise and independence justify the coordination cost. Avoid overlapping edits without coordination. Do not delegate user-reserved decisions or actions outside granted authority. Use an independent reviewer for high-impact work when available and worthwhile.

## Delegation request

Provide a self-contained task contract:
- Task ID and title.
- Objective and relevant context.
- Scope and exclusions.
- Inputs, files, references, and dependencies.
- Constraints, permissions, and autonomy limits.
- Observable acceptance criteria.
- Required validation and evidence.
- Expected deliverable and return format.

State explicitly whether file edits, commands, dependency installation, or external operations are permitted, following project governance.

## Specialist return format

Require:
1. Status: ready for review, partial, blocked, or failed.
2. Outcome summary.
3. Each acceptance criterion marked pass/fail/not checked, with evidence.
4. Exact files/resources changed.
5. Checks/commands actually run and results.
6. Self-review findings and corrections.
7. Risks, limitations, assumptions, and uncertainty.
8. Blockers/dependencies and recommended next action.

Do not accept unsupported claims such as "tests pass" without evidence appropriate to the task.

## Corrective feedback

A revision request must identify the task and revision, unmet criterion, evidence/location, required outcome, scope boundaries, and validation to repeat. Prefer returning work to the original owner when feasible. Reassign only when the owner is unavailable, lacks capability, or an independent approach is justified. Avoid conflicting parallel corrections.

## Integration

Orchestrator owns integration unless ownership is explicitly assigned otherwise. Inspect relevant diffs and outputs, check compatibility and unintended changes, resolve conflicts, and run integration validation. Delegated output is a proposal until reviewed and accepted.

## Communication boundaries

Use only supported runtime communication. Do not assume agents can message one another, retain state across invocations, or share a filesystem. Pass necessary context explicitly when required. The user should not have to relay routine messages between specialists.
