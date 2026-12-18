---
name: nextjs-project-bootstrap
description: >-
  Bootstrap new Next.js App Router projects using pnpm, React Compiler,
  Tailwind CSS, ESLint, Prettier, Vitest with coverage, React Testing Library,
  Storybook, React Hook Form, Zod, TanStack Query, Zustand, and date-fns. Use
  when initializing a new Next.js repository or setting up base project tooling.
---

# Next.js Project Bootstrap (`pnpm`)

## 0. Confirm Optional Add-ons Before Starting

Before running setup commands on a new project, ask the user which optional add-ons apply:
- **`shadcn/ui`:** Include `shadcn/ui`, or build custom Tailwind components? (If **no**, follow `.agents/skills/ui-component-pattern/SKILL.md`.)
- **PWA:** Include Progressive Web App setup (`manifest.ts` + Service Worker)?
- **Backend / Database:** Include **Supabase** (`@supabase/supabase-js`, `@supabase/ssr`, `supabase` CLI) or another backend stack?

## 1. Create the Base App

Use the official `create-next-app` scaffold for every Next.js project bootstrap. This is mandatory: do not substitute a generic scaffold, omit these options, or recreate the generated app structure manually. Create the app at the repository root (`.`), and use the root directory name as the project name. Normalize that name to a valid package name for `package.json` when needed (for example, lowercase and replace spaces with hyphens). Unless the user explicitly changes a choice, run non-interactively with this exact flag set:

```bash
pnpm create next-app@latest . \
  --ts \
  --eslint \
  --tailwind \
  --src-dir \
  --app \
  --turbopack \
  --import-alias "@/*" \
  --use-pnpm \
  --react-compiler
```

Do not ask the user to reconfirm these project defaults when they are already established in project instructions or handoff documents. Apply the confirmed add-ons and preserve existing repository files as described below.

- **Existing repository files:** If `create-next-app` refuses to scaffold at the root because `.git/`, `AGENTS.md`, `.agents/`, or other existing project instructions are present, use a temporary directory only as a staging area. Merge the generated application files into the repository root without leaving the app nested or overwriting `.git/`, `AGENTS.md`, `.agents/`, or `docs/`. Ensure `package.json` uses the normalized root directory name, then run `pnpm install` from the repository root.

## 2. Install Post-Create Standard Stack

### Runtime Dependencies

```bash
pnpm add clsx tailwind-merge lucide-react react-hook-form @hookform/resolvers zod @tanstack/react-query zustand date-fns
```

### Dev Dependencies (Formatting, Git Hooks, Testing & Coverage)

```bash
pnpm add -D prettier prettier-plugin-tailwindcss eslint-config-prettier husky lint-staged vitest @vitest/coverage-v8 @vitejs/plugin-react jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom vite-tsconfig-paths
```

Initialize Husky after packages are installed:

```bash
pnpm exec husky init
```

Configure `.husky/pre-commit` to run `pnpm exec lint-staged`, and configure `lint-staged` in `package.json` for staged code/style files (`*.{ts,tsx,js,jsx,mjs,cjs}` running ESLint + Prettier, and `*.{json,css}` running Prettier).

### Storybook

```bash
pnpm dlx storybook@latest init --yes
```

Verify Storybook imports the Tailwind CSS entrypoint in `.storybook/preview.ts` (or `.tsx`) and exclude `**/*.stories.*` from Vitest coverage.

### Optional Domain/Infra Add-ons (When Confirmed by the User)

- **`shadcn/ui`:** `pnpm dlx shadcn@latest init` (only when requested; otherwise build custom Tailwind components per `ui-component-pattern`).
- **PWA:** Add `src/app/manifest.ts` and configure `@serwist/next` (or a Service Worker strategy compatible with Next.js App Router).
- **Supabase:** `pnpm add @supabase/supabase-js @supabase/ssr` and `pnpm add -D supabase`.

## 3. Standard Base Files & Scripts

1. **Class merge helper (`src/lib/cn.ts`):**
   ```ts
   import { clsx, type ClassValue } from 'clsx';
   import { twMerge } from 'tailwind-merge';

   export function cn(...inputs: ClassValue[]) {
     return twMerge(clsx(inputs));
   }
   ```
2. **Prettier (`.prettierrc` & `.prettierignore`):**
   - Enable `prettier-plugin-tailwindcss` in `.prettierrc` (`singleQuote: true`, `trailingComma: 'all'`, `semi: true`).
   - Include `eslint-config-prettier` last in `eslint.config.*` so ESLint and Prettier never conflict.
3. **Environment validation (`src/env.ts`):**
   - Validate required public/server environment variables with **Zod** so missing keys fail fast with clear error messages.
4. **Vitest + Coverage (`vitest.config.ts` & `src/test/setup.ts`):**
   - Use `jsdom` environment, `vite-tsconfig-paths`, and `@testing-library/jest-dom/vitest` in `src/test/setup.ts`.
   - Configure coverage (`provider: 'v8'`) aligned with `.agents/skills/testing-coverage-standard/SKILL.md` (include `src/**/*.{ts,tsx}`, exclude `**/*.stories.*`, `**/*.test.*`, `**/*.d.ts`, `**/types/**`, thin route wrappers).
   - Configure Vitest's native per-file coverage thresholds to require at least 80% for both lines and branches on every included production file. Use `coverage.thresholds.perFile` in `vitest.config.ts`; do not create custom scripts, baseline files, or other coverage gates. Exclude only generated code and genuinely thin framework wrappers as described in the coverage standard.
   - When Storybook browser tests are configured as a Vitest project, name the projects (`unit` and `storybook`) and keep unit runs isolated from browser stories. Run Storybook tests through a separate `test:stories` script so `test` and `test:coverage` remain fast and deterministic.
5. **Package manager lock and scripts (`package.json`):**
   - Remove any exact-version `packageManager` field generated by the scaffold; do not pin a pnpm version.
   - Add the standard guard `"preinstall": "npx only-allow pnpm"` to `package.json`. It rejects npm and Yarn installs; this is the sole permitted use of `npx`. Do not run it manually.
   - Define the following scripts (when the matching Vitest projects exist):
   - `typecheck`: `tsc --noEmit`
   - `format`: `prettier --write .`
   - `format:check`: `prettier --check .`
   - `test`: `vitest run --project unit`
   - `test:watch`: `vitest`
   - `test:coverage`: `vitest run --project unit --coverage`
   - `test:stories`: `vitest run --project storybook`
7. **Tracked environment example (`.env.example`):**
   - If `.gitignore` ignores `.env*`, add `!.env.example` so the safe template can be committed while real environment files stay ignored.
8. **Generated output and Storybook verification:**
   - Ignore generated `coverage/**` and `storybook-static/**` in ESLint so running lint after tests or a Storybook build does not lint generated files.
   - Verify the integration with `pnpm test:stories` and `pnpm build-storybook` in addition to the standard checks.
9. **Base folder skeleton:**
   - Ensure `src/app/`, `src/components/ui/`, `src/features/`, `src/lib/`, and `src/stores/` exist per `frontend-architecture`.

## 4. Verification Before Finishing Bootstrap

Run and confirm all checks pass:

```bash
pnpm typecheck
pnpm lint
pnpm format:check
pnpm test:coverage
pnpm test:stories
pnpm build
pnpm build-storybook
```
