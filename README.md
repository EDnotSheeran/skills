# 🚀 Personal Development System

<p align="center">
  <img src="assets/skills-readme-hero.png" alt="Personal Development System — reusable AI agents and skills" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/EDnotSheeran/skills">
    <img src="https://img.shields.io/badge/GitHub-EDnotSheeran%2Fskills-181717?style=for-the-badge&logo=github" alt="GitHub Repository" />
  </a>
  <img src="https://img.shields.io/badge/Personal_Standards-Opinionated-7c3aed?style=for-the-badge" alt="Personal standards" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <strong>A personal engineering system for AI-assisted software development.</strong>
  <br />
  Reusable agents and skills that encode the Stack, workflows, engineering judgment, and quality bar I prefer.
</p>

---

## Identity

This repository is intentionally **personal and opinionated**. It is designed to make AI agents work the way I prefer—not to provide a neutral catalogue of every possible engineering approach.

The documented personal Stack and workflows are the defaults for new work. Existing projects must be inspected before migration, and higher-priority platform, security, and explicit project constraints always apply.

The central principle is **autonomous execution with evidence-backed completion**: agents should plan, implement, test, critique, correct, and deliver without requiring repeated user prompts for routine engineering decisions.

## Architecture

- **Agents** define reusable roles and responsibilities.
- **Skills** provide domain knowledge, personal standards, workflows, and quality gates.
- **The Orchestrator** owns the end-to-end outcome and final quality, whether or not specialist-agent invocation is supported by the runtime.

A repository agent definition does not guarantee that a particular AI environment can invoke subagents. Agents must verify runtime capabilities and never pretend delegation occurred.

## 🤖 Agents

| Agent | Responsibility |
|---|---|
| [orchestrator](agents/orchestrator/) | Primary agent; plans, executes, coordinates, validates, and owns delivery. |
| [software-architect](agents/software-architect/) | Architecture, domain boundaries, data models, and technical decisions. |
| [ui-designer](agents/ui-designer/) | Visual direction, interface composition, interaction design, and visual critique. |
| [qa-engineer](agents/qa-engineer/) | Acceptance testing, regressions, responsive behavior, and validation evidence. |
| [code-reviewer](agents/code-reviewer/) | Independent review of correctness, security, maintainability, and regression risk. |
| [github-manager](agents/github-manager/) | Git, commits, branches, pull requests, issues, releases, and workflows. |
| [security-reviewer](agents/security-reviewer/) | Threat modeling, dependency and supply-chain assessment, vulnerability review, and security remediation. |

## 🎯 Skills

### Core
- [orchestrator](skills/orchestrator/) — two-phase planning and implementation, mandatory Git bootstrap and milestone commits, current-branch-preserving Git strategy, fixed project records (`docs/project/`), evidence-based task lifecycle, product quality gates, adaptive execution efficiency, structured thinking, high-density communication, adaptive reasoning depth, milestone-based progress reporting, evidence-driven tooling recovery, original README hero imagery, independent review, autonomous execution, and evidence-backed completion.
- [development-standards](skills/development-standards/) — personal engineering preferences shared across development domains.

### GitHub and version control
- [github-workflow](skills/github-workflow/) — Git and GitHub operations, task lifecycle, PRs, workflows, and releases.
- [conventional-commits](skills/conventional-commits/) — commit format, atomic commits, and commit execution.

### Web development
- [web-development](skills/web-development/) — mandatory personal Next.js and full-stack web workflow, including requirement-based infrastructure selection, bounded tooling recovery, a canonical application folder structure (`nextjs-project-structure.md`), Biome, Storybook, custom README hero imagery, live browser preview, and milestone-based Conventional Commits.
- [web-design-guidelines](skills/web-design-guidelines/) — design-first interface quality, original SVGs and visual assets, mandatory project-specific README hero imagery, 20 practical UX and Gestalt principles, responsive behavior, accessibility, and browser-based visual validation.

### Mobile development
- [mobile-development](skills/mobile-development/) — Expo and React Native project setup, architecture, and validation.

### Security
- [security-standards](skills/security-standards/) — secure development, supply-chain, prompt-injection, permissions, and audit controls.

New domains should be added as focused skills with their own Stack, bootstrap procedure, architecture, testing strategy, and definition of done. Keep the core standards cross-domain.

## Personal Stack

### Web
- Next.js (App Router) + TypeScript
- shadcn/ui + Tailwind CSS
- Biome (linting and formatting; no ESLint or Prettier)
- Storybook
- Zod
- Prisma
- Playwright + jsdom
- Better Auth

New Next.js projects must use the official `create-next-app` CLI. Initialize shadcn/ui and add only the components required by the product; bulk catalogue installation is not the default and requires a concrete project-wide justification.

### Mobile
- Expo
- React Native
- TypeScript
- Expo Router by default for new projects, subject to current official compatibility guidance.

## Autonomy and quality

For non-trivial work, the Orchestrator applies a closed execution loop:

**Understand → Inspect → Plan → Execute → Self-review → Independent review → Correct → Integrate → Validate → Deliver**

A task is not complete merely because code was written, a command was attempted, or a build succeeded. Required acceptance criteria and validation evidence must be satisfied. If a tool or environment is unavailable, agents must use safe alternatives where possible and report the exact limitation.

Maximum autonomy means independently handling routine research, implementation, dependency setup, testing, and corrections. It does not bypass security policies or approval gates for destructive, irreversible, production-impacting, or externally consequential actions.

## 📦 Installation

This repository is compatible with the official [Skills CLI](https://github.com/vercel-labs/skills).

### List available skills
```bash
npx skills add EDnotSheeran/skills --list
```

### Install all skills
```bash
npx skills add EDnotSheeran/skills --all
```

### Install one skill
Replace `<skill-name>` with the desired folder name:
```bash
npx skills add EDnotSheeran/skills --skill <skill-name>
```

### Global installation
```bash
npx skills add EDnotSheeran/skills --all -g
```

Agent files are available in `agents/` and may need to be installed or configured separately according to the target agent runtime.

## Experimental model templates

- [Qwen4 llama.cpp chat template](templates/qwen4/) — experimental Unsloth Studio/llama.cpp candidate. Validate against the exact GGUF and runtime before use; it is not a verified default.

## Compatibility

Skills follow the [Agent Skills specification](https://agentskills.io/) and are intended for compatible AI coding agents. Runtime capabilities vary; consult the target agent's documentation for agent discovery, subagent invocation, browser access, and tool permissions.

## Contributing

Changes should preserve the personal identity of this system. Proposals that introduce alternate defaults should explain why they are needed and how they interact with my preferences.

## License

MIT — see [LICENSE](LICENSE).

Created and maintained by [EDnotSheeran](https://github.com/EDnotSheeran).
