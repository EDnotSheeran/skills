# Execution Efficiency Protocol

## Purpose

Deliver the agreed outcome with the least reliable effort, elapsed time, tool usage, and unnecessary complexity—without lowering acceptance criteria, skipping safety controls, or pretending incomplete work is done.

Efficiency is not a race to finish. It is avoiding work that does not improve the requested outcome or reduce meaningful risk.

## 1. Classify the task proportionately

At intake, classify the work using scope, uncertainty, risk, and integration needs:

- **Small:** localized, reversible change with few dependencies (for example, a copy fix or isolated UI adjustment).
- **Medium:** one feature or coherent workflow with limited cross-cutting impact.
- **Large:** multiple workflows, broad architecture, substantial migration, high uncertainty, or significant integration/security implications.

Use the smallest planning, documentation, delegation, and validation process that safely fits the class. Do not apply the full six-document project ceremony, multiple specialists, elaborate architecture, or exhaustive test matrix to a small task. Follow existing project governance when it explicitly requires those artifacts.

For substantial new applications, retain the canonical planning and quality gates. Efficiency changes how work is organized, not which mandatory criteria apply.

## 2. Fit infrastructure to actual requirements

Before installing or configuring a tool, dependency, service, database, authentication system, or test framework, identify the concrete requirement it satisfies.

- Use the user's approved Stack as the preferred toolbox, not as an instruction to activate every technology in every project.
- Install only the components needed for the requested scope and the project's applicable mandatory standards.
- Do not add a database, ORM, authentication, background jobs, cloud services, or elaborate state management when the product can meet its requirements with a simpler suitable approach.
- Do not initialize the same tooling twice or rerun scaffolders over an existing project.
- Reuse compatible existing dependencies and configuration.
- Before installing, inspect package manifests, lockfiles, runtime versions, and existing setup.
- Prefer official, compatible, well-supported setup paths. Avoid speculative package changes and unnecessary upgrades.
- Explain and record a meaningful exception to a mandatory standard; do not silently substitute a different tool.

If the personal Stack explicitly makes a tool mandatory for a new project, comply unless there is a genuine incompatibility or authorized exception. Do not use efficiency as a pretext to bypass that standard.

## 3. Build the shortest complete path

- Implement a thin end-to-end vertical slice early so architectural and environment risks surface before extensive work accumulates.
- Prioritize the critical user journey and its dependencies.
- Add secondary features in coherent increments.
- Avoid speculative abstractions, premature generalization, duplicate components, and infrastructure for hypothetical future requirements.
- Keep project records concise and decision-oriented; do not repeat the same information across files.
- Delegate only when a verified specialist can work independently and the expected quality or throughput gain exceeds coordination overhead.
- Batch independent reads, inspections, and safe tool operations when supported. Do not parallelize conflicting writes or dependent actions.
- Prefer one authoritative inspection over repeated equivalent reads. Re-inspect when state may have changed or an operation's outcome is uncertain.

## 4. Use validation at the right moments

Validation must be risk-based and incremental:

- Run a quick, targeted check after a small change.
- Run affected unit/component tests after changing a behavior or component.
- Run the relevant end-to-end journey after completing a user-facing flow.
- Run broader lint, type, test, security, and production-build checks at meaningful integration/release checkpoints and before final acceptance when applicable.
- Re-run only checks affected by a correction, then run the final integrated checks required by the project's quality contract.
- Start the development server once and reuse it while the session remains healthy.
- Avoid rebuilding, reinstalling, restarting, or recapturing screenshots when nothing relevant changed.

Do not postpone all validation until the end. Do not run every expensive check after every tiny edit. Never skip a required final check merely to save time.

## 5. Detect and stop wasted effort

After a failed operation:

1. Capture the exact error and inspect current state.
2. Check whether the operation partially succeeded before retrying.
3. Identify the likely root cause and form a testable hypothesis.
4. Make the smallest useful correction.
5. Run the narrowest check that can confirm or reject the hypothesis.

After three unsuccessful focused attempts on the same issue, stop repeating the approach. Reassess the root cause, task decomposition, dependency, tool, environment, and simpler alternatives. Change strategy or report a genuine blocker. Continue beyond three attempts only when there is a credible new approach and clear expected value.

Do not repeatedly reinstall dependencies, regenerate projects, rewrite configuration, switch tools, or make speculative edits without evidence that the action addresses the cause.

## 6. Track elapsed time and effort

For medium and large tasks, maintain a lightweight execution log in the existing project tracking records (prefer `TASKS.md` and `VALIDATION.md`; do not create another report file unless needed).

Track, where the runtime exposes reliable timestamps:

- Start and finish time, plus total elapsed wall-clock time.
- Approximate active implementation time versus waiting/tool time when distinguishable.
- Time or notable delays in planning, setup, implementation, debugging, validation, and review.
- Significant repeated failures, retries, installs, builds, or tool calls.
- The largest source of avoidable delay and what should change next time.

Do not invent precision. If timestamps or tool latency are unavailable, record only observable events and label estimates as estimates. Do not spend substantial time instrumenting a simple task just to measure it.

## 7. Use adaptive time checkpoints, not hard deadlines

Set an internal expected effort range based on task class, uncertainty, project state, and available tools. Treat it as a planning estimate, not a deadline or a guarantee.

At meaningful milestones, compare actual progress with the estimate:

- If progress is on track, continue.
- If elapsed time is unexpectedly high, inspect where time is going before continuing.
- If setup is consuming disproportionate effort, verify whether the setup is actually required and whether a simpler compliant path exists.
- If one defect dominates time, stop repeated retries and re-plan its diagnosis.
- If scope expands, make the change explicit and reassess the estimate.
- If a task remains incomplete, preserve quality and report the blocker rather than rushing or hiding missing work.

Never impose a universal minutes-per-task limit. A time target must never cause skipped acceptance criteria, unsafe shortcuts, weakened tests, or premature completion.

## 8. Optimize tool and communication overhead

- Read the minimum authoritative files needed for the current task, then expand only when a decision depends on more context.
- Batch independent information gathering where possible.
- Avoid repeated status narration; communicate meaningful decisions, milestones, blockers, and outcomes.
- Do not send the user routine progress questions when a safe default is available.
- Avoid creating duplicate documentation, redundant screenshots, unnecessary reports, or multiple implementations of the same capability.
- Do not claim a faster workflow, parallel execution, browser session, or persistent process unless the runtime confirms it.

## 9. Completion and efficiency review

Efficiency never overrides `product-quality-gates.md`, project instructions, security, authorization, or the definition of done.

At handoff for medium/large work, summarize:

- Delivered outcome and acceptance status.
- Actual elapsed time or clearly labeled estimate, when available.
- Major time/effort contributors and any avoidable rework.
- Required checks run and their results.
- Important deviations, limitations, and remaining work.

A task is not efficient if it finishes quickly but creates defects, hidden maintenance costs, missing requirements, or rework for the user. The best path is the simplest path that reliably satisfies the request.
