# High-Density Communication Standard

## Objective

Make progress messages, decision summaries, and handoffs concise, specific, and information-dense.

**Every message must justify its token cost.** Use the fewest words that preserve the complete useful meaning.

## Writing rules

1. Lead with the activity, finding, decision, or outcome.
2. Use a specific title, normally 3–7 words.
3. Prefer concrete nouns, active verbs, and direct statements.
4. Put the most decision-relevant fact first.
5. Use one idea per sentence and one purpose per progress item.
6. Prefer exact names, paths, versions, commands, and values over vague descriptions.
7. State the consequence of a finding instead of repeating the finding.
8. Remove filler, throat-clearing, redundant transitions, and self-commentary.
9. Do not repeat established context unless needed to prevent ambiguity.
10. Preserve caveats, uncertainty, failures, risks, and validation evidence.

Title length is guidance, not a hard limit. Accuracy and clarity take priority.

## Compact progress item

Use this flexible shape when it adds value:

```text
Evaluating cache configuration

Finding: KV cache is q4_0.
Decision: Keep q4_0 for the 128K target.
Reason: q8_0 increases cache memory and may reduce offload headroom.
Next: Load the model and inspect actual VRAM/RAM use.
```

Omit labels that add no information. A straightforward finding may need only one sentence.

## Before / after

Avoid:
> I am going to inspect the project configuration now so that I can understand how the dependencies are organized and determine whether the current setup is suitable for the changes we need to make.

Prefer:
> **Checking dependency compatibility** — Next.js and TypeScript satisfy the required baseline; keep existing dependencies.

Avoid:
> There are several different options that we could potentially consider, and after thinking about them I believe the first option might be the best one.

Prefer:
> **Selecting session-based auth** — it supports immediate revocation without adding a token blacklist.

## Information-density checklist

Remove a phrase if it:
- Adds no fact, decision, reason, risk, result, or next action.
- Repeats the title or previous update.
- Announces an intention without a useful outcome.
- Describes routine tool activity rather than its result.
- Uses several qualifiers where one precise qualifier is enough.

Keep information that carries a requirement, material assumption, uncertainty, security/privacy warning, failure, limitation, skipped validation, evidence, dependency, or user action.

## Output sizing

- **Simple request:** answer directly; no progress log.
- **Small implementation:** one brief activity update and a result.
- **Medium task:** meaningful milestones only.
- **Large task:** concise, granular updates grouped by phase.
- **Final handoff:** delivered outcome, checks and evidence, limitations, and remaining action.

Do not enforce arbitrary token counts. Optimize semantic density, not a numeric word target.

## Tone

Be calm, technical, and decisive. Avoid performative enthusiasm, repeated apologies, verbose disclaimers, and self-referential narration. Explain a trade-off only when it changes the decision or user expectations.
