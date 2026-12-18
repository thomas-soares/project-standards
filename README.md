# Project Standards

Reusable engineering guidance and agent skills for consistent software development across repositories.

## Contents

- `AGENTS.md` contains cross-project standards and explains how to apply the material here.
- `skills/` contains reusable guidance for development workflows.

## Skills

- `async-ui-states`: Define loading, error, empty, success, and mutation feedback states for async views.
- `component-docs`: Find existing Storybook components, props, and usage before building or reusing UI.
- `deploy-with-vercel`: Deploy frontend and web projects, and connect Git pushes to automatic Vercel deployments.
- `form-rhf-zod`: Build accessible, typed forms with React Hook Form and Zod.
- `high-conversion-landing-pages`: Plan and build conversion-focused lead-generation pages with SEO/AEO/GEO and measurement.
- `frontend-architecture`: Organize Next.js features, routes, and UI boundaries.
- `git-commit-workflow`: Create atomic, scoped Conventional Commits when requested.
- `nextjs-project-bootstrap`: Scaffold Next.js projects with the shared stack and setup conventions.
- `pnpm-standard`: Use pnpm exclusively for JavaScript and TypeScript tooling.
- `shared-skill-workflow`: Keep reusable skills in this repo and synchronized with the global Codex copy.
- `state-and-data-fetching`: Separate server data in TanStack Query from UI state in Zustand.
- `storybook-setup`: Configure an existing Storybook project and its component stories.
- `storybook-upgrade`: Upgrade Storybook projects between supported major versions.
- `test-stories`: Run Storybook story tests, including accessibility checks.
- `testing-coverage-standard`: Write behavior-focused tests and maintain useful coverage.
- `typescript-conventions`: Apply strict TypeScript, naming, import, and readability conventions.
- `ui-a11y-mobile-first`: Build accessible, mobile-first interfaces with consistent Tailwind sizing.
- `ui-component-pattern`: Create reusable custom Tailwind components with colocated stories and tests.
- `ui-review`: Review changed or selected components in a rendered Storybook view.
- `write-stories`: Write Storybook stories with appropriate states, interactions, and mocks.

Treat the guidance as a starting point and apply stack-specific skills only when relevant to the repository.

For JavaScript and TypeScript projects, use pnpm exclusively without pinning a specific version. Add the standard `preinstall` guard `npx only-allow pnpm` to reject npm and Yarn installs. This is configuration only; never invoke `npx` manually.

Use the shared skills as the source of truth instead of copying them into project-local agent folders. Keep local files when a tool requires or generates them, or when they contain project-specific guidance.

## Apply relevant standards proactively

For each task, inspect the repository's instructions and available skills, then apply standards that match the work. Do not wait for the user to name a relevant rule or skill. Check that a pattern fits the project's stack, dependencies, architecture, and requested outcome; use it when viable, or explain the concrete incompatibility and follow the closest suitable project convention. Make routine implementation choices from documented standards without asking the user to repeat them. Ask only when a missing choice would materially change the result and cannot be inferred from project context.

For forms in React projects, inspect existing patterns and dependencies. Prefer React Hook Form together with the project's validation standard (such as Zod) when compatible with the form and project.

When adding the first real file to a directory tracked only by `.gitkeep`, remove that placeholder in the same change. Keep `.gitkeep` only in intentionally empty directories that need to exist in version control.

For frontend and web projects, prefer Vercel as the default hosting platform when compatible with the project and no alternative is requested. This preference does not authorize linking a repository, creating a Vercel project, or deploying; do those only when the user explicitly asks to publish or deploy. For every Git-hosted project deployed to Vercel, connect and verify the Git provider integration so pushes to the production branch create production deployments and pushes to other branches create preview deployments. This is part of the deployment setup and does not require a separate request. A deployment request does not authorize the agent to commit or push code. If provider permissions are missing, ask the user only to grant the required app access.
