# Reusable Development Standards

This folder gathers standards and skills intended to be reused when starting other repositories. Review and adapt them to each project's chosen stack; project-specific instructions remain in that repository's own `AGENTS.md`.

## General Rules

- Write source code, identifiers (including variable, function, and type names), and technical comments in English. User-facing text such as labels and messages may use the language selected for the product.
- Name frontend routes, URL path segments, and dynamic route parameters in English, regardless of the language used for user-facing text.
- Maintain at least 80% test coverage for new or changed production code. Treat existing project-wide coverage as a baseline to improve progressively; do not let legacy gaps block unrelated changes or weaken tests to meet the number.
- Do not mention development phases, stages, challenges, or similar planning terms in commits, README files, or other repository content unless the user explicitly requests it.
- Do not create commits unless explicitly requested. Do not push unless explicitly requested and permitted by the target repository's instructions.
- When adding the first real file to a directory tracked only by `.gitkeep`, remove that placeholder in the same change. Keep `.gitkeep` only in intentionally empty directories that need to exist in version control.
- For frontend and web projects, prefer Vercel as the default hosting platform when compatible with the project and no alternative is requested. This preference does not authorize linking a repository, creating a Vercel project, or deploying; do those only when the user explicitly asks to publish or deploy. For every Git-hosted project deployed to Vercel, connect and verify the Git provider integration so pushes to the production branch create production deployments and pushes to other branches create preview deployments. This is part of the deployment setup and does not require a separate request. A deployment request does not authorize the agent to commit or push code. If provider permissions are missing, ask the user only to grant the required app access.
- Use pnpm exclusively for JavaScript and TypeScript package management, scripts, scaffolding, and local CLI tools. Do not pin a specific pnpm version. Add the standard `preinstall` guard `npx only-allow pnpm` to each JavaScript and TypeScript project. That `npx` invocation belongs only in the automatic guard; never run `npx` manually.

## Reusable Skills

Stack-specific and reusable development skills are collected in categorized subfolders under `skills/`. Select the skills relevant to the current project rather than applying every stack's conventions at once. Keep backend guidance under `skills/backend/`, with separate areas for NestJS, Python, .NET, and framework-agnostic backend practices as those skills are added.

Use shared skills and guidance as the source of truth. Do not copy general standards or skills into repository-local agent folders when the shared version is available; reference the shared material instead. Keep local files when a project tool explicitly requires or generates them, or when they contain genuinely project-specific guidance.

## Standards to Refine

`notes-for-standard-refinement.md` records topics that are still open for discussion. Treat those items as proposals, not active rules, until they are explicitly decided.
