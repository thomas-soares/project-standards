---
name: deploy-with-vercel
description: >-
  Use whenever the user asks to deploy or publish a frontend or web application
  to Vercel, or asks to configure a deployed project for automatic deploys on
  Git pushes, including Next.js and React projects.
---
# Deploy with Vercel

Use the Vercel CLI through `pnpm dlx vercel`. The user's saved CLI login should work across repositories and sessions that share the same Windows user environment. Do not use npm, npx, or yarn.

## Workflow

1. Read repository instructions and inspect the framework, Git remote, production branch, and working tree. Do not run tests or builds unless the user asks, except when deployment output requires diagnosing a failed build.
2. Check the saved login with `pnpm dlx vercel whoami`. Never print, read, or expose authentication tokens. If unauthenticated, start `pnpm dlx vercel login`, give the user the device URL and code, and continue after authorization.
3. Reuse the local `.vercel` project link if present. Otherwise run `pnpm dlx vercel link --yes` from the project root. For a new project, prefer the user's `lbsoftware-projects` scope and the repository name.
4. For every Git-hosted project deployed to Vercel, ensure the Git provider integration is connected. Run `pnpm dlx vercel git connect` from the linked project when it is not already connected. Verify success from the CLI result or the project's Vercel Git settings. Vercel's default behavior deploys pushes to the production branch to production and other branch pushes as previews.
5. If connection fails because the Vercel GitHub App cannot access the repository, report the CLI's actual error and ask the user to grant the app access to that repository in GitHub Settings > Applications > Installed GitHub Apps > Vercel > Configure. Wait for the user to grant access, then retry `pnpm dlx vercel git connect`. Do not claim push deployments are enabled until the connection is verified.
6. Deploy the current working tree to production with `pnpm dlx vercel --prod` when the user asks to deploy. A direct CLI deployment is a fallback if the repository has no Git remote or provider integration cannot yet be connected; explain that pushes will not trigger Vercel until the integration succeeds.
7. Wait for the final deployment result and report the production URL, readiness status, access protection, and whether Git push deployments are connected.

## Project and Git handling

- Keep generated credentials and environment files out of Git.
- Inspect uncommitted changes before deployment. If uncommitted code or configuration would change what is published and the user's intent is unclear, ask before uploading it.
- Connecting the Git provider does not authorize the agent to commit or push code. Follow repository commit rules and require an explicit user request before any push performed by the agent.
- If an existing project is linked to another Vercel scope, preserve that link unless the user asks to move it.
- If the saved login is unavailable in the current execution environment, do not claim it is globally shared. Authenticate once through the CLI device flow, then continue.

## Limits

Vercel authentication is stored per user environment. It can be reused across projects and sessions that share that environment, but a different machine, operating-system account, isolated runtime, expired login, missing team or GitHub App access, or required project secrets may need user action. Ask only for the specific authorization or value required.
