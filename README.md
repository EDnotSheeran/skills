# 🚀 Skills

<p align="center">
  <img src="assets/skills-readme-hero.png" alt="Skills — Reusable AI Agent Skills for Software Engineering" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/EDnotSheeran/skills">
    <img src="https://img.shields.io/badge/GitHub-EDnotSheeran%2Fskills-181717?style=for-the-badge&logo=github" alt="GitHub Repository" />
  </a>
  <img src="https://img.shields.io/badge/Agent_Skills-Compatible-6366f1?style=for-the-badge" alt="Agent Skills Compatible" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <strong>Reusable AI agent skills for better software engineering.</strong>
  <br />
  A curated collection of specialized skills designed to improve development workflows, enforce engineering standards, and help AI coding agents work more effectively.
</p>

---

## ✨ About

**Skills** is a collection of reusable instructions that extend the capabilities of AI coding agents.

Each skill focuses on a specific area of software engineering, providing structured guidelines, workflows, and best practices that can be reused across different projects.

The goal is simple: make AI-assisted development more consistent, reliable, and productive.

## 🎯 Available Skills

<table>
  <tr>
    <td width="50%">
      <h3>🔖 conventional-commits</h3>
      Defines and enforces Conventional Commits standards, ensuring consistent, meaningful, and structured commit messages.
      <br /><br />
      <a href="skills/conventional-commits/"><strong>Explore Skill →</strong></a>
    </td>
    <td width="50%">
      <h3>🐙 github-workflow</h3>
      Establishes guidelines for Git and GitHub workflows, helping AI agents follow consistent and reliable development practices.
      <br /><br />
      <a href="skills/github-workflow/"><strong>Explore Skill →</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>👮 security-standards</h3>
      Apply security, supply-chain, prompt-injection, permission,
      and audit controls during software development and computer-assisted
      work.
      <br /><br />
      <a href="skills/security-standards/"><strong>Explore Skill →</strong></a>
    </td>
    <td width="50%">
      <h3>🛠️ project-bootstrapper</h3>
      Initializes new or existing projects for AI-assisted development: discovery, interview, product research and planning, agent and skill design, governance, scaffolding, validation, and handoff to the project Orchestrator.
      <br /><br />
      <a href="skills/project-bootstrapper/"><strong>Explore Skill →</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🚀 next-project-bootstrap</h3>
      Bootstrap a Next.js project from scratch by running the recorded command sequence and documenting each step, command, and result.
      <br /><br />
      <a href="skills/next-project-bootstrap/"><strong>Explore Skill →</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🧠 mega-brain</h3>
      Primary conversational agent and core operational intelligence for an AI agent. Defines how to reason, decide, plan, execute, delegate, validate, manage uncertainty, and maintain continuity across tasks. Includes a paired Agent entry point at <code>agents/mega-brain/AGENT.md</code>.
      <br /><br />
      <a href="skills/mega-brain/"><strong>Explore Skill →</strong></a>
    </td>
  </tr>
</table>

## 📦 Installation

This repository is compatible with the official [Skills CLI](https://github.com/vercel-labs/skills).

### 🔍 List available skills

```bash
npx skills add EDnotSheeran/skills --list
```

### ⚡ Install all skills

```bash
npx skills add EDnotSheeran/skills --all
```

### 🎯 Install a specific skill

Replace `<skill-name>` with the folder name of the skill you want, for example `security-standards`:

```bash
npx skills add EDnotSheeran/skills --skill <skill-name>
```

### 🌎 Global installation

Add the `-g` flag to make skills available across your projects:

```bash
npx skills add EDnotSheeran/skills --all -g
```

## 🤖 Compatibility

These skills follow the [Agent Skills specification](https://agentskills.io/) and are designed to work with compatible AI coding agents.

For installation options and supported agents, check the [Skills CLI documentation](https://github.com/vercel-labs/skills).

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

If you have an idea for a new skill or want to improve an existing one:

1. Open an issue to discuss your idea.
2. Submit a pull request with your proposed changes.
3. Help make AI-assisted software development better.

## 📄 License

This project is distributed under the [MIT License](LICENSE).

## 👨‍💻 Author

Created and maintained by **[EDnotSheeran](https://github.com/EDnotSheeran)**.

---

<p align="center">
  <strong>Built to make AI-assisted development better. 💜</strong>
  <br />
  <sub>Explore. Build. Improve.</sub>
</p>
