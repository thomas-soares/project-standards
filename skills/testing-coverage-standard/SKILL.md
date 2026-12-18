---
name: testing-coverage-standard
description: >-
  Write behavior-focused Vitest and React Testing Library tests and maintain
  clean coverage configuration. Use when configuring Vitest, writing tests, or
  checking test coverage.
---

# Testing & Coverage Standard (Vitest + RTL)

## Testing Philosophy

- Test **user-observable behavior and contracts**, not implementation details:
  - Prefer `screen.getByRole`, `getByLabelText`, `getByText` over `getByTestId` or CSS class selectors.
  - Simulate real interactions with `@testing-library/user-event` (`await user.click(...)`, `await user.type(...)`).
  - Avoid snapshot tests for UI markup.
- For **Zod schemas and pure utilities** (e.g., date/calculation helpers), test valid inputs, boundary values, and invalid inputs.
- For **UI components**, test default rendering, key variants/states (`disabled`, `loading`, `error`), and accessible attributes/callbacks.
- For **forms**, test validation errors on invalid submit, successful submit payload, and submit disabled/loading state.

## Vitest Coverage Hygiene

Configure coverage (`@vitest/coverage-v8`) to measure real application code and exclude noise:
- **Include:** `src/**/*.{ts,tsx}`
- **Exclude:**
  - `src/**/*.stories.{ts,tsx}`
  - `src/**/*.test.{ts,tsx}`
  - `src/**/*.d.ts`
  - `src/**/types/**`
  - `src/app/**/layout.tsx`, `src/app/**/loading.tsx`, `src/app/**/error.tsx` (thin framework wrappers unless they contain real logic)
  - Generated files (e.g., generated DB types)

## Coverage Threshold

- Maintain at least **80% coverage for new or changed production code**. For Vitest, enforce at least 80% line coverage and, where practical, 80% branch coverage on the changed code. Track function and statement coverage as additional diagnostics rather than treating four separate percentages as the industry definition of coverage.
- For new Next.js projects and projects adopting this standard from a clean baseline, configure Vitest's native `coverage.thresholds.perFile` with `lines: 80` and `branches: 80`. This makes every included production file meet the minimum without a custom coverage script.
- Use the test runner's native coverage configuration and commands. Do not create custom scripts, baseline files, or separate changed-file coverage gates. When adopting the standard in a legacy project with uncovered files, add meaningful tests and raise coverage until the native per-file threshold passes; do not hide the gap with a custom gate or by excluding business logic.
- Do not count generated code or exclude business logic to reach the target. Do not add shallow tests solely to raise coverage; assertions must verify behavior and meaningful outcomes.

## Verification Rule

- Run `pnpm test` (or `pnpm test:coverage`) after changes to verify all tests pass and check uncovered branches on critical logic.
- Never relax assertions or exclude business logic from coverage just to inflate percentages.
