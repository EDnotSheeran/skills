# next-project-bootstrap

A reusable agent skill for capturing the exact process used to start a Next.js project. The skill records each command, user input, and result in order, so another agent can recreate the same project.

## Install

Copy the `next-project-bootstrap` directory into the skill directory supported by your agent environment. For agents using the common project convention:

```text
.agents/skills/next-project-bootstrap/
```

Check your agent/tooling documentation for the exact skill discovery path and whether it supports `SKILL.md` frontmatter.

## Use

Ask your agent to use the `next-project-bootstrap` skill when starting, bootstrapping, or recreating a Next.js project.

## What this skill captures

- The ordered command sequence used to start the project.
- Each command, user input, and result.
