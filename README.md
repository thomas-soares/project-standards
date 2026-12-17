# Project Standards

Reusable engineering guidance and agent skills for consistent software development across repositories.

## Contents

- `AGENTS.md` contains cross-project standards and explains how to apply the material here.
- `skills/` contains reusable skill guides for frontend architecture, UI practices, testing, TypeScript, and other development workflows.

Treat the guidance as a starting point and apply stack-specific skills only when relevant to the repository.

For JavaScript and TypeScript projects, use pnpm exclusively without pinning a specific version. Add the standard `preinstall` guard `npx only-allow pnpm` to reject npm and Yarn installs. This is configuration only; never invoke `npx` manually.

Use the shared skills as the source of truth instead of copying them into project-local agent folders. Keep local files when a tool requires or generates them, or when they contain project-specific guidance.

## Apply relevant standards proactively

For each task, inspect the repository's instructions and available skills, then apply standards that match the work. Do not wait for the user to name a relevant rule or skill. Check that a pattern fits the project's stack, dependencies, architecture, and requested outcome; use it when viable, or explain the concrete incompatibility and follow the closest suitable project convention. Make routine implementation choices from documented standards without asking the user to repeat them. Ask only when a missing choice would materially change the result and cannot be inferred from project context.

For forms in React projects, inspect existing patterns and dependencies. Prefer React Hook Form together with the project's validation standard (such as Zod) when compatible with the form and project.

When adding the first real file to a directory tracked only by `.gitkeep`, remove that placeholder in the same change. Keep `.gitkeep` only in intentionally empty directories that need to exist in version control.
