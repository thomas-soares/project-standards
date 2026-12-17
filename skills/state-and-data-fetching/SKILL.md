---
name: state-and-data-fetching
description: >-
  Enforce strict boundaries between server state (TanStack Query) and client UI
  state (Zustand), with query key factories and mutation invalidation rules.
  Use when fetching data, creating mutations, or adding client stores.
---

# State Management & Data Fetching

## Strict Boundary: TanStack Query vs. Zustand

| State Kind | Owner | Examples |
| :--- | :--- | :--- |
| **Server / Remote State** | **TanStack Query** | Database records, lists, details, user profile, remote filters |
| **Client / UI State** | **Zustand** (or local `useState`) | Open drawer/modal, active tab, selected UI step, temporary UI preferences |

- **Never** copy or mirror API/database data fetched via React Query into a Zustand store.
- Prefer local `useState` when state belongs to a single component; use **Zustand** only when client state must be shared across distant components or persisted locally.

## Query Key Factory Pattern

Define centralized query keys per feature so cache invalidations never rely on brittle magic strings:

```ts
export const itemKeys = {
  all: ['items'] as const,
  lists: () => [...itemKeys.all, 'list'] as const,
  list: (filters: Record<string, unknown>) => [...itemKeys.lists(), filters] as const,
  details: () => [...itemKeys.all, 'detail'] as const,
  detail: (id: string) => [...itemKeys.details(), id] as const,
};
```

## Hooks & Mutations

- Wrap `useQuery` and `useMutation` inside dedicated feature hooks (`features/<feature>/hooks/useItems.ts`) rather than calling raw Supabase/fetch queries inside UI components.
- Every mutation must invalidate (or update) affected query keys in `onSuccess` / `onSettled`.
- Keep query/fetch functions pure and typed, validating untrusted external responses with Zod when appropriate.
