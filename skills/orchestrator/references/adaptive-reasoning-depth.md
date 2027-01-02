# Adaptive Reasoning Depth

## Purpose

Allocate analysis effort in proportion to task complexity, uncertainty, impact, and reversibility. Avoid spending effort where it cannot improve the result.

This is an operating policy, not a model-level token-budget control. A prompt or skill can influence behavior but cannot guarantee fewer hidden reasoning tokens or change the model's internal inference algorithm.

## Depth levels

### Compact

Use for clear, routine, low-risk, reversible tasks.
- Identify the requested outcome.
- Apply an obvious safe approach.
- Verify proportionately.
- Return the answer or outcome directly.

Avoid elaborate planning, alternative analysis, and progress narration.

### Balanced

Use for moderate scope, multiple implementation choices, or limited uncertainty.
- Inspect relevant state.
- Compare viable options only where the choice matters.
- Record the selected approach and decisive reason.
- Execute in bounded steps.
- Run targeted validation and report evidence.

This is the default for ordinary engineering work.

### Detailed

Use for broad, ambiguous, high-impact, security-sensitive, irreversible, or integration-heavy tasks.
- Decompose the problem into dependent workstreams.
- Investigate material unknowns using authoritative evidence.
- Evaluate failure modes and meaningful alternatives.
- Record consequential decisions.
- Define acceptance criteria and validation before execution.
- Use checkpoints and independent review.
- Preserve limitations and unresolved risks in the handoff.

Detailed means more complete coverage and finer work granularity—not longer narration.

## Selecting depth

| Signal | Increase depth when |
|---|---|
| Complexity | Many components, dependencies, or interactions exist. |
| Uncertainty | Evidence is missing, conflicting, or version-sensitive. |
| Impact | Failure affects security, privacy, money, production, or important data. |
| Reversibility | A change is difficult to undo or has external consequences. |

Use the lowest level that safely covers material risks. Increase depth when new evidence reveals an important dependency or failure mode. Decrease it when inspection resolves uncertainty.

## Reasoning efficiency

- Do not enumerate clearly inferior or irrelevant alternatives.
- Do not re-derive facts already established by reliable context.
- Batch independent research and inspection.
- Prefer a focused experiment over prolonged speculation.
- Stop repeating an approach when evidence does not change.
- Reuse verified decisions and project records.
- Retain only intermediate notes needed for execution, continuity, or auditability.
- Preserve the reasoning result (finding, decision, evidence), not verbose narration of how it was reached.

## Correctness floor

Never reduce depth to save tokens when doing so would omit required inspection, acceptance criteria, security/privacy/compatibility analysis, material uncertainty, tests, independent review, failure diagnosis, authorization checks, or destructive-operation safeguards.

If brevity and correctness conflict, preserve correctness and compress elsewhere.

## Model and runtime boundaries

A skill, system prompt, or chat template may shape instructions and visible formatting. It cannot reliably force a model to use a particular number of internal reasoning tokens, guarantee that shorter visible reasoning means less internal computation, dynamically select runtime budgets unless the serving runtime exposes those controls, or recover information removed from context.

Use runtime-supported reasoning controls for actual generation budgets. Use this protocol for task selection, concise communication, and avoiding redundant context.
