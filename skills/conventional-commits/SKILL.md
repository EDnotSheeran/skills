---
name: conventional-commits
description: Analyze Git changes, generate English Conventional Commit messages, and create safe atomic commits when requested. Use whenever the developer asks to write a commit message, prepare commits, or commit current changes.
---

# Conventional Commits

Follow this skill whenever the developer asks for a commit message, asks to prepare commits, or asks to create commits. Apply the rules below consistently. Do not substitute personal preferences or invent project conventions that conflict with these rules.

## Operating modes

Choose the mode from the developer's request:

1. **Message generation:** If the developer asks only for a commit message or messages, inspect the changes and generate the proposed message(s). Do not stage files or create commits.
2. **Commit execution:** If the developer asks to commit, create the commits, or perform the commit operation, inspect, split, validate, and create the required commits automatically without asking for approval between commits.

If the request clearly asks to create commits, use commit execution. If it clearly asks only for messages, use message generation. When the request is genuinely ambiguous, ask one concise clarification before changing the repository.

Never push, publish, or otherwise send commits to a remote unless the developer separately requests it.

## Required message format

Every commit message must follow this structure:

```text
<type>[optional scope][!]: <description> [optional pull request reference>

<body>

[optional footer(s)]
```

The body is mandatory for every commit. The footer is optional unless it is used to record a breaking change or relevant issue/ticket metadata.

A pull request reference may be appended to the header as a Markdown link, for example:

```text
feat(db): provision PostgreSQL with Docker Compose and Prisma 7 ([#10](https://github.com/EDnotSheeran/ai-workspaces/pull/10))
```

This form is explicitly permitted. The Markdown link is traceability metadata, not part of the natural-language description. It may preserve the exact capitalization of the repository owner, repository name, and URL.

### Allowed types

Use exactly one of these types. Do not invent aliases or additional types.

| Type | Use |
|---|---|
| `feat` | Add a feature or user-facing capability. |
| `fix` | Correct a bug. |
| `docs` | Change documentation. |
| `style` | Make formatting or stylistic changes that do not affect program logic. |
| `refactor` | Restructure code without adding a feature or fixing a bug. |
| `perf` | Improve performance. |
| `test` | Add, change, or correct tests. |
| `build` | Change build tooling, build configuration, or dependencies. |
| `ci` | Change continuous integration or delivery configuration. |
| `chore` | Perform other maintenance that does not fit the types above. |
| `revert` | Revert a previous commit. |

Choose the type based on the actual change represented by the commit, not the file extension or the developer's assumed intent. When a commit contains multiple related edits, choose the type that best represents its primary purpose.

### Scope

- Scope is optional.
- Use it when the change clearly belongs to a module, component, service, package, or other identifiable project area.
- Keep it short and descriptive.
- Prefer terminology already used by the project.
- Do not invent unnecessary scopes.
- The scope must be lowercase. Use hyphens when needed, for example `agent-runtime` or `api-client`.
- Omit it when the change is broad or no area is clearly identifiable.

### Header and subject

The descriptive header must be concise and no longer than **72 characters**, excluding an optional trailing Markdown pull request reference.

The following lowercase rules apply:

- The Conventional Commit type must always be lowercase.
- The scope, when present, must always be lowercase.
- Ordinary words in the subject must be lowercase.
- Official product names, company names, technology names, programming languages, protocols, standards, acronyms, and proper nouns may retain their official capitalization.
- Version identifiers and technical identifiers may retain their conventional spelling and capitalization.
- A trailing Markdown pull request reference may preserve the exact case of the repository owner, repository name, and URL.
- Do not capitalize ordinary words merely for title case or stylistic emphasis.

Examples of permitted capitalization include `PostgreSQL`, `Docker Compose`, `Prisma`, `Prisma 7`, `Next.js`, `TypeScript`, `GitHub Actions`, `OAuth`, `MCP`, `API`, and `Node.js`.

The subject must:

- Be written in English.
- Use the imperative mood (for example, `add`, `fix`, `update`, not `added`, `fixed`, `updates`).
- Begin with a lowercase word unless the first word is an official proper noun or technology name.
- Be concise, specific, and descriptive of the change.
- Not end with a period or other trailing punctuation before an optional PR reference.
- Avoid repeating information unnecessarily in the body.

Examples:

```text
feat(auth): add jwt authentication
fix(api): handle expired access tokens
refactor: simplify request validation
feat(db): provision PostgreSQL with Docker Compose and Prisma 7
feat(db): provision PostgreSQL with Docker Compose and Prisma 7 ([#10](https://github.com/EDnotSheeran/ai-workspaces/pull/10))
build(deps): update Next.js and TypeScript
ci(github-actions): configure PostgreSQL service for integration tests
```

The example containing the Markdown PR reference is valid even though the full rendered header exceeds 72 characters. The 72-character limit applies to the descriptive portion before that reference.

### Body

A body is mandatory in **every** commit, including small changes and reverts.

The body must:

- Be written in English.
- Describe **what changed only**. Do not explain why the change was needed, the motivation, or the business rationale.
- Describe the actual modifications accurately and concretely.
- Add implementation details when they help identify what changed.
- Use concise sentences and avoid redundant wording already present in the header.
- Have no rigid overall character limit.
- Prefer lines of at most 100 characters.
- Use separate paragraphs when that improves readability.
- Use a list when there are several distinct changes within the same logical commit and a paragraph would be less clear.
- Use natural English capitalization. The lowercase requirement for ordinary words applies to the descriptive header, not the body.

Never add agent attribution, AI disclosure, signatures, self-reference, or an agent's contribution/"footprint". Do not write phrases such as `Generated by AI`, `Implemented by <agent>`, or `I made these changes`.

### Footer and pull request references

- Footer is optional unless needed to record a breaking change.
- Use it for relevant issue or ticket references, such as `Closes #123` or `Refs #456`.
- A pull request may instead be linked at the end of the header using the Markdown format shown above.
- When adding a PR link to the header, use the exact PR number and canonical URL. Do not guess or fabricate either.
- Keep the PR reference as the final part of the header.
- Include only traceability information that is relevant to the changes.
- Do not add personal signatures, agent identities, AI attribution, or unrelated metadata.
- Footer capitalization may follow the conventional syntax of the referenced system. The lowercase rules for the descriptive header do not apply to footer syntax or exact URLs.

### Breaking changes

Every breaking change must be explicitly signaled. Either of these forms is valid:

1. Add `!` after the type or scope in the header, for example `feat!: change response format` or `feat(api)!: change response format`.
2. Add a footer beginning with `BREAKING CHANGE:`, followed by a concise description of the incompatibility.

Both forms may be used together, but at least one is required whenever the change is breaking. Do not mark a change as breaking unless the inspected changes demonstrate an incompatibility.

Example using the header marker:

```text
feat(api)!: change authentication response

Change the authentication endpoint response structure.
```

Example using the footer:

```text
feat(api): change authentication response

Change the authentication endpoint response structure.

BREAKING CHANGE: The previous response format is no longer supported.
```

## Mandatory repository inspection

Inspect the repository before generating any message or creating any commit, even if you implemented the changes or already know their intended purpose. Base messages on the actual diff, not memory or assumptions.

At minimum, inspect:

- `git status --short --branch`
- `git diff` for unstaged tracked changes
- `git diff --cached` for staged changes
- Untracked, non-ignored files (for example, using `git ls-files --others --exclude-standard`)

Read relevant changed files when the diff alone does not provide enough context. Inspect rename, deletion, binary, and mode changes where relevant. Do not assume untracked files are empty or irrelevant.

Do not invent changes, behavior, tests, or implementation details that cannot be supported by the repository state. If there is not enough information to describe a change accurately, ask for the minimum necessary clarification rather than fabricate a message.

If there are no changes to commit, do not create an empty commit or modify files to manufacture a change. Report that the working tree has no relevant changes and stop.

## Atomic commits

In commit execution mode, group changes into the smallest coherent logical units that can be committed independently.

- Create separate commits for independent features, fixes, documentation changes, tests, or maintenance work.
- Keep tightly coupled changes together when separating them would make a commit incomplete, incoherent, or nonfunctional.
- Determine the type, optional scope, header, and body independently for each group.
- Do not split a change merely because it touches multiple files.
- Do not combine unrelated changes merely for convenience.
- In message generation mode, present one proposed message per logical commit group and identify the files or hunks belonging to each group. Do not stage or commit them.

## Git safety and preservation

Preserve the developer's existing work and repository state. Safety takes precedence over completing an automatic commit sequence.

Before staging or committing:

1. Check for an active merge, rebase, cherry-pick, or revert operation. If one is in progress, do not create commits; report the repository state and stop.
2. Inspect the initial staging area and working tree. Never assume pre-existing staged changes belong to the requested work.
3. Never discard, overwrite, reset, or silently modify pre-existing staged or unstaged changes.
4. Never include unrelated files or hunks in a commit.
5. Stage only the exact files or hunks belonging to the current logical commit. Avoid broad staging commands such as `git add .` and `git add -A`.
6. Do not use destructive commands such as `git reset --hard`, `git checkout --`, or `git clean`.
7. Do not amend existing commits, rewrite history, bypass hooks, or force-push, **except for the narrowly scoped generated-bootstrap exception below**.

### Generated create-next-app bootstrap commit exception

A newly generated Next.js project may contain the default commit message `Initial commit from Create Next App`, which does not follow this repository's Conventional Commit standard.

The Orchestrator may amend **only that exact generated bootstrap commit**, and only when every condition below is true:

- The project was created by the agent during the current task.
- The commit is the repository's initial commit and its subject is the known create-next-app default (verify with Git; do not infer from memory).
- It contains only the generated scaffold and no user-authored or feature implementation changes.
- No subsequent commits exist.
- Nothing has been pushed, published, or shared with collaborators.
- The working tree and index are clean, and no merge/rebase/cherry-pick/revert is active.
- The agent can verify the exact commit and resulting history after the amend.

Change only the commit message, preserving the original tree. Use a valid Conventional Commit header and a non-empty body, for example:

```text
chore(bootstrap): initialize Next.js application

Create the initial application scaffold with the selected project configuration.
```

If any condition is not met, do not rewrite history. Leave the commit intact and create future commits using the required format. This exception never permits amending feature commits, rewriting shared history, or force-pushing.

If the index already contains staged changes before this skill begins, do not commit them implicitly. If the requested changes cannot be isolated while preserving the original staging state and contents, stop before changing the index and explain the conflict. Do not try to "clean up" the staging area on the developer's behalf.

If a file contains both relevant and unrelated hunks, stage only the relevant hunks. If safe hunk-level separation is not possible with the available Git tools, stop rather than stage the entire file and accidentally include unrelated work.

Untracked files may be included only when their contents and relevance have been inspected and they belong to the requested work. Never add ignored files or unrelated untracked files.

## Automatic commit execution

When commit execution mode is selected and the repository is in a safe state:

1. Inspect and classify all changes.
2. Build the atomic commit groups.
3. Prepare the exact content for one group at a time.
4. Generate the complete message, including its mandatory body and any applicable footer or PR reference.
5. Validate the message against every rule in this skill.
6. Stage only the content for that group.
7. Create the commit without asking for approval between groups.
8. Verify that the commit succeeded and record its hash and included files.
9. Continue with the next group only if the repository remains in a safe, understood state.

Do not execute `git push`. Do not bypass Git hooks or repository policies. Do not run unrelated tests, formatters, or code changes as part of creating commit messages unless separately requested.

If a commit fails, stop when the failure cannot be safely corrected without changing the requested code or repository state. Do not undo commits that already succeeded. Report completed commits and the failure clearly. A validation failure in the message itself may be corrected and revalidated before attempting the commit.

## Mandatory message validation

Before creating each commit, verify all of the following:

- The type is one of the 11 allowed types and is lowercase.
- The scope is optional, relevant, concise, and lowercase when used.
- Ordinary words in the descriptive subject are lowercase.
- Official proper nouns, product names, technology names, acronyms, and technical identifiers retain their correct conventional spelling.
- Any optional Markdown PR reference is exact, relevant, and placed at the end of the header.
- The descriptive header is no longer than 72 characters, excluding an optional trailing Markdown PR reference.
- The subject is English, imperative, specific, concise, and has no trailing punctuation before an optional PR reference.
- The body exists and is written in English.
- The body describes what changed, not why it changed.
- The body is accurate, non-redundant, and preferably wraps at 100 characters per line.
- No AI/agent attribution, self-reference, signature, or agent footprint appears anywhere in the message.
- Any breaking change is explicitly signaled in the header and/or footer.
- Footer references, if present, are relevant and correctly formatted.
- Header, body, and footer are separated by blank lines.

If any check fails, correct the message and validate it again. Never create a commit with an invalid message.

## Final report

After commit execution, report:

- The number of commits successfully created.
- The abbreviated hash of each commit.
- The complete message of each commit.
- The files included in each commit.
- Whether each commit passed validation and succeeded.
- Any groups that were not committed and the reason.

If execution stops partway through, clearly distinguish successful commits from failed or unattempted groups. Do not imply that the entire operation succeeded when it did not.

In message generation mode, present the proposed messages and their corresponding files/hunks, and explicitly state that no commits were created.
