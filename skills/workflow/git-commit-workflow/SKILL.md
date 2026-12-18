---
name: git-commit-workflow
description: >-
  Create atomic Conventional Commits in English with scope in parentheses,
  allowing README.md, AGENTS.md, and SKILL.md while excluding other Markdown by
  default. Use only when the user explicitly asks to create git commits.
---

# Git Commit Workflow

## Hard Guardrails

1. **Explicit request only:** Never create a commit unless the user explicitly asks to commit.
2. **Repository target:** When the user asks for a commit without naming a repository, target the repository associated with the current session. Use another repository only when the user explicitly names it.
3. **Push only by request:** Never run `git push` unless the user explicitly asks and the repository instructions permit it.
4. **Markdown files eligible for commits:**
   - `README.md`, `AGENTS.md`, and `SKILL.md` may be staged and committed when they are part of the requested change.
   - Keep other `.md` files (including plans and notes) out of commits unless the user explicitly requests them.
   - Never add `.agents/` to `.gitignore`.

## Procedure

1. **Inspect working tree and recent history:**
   - Run `git status` to see all modified and untracked files.
   - Run `git log -n 10 --oneline` to inspect the last 10 commits and match the repository's existing types, scopes, and style.
2. **Plan atomic commits:**
   - Group changes by a single logical concern (one feature, fix, config, or refactor per commit).
   - By default, Markdown files staged for commits are limited to `README.md`, `AGENTS.md`, and `SKILL.md`; include other Markdown only when explicitly requested.
3. **Stage and verify before each commit:**
   - Stage only the files belonging to the current atomic commit (`git add <file1> <file2> ...`, never `git add -A` or `git add .` when `.md` files are present).
   - Run `git diff --cached --name-only` and confirm only intended files are staged; Markdown staged by default must be limited to `README.md`, `AGENTS.md`, and `SKILL.md`.
4. **Commit message format:**
   - Write the message in **English**.
   - Follow **Conventional Commits** with mandatory scope in parentheses:
     `<type>(<scope>): <imperative summary>`
   - Common types: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`, `style`, `build`, `ci`.
   - Examples:
     - `chore(setup): initialize nextjs app with tailwind and eslint`
     - `feat(ui): add button component with storybook stories`
     - `test(ui): add vitest coverage for button component`
5. **Post-commit check:**
   - Run `git status` and `git log -n 5 --oneline` to confirm the atomic commit and repository state. Push only when explicitly requested and allowed by repository instructions.
