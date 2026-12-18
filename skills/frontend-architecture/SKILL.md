---
name: frontend-architecture
description: >-
  Structure Next.js App Router applications with feature-based boundaries,
  lean routes, and strict separation between UI primitives and domain features.
  Use when creating pages, routes, folders, features, or refactoring frontend
  module structure.
---

# Frontend Architecture (Next.js App Router)

## Directory Structure

```text
src/
├── app/                   # Routes, layouts, loading/error boundaries only
├── components/
│   └── ui/                # Domain-agnostic Design System primitives
├── features/
│   └── <feature>/         # Domain modules
│       ├── components/    # Feature-specific UI components
│       ├── hooks/         # Feature hooks (React Query / UI orchestration)
│       ├── schemas/       # Zod validation schemas & inferred types
│       ├── services/      # Data access / API / query key factories
│       └── types/         # Feature-specific TS types (if not inferred)
├── lib/                   # Shared utilities (cn, date helpers, SDK clients)
└── stores/                # Global client-only Zustand stores (when truly global)
```

## Module Dependency Rules

1. **Keep `src/app/` thin:** `page.tsx`, `layout.tsx`, `loading.tsx`, and `error.tsx` compose feature views and handle routing/metadata/auth gates only. Do not put complex business logic or raw forms directly inside route files.
2. **`components/ui/` must remain domain-agnostic:** UI primitives never import from `features/` or `stores/`.
3. **Feature isolation:** Features may import from `components/ui/` and `lib/`. Avoid deep imports into another feature's internal files; expose an explicit public surface if cross-feature sharing is required.
4. **Co-location:** Keep a component's stories, tests, and local sub-components next to it rather than scattering them into distant root folders.

## Route Naming

- Name URL paths, route segments, and dynamic route parameters in English, regardless of the product's display language. Keep localized wording in page content, labels, and messages rather than in the URL. For example, use `/clinical-history` and `[patientId]` even when the interface is in Portuguese.

## Server vs. Client Components

- Default to **Server Components** in `src/app/`.
- Push `'use client'` down to the smallest interactive boundary (forms, drawers, React Query consumers, event handlers).
- Never mark root layouts or static wrappers as `'use client'` unless strictly required.

## Proactive Componentization (Avoid Monolithic Files)

Decompose pages and features into small, meaningful components as you build — do not accumulate everything into a single large file to refactor later.

- **Split by clear responsibility:** Extract distinct UI sections (header/summary, filter bar, list container, list item/card, modal/drawer, form) into dedicated components under `features/<feature>/components/` (or `components/ui/` when domain-agnostic).
- **Split complex list items:** When a `.map()` renders a multi-line card or interactive row, extract it to `<Entity>Card.tsx` / `<Entity>Item.tsx`.
- **Extract orchestration logic:** When JSX gets mixed with multiple `useState`, queries, or handlers, move state/data orchestration into a focused hook (`features/<feature>/hooks/use<Feature>.ts`) and keep the component focused on rendering.
- **Practical size signal:** If a `.tsx` file approaches ~120–150 lines or holds more than one independent visual block/dialog/form, pause and split it cleanly.
- **Keep splits meaningful:** Do not over-fragment into trivial 5-line wrapper files that add indirection without clarity or reuse.
