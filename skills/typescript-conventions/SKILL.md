---
name: typescript-conventions
description: >-
  Enforce strict TypeScript practices, consistent file and symbol naming,
  clean imports, and readable control flow. Use whenever creating or editing
  TypeScript or TSX files.
---

# TypeScript & Naming Conventions

## File & Symbol Naming

- **React components (`.tsx`):** `PascalCase` matching the exported component name (`Button.tsx`, `UserProfileCard.tsx`).
- **Hooks (`use*.ts`):** `camelCase` starting with `use` (`useDebounce.ts`, `useItemFilters.ts`).
- **Utilities, services, stores, schemas (`.ts`):** `kebab-case` with role suffix when helpful (`date-format.ts`, `item.schema.ts`, `item.service.ts`, `ui.store.ts`).
- **Storybook & tests:** `ComponentName.stories.tsx` and `ComponentName.test.tsx` (or `<module>.test.ts`).
- **Prefer named exports** over default exports everywhere except Next.js App Router special files (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `manifest.ts`) and Storybook `Meta` defaults.

## TypeScript Discipline

- **No `any`:** Use `unknown` with runtime narrowing (e.g., Zod or type guards) when a type is genuinely dynamic.
- **Avoid unsafe `as` casts:** Prefer type narrowing, discriminated unions, or `satisfies` over forced type assertions.
- **Use `import type`:** Use `import type { Foo }` (or inline `type` specifier) for type-only imports.
- **Centralize path aliases:** Always use `@/` imports across module boundaries instead of deep relative paths (`../../../`).

## Clean Control Flow

- **Use early returns / guard clauses** to keep nesting shallow (`if (!item) return null;`).
- **Extract duplicated logic** into a shared helper instead of copying blocks across handlers or components.
- **Keep functions single-purpose:** Separate data mapping/formatting helpers from React render logic.
