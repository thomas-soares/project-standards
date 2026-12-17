---
name: async-ui-states
description: >-
  Standardize loading skeletons, empty states, recoverable error states, and
  mutation feedback (toast and inline alerts) across async views. Use whenever
  building pages, lists, cards, or actions backed by async queries or mutations.
---

# Async UI States & User Feedback

## The 4 Standard View States

Every data-driven view or section consuming async data (e.g., React Query) should handle all four states explicitly and consistently:

1. **Loading (`isPending`):**
   - Render lightweight **Skeleton** placeholders matching the layout geometry instead of blocking the whole screen with a generic spinner.
   - Reserve inline spinners/loading indicators inside buttons (`isLoading`) for action feedback.
2. **Error (`isError`):**
   - Render a clear, human-friendly error state with a **Retry** action (`onClick={() => refetch()}`), never a silent blank area or raw stack trace.
3. **Empty (`data.length === 0`):**
   - Render a purposeful empty state explaining what belongs there and, when appropriate, a primary CTA to create the first item (distinguish "no items yet" from "no results for active filters").
4. **Success (Data ready):**
   - Keep background refetches (`isFetching && !isPending`) non-disruptive — do not replace visible content with a skeleton on refetch.

## Mutation & Action Feedback

- **Quick actions / mutations:** Surface success and failure feedback clearly via a consistent **Toast** (for brief non-blocking confirmations) or an accessible **inline alert** (`role="alert"`) inside forms/drawers when the user needs to fix something in place.
- **Prevent duplicate triggers:** Disable trigger buttons (`isPending` / `isSubmitting`) while mutations are in flight.
- **Consistent sizing:** Build state containers (Skeleton, EmptyState, ErrorState) using Tailwind's native scale tokens (`sm`, `md`, `lg`, `xl`) and comfortable touch targets (`min-h-11` on retry/CTA buttons).
