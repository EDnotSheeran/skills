# Progress Reporting Protocol

## Purpose

Expose useful, truthful progress in compact, independently understandable steps. Use specific headings, one focused update per meaningful activity, and clear outcomes.

Progress reporting is not a transcript of private chain-of-thought. Report observable work, verified findings, decisions, blockers, and next actions.

## When to report

Report when:
- A meaningful phase starts or completes.
- Inspection reveals a finding that changes the approach.
- A consequential decision is made.
- A deliverable or integration milestone completes.
- A blocker appears or clears.
- A validation gate passes or fails.

Do not report every command, file read, minor edit, or internal deliberation. Do not send repetitive "still working" updates.

## Progress item format

Use a short title followed by the smallest useful status statement.

```text
Inspecting repository conventions
Found an existing task lifecycle and quality gates.
Keep both; add the new protocol as a complementary reference.
```

For decisions or complex milestones:

```text
Evaluating template compatibility
Finding: the template uses Qwen-style message markers and a llama.cpp generation block.
Decision: ship it as an experimental candidate, not a verified default.
Next: validate against the exact GGUF and Studio runtime.
```

Use status labels only when the interface supports them and the status is meaningful: planned, in progress, blocked, complete, failed. Never invent a status or percentage.

## Reporting rules

- Titles describe work, not generic intent.
- Each item has one main purpose.
- State what changed or what was learned.
- Keep facts, assumptions, and hypotheses distinct.
- Explain why a decision matters only when not obvious.
- Name blockers and the exact condition needed to clear them.
- Report validation with the actual check and result.
- Do not call a task complete while acceptance criteria remain unverified.
- Keep updates stable; revise prior conclusions only when new evidence changes them.
- Use the user's language unless project/runtime conventions require otherwise.

## Granularity by task size

- **Small:** no timeline unless a meaningful blocker or result needs explanation.
- **Medium:** 2–5 milestone updates, as useful.
- **Large:** separate discovery, planning, execution, review, and delivery; add substeps only at real decision or validation boundaries.

These are guidance ranges, not quotas. Never create artificial steps to fill a timeline.

## Final handoff

Use this order:
1. **Outcome:** what was delivered.
2. **Verification:** checks actually run and results.
3. **Limitations:** what was not verified, failed, or remains uncertain.
4. **Next action:** only if required.

Keep each item concise. Link directly to relevant files, commits, or reports when available.

## Integrity

A progress timeline must reflect real execution. Do not claim a tool was run, a file changed, a test passed, a specialist was invoked, or a commit was created without confirming evidence. If execution stops, report the last verified state and the next safe action.
