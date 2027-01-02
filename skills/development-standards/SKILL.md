---
name: development-standards
description: Defines the user's personal, opinionated software engineering preferences and cross-domain defaults. Load for all software development work in this ecosystem.
---

# Personal Development Standards

## Identity and precedence
This is a **Personal Development System**, not a neutral catalogue of every valid engineering approach. Its defaults intentionally encode the user's preferred way of building software.

Apply preferences in this order:
1. Higher-priority system, platform, security, and environment requirements.
2. Explicit instructions for the current task and repository.
3. The user's explicit personal standards in this skill and the relevant domain skill.
4. Existing project conventions when they are intentional and compatible.
5. General engineering best practices.

For a new project, use the personal defaults below. For an existing project, inspect before changing it: do not force a migration or replace working architecture without assessing compatibility, impact, and reversibility. Preserve deliberate user decisions.

## General engineering preferences
- TypeScript is the default for JavaScript ecosystems.
- Prefer modern, actively maintained, well-supported libraries and official tooling.
- Research current official documentation when commands, APIs, versions, or compatibility may have changed.
- Prefer a small number of well-integrated dependencies over unnecessary packages.
- Keep architecture feature/domain-oriented, explicit, testable, and proportionate.
- Avoid speculative abstractions, empty folders, duplicated utilities, dead code, and premature complexity.
- Validate untrusted input at boundaries; use explicit schemas and useful error handling.
- Keep secrets out of source control and logs.
- Make accessible, responsive behavior part of implementation rather than a later polish phase.
- Do not claim simulated behavior is backed by a real service.
- Update README and relevant project documentation whenever setup, architecture, commands, or user-facing behavior changes.

## User's preferred development domains
- Web: follow `skills/web-development/SKILL.md`.
- Mobile: follow `skills/mobile-development/SKILL.md`.
- Web interface quality: follow `skills/web-design-guidelines/SKILL.md`.
- Git/GitHub: follow `skills/github-workflow/SKILL.md` and `skills/conventional-commits/SKILL.md`.
- Security: follow `skills/security-standards/SKILL.md`.

## Decision-making
- Prefer the user's Stack by default, not whichever framework an agent happens to know best.
- Research and explain a proposed deviation when the preferred technology is unsuitable, incompatible, unmaintained, or materially harmful.
- Do not silently substitute a dependency or architecture.
- Make low-risk decisions independently. Escalate only material product/business decisions, irreversible changes, unclear requirements that cannot be safely inferred, or approval-gated actions.
- When an instruction is ambiguous but a safe conventional interpretation exists, state the assumption briefly and proceed.

## Quality is part of the deliverable
A working implementation is not automatically a good implementation. Evaluate correctness, completeness, usability, visual quality, accessibility, maintainability, security, and operational readiness according to the task.

Every non-trivial delivery must have:
- Explicit acceptance criteria.
- Relevant automated checks.
- Independent or adversarial self-review.
- Evidence for claims of completion.
- Updated documentation where appropriate.

## Future domains
New development domains must be added as separate skills with their own Stack, initialization workflow, architecture, testing, and definition of done. Keep cross-domain preferences here; do not turn this file into a giant framework-specific manual.
