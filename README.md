# Project Standards

Reusable engineering guidance and agent skills for consistent software development across repositories.

## Contents

- `AGENTS.md` contains cross-project standards and explains how to apply the material here.
- `skills/` contains reusable guidance grouped by area and stack.

## Skills

Skills are grouped by responsibility. Backend guidance is organized by stack so NestJS, Python, and .NET skills can be added without mixing their conventions.

### Backend

- Planned: NestJS, Python, .NET, and framework-agnostic backend guidance.

### Frontend

- `skills/frontend/architecture/frontend-architecture`: Organize Next.js features, routes, and UI boundaries.
- `skills/frontend/forms/form-rhf-zod`: Build accessible, typed forms with React Hook Form and Zod.
- `skills/frontend/nextjs/nextjs-project-bootstrap`: Scaffold Next.js projects with the shared stack and setup conventions.
- `skills/frontend/state/state-and-data-fetching`: Separate server data in TanStack Query from UI state in Zustand.
- `skills/frontend/typescript/typescript-conventions`: Apply strict TypeScript, naming, import, and readability conventions.

### UI and accessibility

- `skills/ui/accessibility/ui-a11y-mobile-first`: Build accessible, mobile-first interfaces with consistent Tailwind sizing.
- `skills/ui/components/ui-component-pattern`: Create reusable custom Tailwind components with colocated stories and tests.
- `skills/ui/review/ui-review`: Review changed or selected components in a rendered Storybook view.

### Testing and quality

- `skills/quality/async-ui-states`: Define loading, error, empty, and mutation feedback states for async views.
- `skills/quality/testing-coverage-standard`: Write behavior-focused tests and maintain clean coverage configuration.

### Storybook

- `skills/storybook/component-docs`: Find existing Storybook components, props, and usage before building or reusing them.
- `skills/storybook/storybook-setup`: Configure an existing Storybook project and its component stories.
- `skills/storybook/storybook-upgrade`: Upgrade Storybook projects between supported major versions.
- `skills/storybook/test-stories`: Run Storybook story tests, including accessibility checks.
- `skills/storybook/write-stories`: Write Storybook stories with appropriate states, interactions, and mocks.

### Product and growth

- `skills/product/high-conversion-landing-pages`: Plan and build conversion-focused lead-generation pages with SEO/AEO/GEO and measurement.

### Tooling and workflow

- `skills/tooling/pnpm-standard`: Use pnpm exclusively for JavaScript and TypeScript tooling.
- `skills/workflow/deploy-with-vercel`: Deploy frontend and web projects, and connect Git pushes to automatic Vercel deployments.
- `skills/workflow/git-commit-workflow`: Create atomic, scoped Conventional Commits when requested.
- `skills/workflow/shared-skill-workflow`: Keep reusable skills in this repo and synchronized with the global Codex copy.

Treat the guidance as a starting point and apply stack-specific skills only when relevant to the repository.

For JavaScript and TypeScript projects, use pnpm exclusively without pinning a specific version. Add the standard `preinstall` guard `npx only-allow pnpm` to reject npm and Yarn installs. This is configuration only; never invoke `npx` manually.

Use the shared skills as the source of truth instead of copying them into project-local agent folders. Keep local files when a tool requires or generates them, or when they contain project-specific guidance.

## Apply relevant standards proactively

For each task, inspect the repository's instructions and available skills, then apply the standards that match the work. Do not wait for the user to name a relevant skill. Check compatibility with the project's stack and make routine implementation choices from established standards.

For forms in React projects, inspect existing patterns and dependencies. Prefer React Hook Form together with the project's validation standard (such as Zod) when compatible.

When adding the first real file to a directory tracked only by `.gitkeep`, remove that placeholder in the same change. Keep `.gitkeep` only in intentionally empty directories that need to exist in version control.

For frontend and web projects, prefer Vercel when compatible and no alternative is requested. Deployment requests do not authorize linking repositories, creating Vercel projects, committing, or pushing unless explicitly requested. For Git-hosted projects deployed to Vercel, verify production and preview Git integrations.
