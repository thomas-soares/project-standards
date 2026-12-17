---
name: git-commit-workflow
description: >-
  Create atomic Conventional Commits in English with scope in parentheses while
  excluding non-README markdown files and never pushing. Use ONLY when the user
  explicitly asks to create git commits.
---

# Git Commit Workflow

## Hard Guardrails

1. **Explicit request only:** Never create a commit unless the user explicitly asks to commit.
2. **Never push:** Never run `git push`. The user reviews all commits locally first.
3. **Exclude `.md` files (except `README.md`):**
   - Never stage or commit `.md` files other than `README.md` (including skills, rules, plans, or notes under `.agents/` or anywhere else).
   - Never add ignored `.md` files or `.agents/` to `.gitignore`.

## Procedure

1. **Inspect working tree and recent history:**
   - Run `git status` to see all modified and untracked files.
   - Run `git log -n 10 --oneline` to inspect the last 10 commits and match the repository's existing types, scopes, and style.
2. **Plan atomic commits:**
   - Group changes by a single logical concern (one feature, fix, config, or refactor per commit).
   - Exclude all `.md` files other than `README.md` from every staging plan.
3. **Stage and verify before each commit:**
   - Stage only the files belonging to the current atomic commit (`git add <file1> <file2> ...`, never `git add -A` or `git add .` when `.md` files are present).
   - Run `git diff --cached --name-only` and confirm no unwanted `.md` files (other than `README.md`) or `.gitignore` changes are staged.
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
   - Run `git status` and `git log -n 5 --oneline` to confirm clean atomic commits and verify no push was performed.
