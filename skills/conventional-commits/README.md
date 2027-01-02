# conventional-commits

Enforce Conventional Commits standards in AI-assisted development workflows.

## Overview

This skill guides AI agents through generating and creating structured, meaningful commit messages following the [Conventional Commits specification](https://www.conventionalcommits.org/). It ensures consistency, clarity, and traceability across Git history while supporting atomic commits and optional PR references.

## Key Features

- **Two operating modes**: message generation (inspect + propose) and commit execution (inspect + split + validate + create)
- **Standard format enforcement**: `<type>[optional scope][!]: <description> [optional pull request reference]`
- **Type taxonomy**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, and more
- **Atomic commit guidance**: split large changes into focused, logically grouped commits
- **English-first messages**: ensures consistent language across repositories
- **Safety boundaries**: never push or publish without explicit user request

## Usage

Load this skill when developers ask for commit messages, prepare commits, or request git operations. The skill adapts to the request: if only a message is needed, it proposes without staging; if commits are requested, it creates them automatically (after inspecting changes).

## Structure

- `SKILL.md`: full operational instructions and rules