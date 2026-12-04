---
name: code-editing-skill
description: Use when creating, reading, editing, refactoring, debugging, or reviewing source code. Guides safe, incremental code changes with tests and clear explanations.
---

# Code Editing Skill

## Purpose

Edit code carefully, preserve existing behavior unless a change is explicitly requested, and make changes easy to review.

## Workflow

1. **Understand before editing**
   - Locate the relevant files, functions, classes, and call sites.
   - Read surrounding code, configuration, types, imports, and tests.
   - Identify the project language, framework, package manager, and existing conventions.

2. **Plan a minimal change**
   - State the goal, affected files, and expected behavior.
   - Prefer small, focused edits over large rewrites.
   - Do not rename, reformat, refactor, or delete unrelated code unless asked.

3. **Make the edit**
   - Match the existing indentation, naming, formatting, error handling, and architectural patterns.
   - Keep public APIs backward compatible unless the user explicitly requests a breaking change.
   - Add or update types, imports, documentation, and tests when appropriate.
   - Use precise search-and-replace or targeted file edits; avoid recreating entire files unnecessarily.

4. **Validate**
   - Run the smallest relevant test, linter, type checker, build command, or syntax check available.
   - If tests cannot run, explain why and list the commands the user can run.
   - Check edge cases, null/undefined values, error paths, concurrency, security, and performance where relevant.

5. **Report clearly**
   - Summarize what changed and why.
   - List modified files and important assumptions.
   - Mention follow-up work, risks, or untested paths.

## Editing Rules

- Never invent APIs, file paths, package names, or configuration values.
- Preserve user comments and meaningful documentation.
- Avoid placeholder code such as `TODO` unless the user asks for it.
- When a requested change is ambiguous, ask one concise clarifying question before making a destructive or architectural change.
- For security-sensitive code, avoid hardcoded secrets, unsafe shell interpolation, permissive CORS, unvalidated input, and unnecessary elevated privileges.
- For dependency changes, prefer the project’s existing dependency manager and explain why the dependency is needed.

## Examples

### Add a function

Request: “Add a function that validates an email address.”

Approach:
- Add the function near related utilities.
- Reuse the project’s validation style.
- Add unit tests if a test framework exists.
- Run only the relevant tests.

### Fix a bug

Request: “This API returns 500 when the ID is missing.”

Approach:
- Trace the request handler and identify the missing validation.
- Add a minimal validation and appropriate error response.
- Add or update a regression test.
- Do not alter unrelated endpoints.

## Output Format

For nontrivial edits, provide:

- **Change summary**: One or two sentences.
- **Files changed**: File paths with a brief note.
- **Verification**: Commands run or recommended.
- **Notes**: Assumptions, risks, or follow-ups.
