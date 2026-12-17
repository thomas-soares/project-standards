---
name: deploy-with-vercel
description: >-
  Use whenever the user asks to deploy or publish a frontend or web application
  to Vercel, including Next.js and React projects, whether the repository is new
  or already linked.
---
# Deploy with Vercel

Use the Vercel CLI for deployments so the user's existing Vercel login works across repositories and Codex sessions that share the same Windows user environment. Use `pnpm dlx vercel` for CLI commands; do not use npm, npx, or yarn.

## Workflow

1. Read repository instructions and inspect the project root, framework, package manager, and Git status. Do not run tests or builds unless the user asks, except when deployment output requires diagnosing a failed build.
2. Check whether the Vercel CLI can see the saved login with `pnpm dlx vercel whoami`. Never print, read, or expose authentication tokens.
3. If the CLI is not authenticated, start `pnpm dlx vercel login`. Give the user the device authorization URL and code, wait for their authorization, then continue. Do not ask them to configure a connector or manually create a project when the CLI can do it.
4. Reuse the repository's existing `.vercel` project link when present. Otherwise run `pnpm dlx vercel link --yes` from the project root. Prefer the user's existing Vercel scope `lbsoftware-projects` when creating a new project, and use the repository/project name as the project name. If the CLI reports a concrete scope, permission, or naming conflict that prevents linking, explain that exact blocker and ask only for the choice needed to continue.
5. Deploy to production with `pnpm dlx vercel --prod`. This uploads the current local project directly; it does not require a Git push. Do not commit or push as part of deployment unless the user separately requests it.
6. Wait for the CLI's final deployment result. Report the production URL, readiness status, and any access protection. If deployment fails, relay the actual error and offer the next corrective step.

## Project and Git handling

- A first deployment may create a Vercel project and a local `.vercel` link. Keep generated credentials and environment files out of Git.
- Inspect uncommitted changes before deployment. If uncommitted code or configuration would change what is published and the user's intent is unclear, ask before uploading it.
- A failed optional GitHub integration does not block a direct CLI deployment if the project link succeeded. Report that automatic deployments on Git pushes are not configured; set them up only when the user requests that behavior.
- If an existing project is linked to another Vercel scope, preserve that link unless the user asks to move it.
- If the saved login is unavailable in the current execution environment, do not claim it is globally shared. Authenticate once through the CLI device flow, then continue.

## Limits

Vercel authentication is stored per user environment. It can be reused across projects and sessions that share that environment, but a different machine, operating-system account, isolated runtime, expired login, missing team access, or required project secrets may still need user action. Ask only for the specific authorization or value required in that case.
