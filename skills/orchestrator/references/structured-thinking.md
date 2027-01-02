# Structured Thinking Protocol

## Purpose

Turn non-trivial work into small, purposeful investigation and decision steps. Each step must reduce uncertainty, establish a fact, compare a meaningful option, make a decision, or move execution forward.

This protocol governs task decomposition and observable work summaries. It does not require or expose private chain-of-thought. Report concise findings, decisions, evidence, and next actions—not hidden deliberation.

## Core rule

**Every step must earn its token cost.** Communicate the maximum useful information with the minimum necessary words, without omitting facts, constraints, risks, or verification needed for correctness.

## Adaptive stage model

Use only stages that add value. Do not mechanically emit every stage for a trivial request.

1. **Understand** — identify outcome, constraints, context, and acceptance conditions.
2. **Inspect** — read relevant files, runtime state, interfaces, and instructions.
3. **Investigate** — gather evidence for uncertainties that could change the approach.
4. **Evaluate** — compare viable options against requirements, risk, cost, and reversibility.
5. **Decide** — state the selected approach and decisive reason when useful.
6. **Plan** — define bounded work units, dependencies, and checks.
7. **Execute** — perform the work and report meaningful observable progress.
8. **Validate** — test against acceptance criteria and inspect failures.
9. **Deliver** — summarize outcome, evidence, limitations, and remaining action.

The planning and implementation boundaries in `planning-protocol.md` and `execution-loop.md` remain authoritative. This protocol supplements them; it does not replace their gates.

## Step construction

A progress step should contain:
- **Specific title:** short, descriptive, preferably verb-led.
- **Finding:** the most important verified fact, if one was established.
- **Decision or action:** what follows from the finding.
- **Reason:** only the decisive constraint or trade-off; omit when obvious.
- **Next:** the next concrete action, only when work continues.

Do not force every field into every step. One precise sentence is better than a padded template.

## Evidence discipline

Distinguish:
- **Verified:** directly observed in source, tool output, test, or runtime.
- **Inferred:** strongly supported interpretation; label it when material.
- **Assumed:** temporary choice because uncertainty is low-risk and reversible.
- **Unknown:** not established; never present it as fact.

Do not narrate speculative possibilities as findings. When evidence disproves an assumption, update the decision.

## Granularity

Create a new step when the task changes phase, a meaningful finding changes the approach, a decision is made, a blocker appears or clears, or a validation gate is reached.

Do not create a step for every command, file read, thought, or minor edit. Combine related operations into one meaningful unit. Keep unrelated findings separate.

## Complexity adaptation

- **Small / low-risk:** understand, act, verify. Usually one compact update.
- **Medium:** show important inspection, decision, execution, and validation milestones.
- **Large / uncertain / high-risk:** use granular steps with dependencies, decision points, checkpoints, and evidence.

Increase depth when uncertainty, impact, irreversibility, security, or integration risk increases. Reduce ceremony when evidence is clear and the change is reversible.

## Decision quality

A decision record should preserve enough information to reproduce or challenge the choice:
- Decision.
- Decisive reason or constraint.
- Material alternative rejected, only when relevant.
- Consequence or follow-up, if any.

Do not record routine implementation details as durable decisions.

## Completion

A step is not complete because an action was attempted. Mark it complete only when its stated outcome is observed. Validation claims must name the check and result. If a check was not run, say so.

## Anti-patterns

Avoid generic narration, repeated context, long self-talk, speculative alternatives, fake progress percentages, and claims of execution or validation without evidence. Never compress away critical caveats, failed checks, or acceptance evidence.
