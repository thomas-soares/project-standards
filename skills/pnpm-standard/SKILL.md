---
name: pnpm-standard
description: >-
  Enforce pnpm as the exclusive package manager for installing packages,
  running scripts, scaffolding projects, and executing CLI tools. Use whenever
  managing dependencies, running package scripts, initializing JS/TS projects,
  or executing Node tooling.
---

# pnpm Standard

Use `pnpm` exclusively for all Node.js / JavaScript / TypeScript package management and script execution.

## Rules

- **Install dependencies:** `pnpm install` (or `pnpm i`)
- **Add runtime package:** `pnpm add <package>`
- **Add dev package:** `pnpm add -D <package>`
- **Remove package:** `pnpm remove <package>`
- **Run scripts:** `pnpm <script>` or `pnpm run <script>`
- **Execute local binary:** `pnpm exec <binary>`
- **Execute one-off CLI:** `pnpm dlx <package>`
- **Scaffold project:** `pnpm create <template>`

## Prohibited Commands

Do not run `npm install`, `npm i`, `npm run`, `npx`, `yarn`, or `yarn add` unless a specific external tool explicitly fails under `pnpm` and the user approves the exception.

## Lockfile Hygiene

- Keep `pnpm-lock.yaml` as the single lockfile.
- Never generate or commit `package-lock.json` or `yarn.lock`.
