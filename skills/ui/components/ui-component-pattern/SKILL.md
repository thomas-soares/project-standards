---
name: ui-component-pattern
description: >-
  Build custom Tailwind CSS UI components with co-located Storybook stories and
  Vitest + React Testing Library tests. Use when creating, updating, or
  refactoring reusable UI components without third-party UI kits.
---

# UI Component Pattern

## Folder Layout

Every reusable component in `src/components/ui/` (or shared feature component) lives in its own folder with co-located stories and tests:

```text
ComponentName/
├── ComponentName.tsx
├── ComponentName.stories.tsx
└── ComponentName.test.tsx
```

## Component Implementation Rules

1. **Extend native HTML props:** Type props using `React.ComponentProps<'element'>` (or `ComponentPropsWithoutRef<'element'>`) so standard attributes (`id`, `disabled`, `aria-*`, `data-*`, `onClick`) work naturally.
2. **Merge classes safely:** Accept `className` and merge Tailwind classes with `cn()` (`clsx` + `tailwind-merge`).
3. **Tailwind-aligned variants and sizes:** Use a typed variant/size map (or `cva`) and name component sizes consistently with Tailwind (`sm`, `md`, `lg`, `xl`).
4. **Form compatibility:** Support `ref` forwarding (native `ref` prop in React 19+ or `forwardRef` in React 18) on inputs, textareas, selects, and buttons so React Hook Form integrates cleanly.
5. **Default `type="button"`:** On custom `<Button>` components, default `type` to `'button'` so buttons inside forms never trigger accidental submits unless `type="submit"` is explicitly passed.
6. **Composition over giant prop bags:** Keep each UI primitive small and focused. Prefer composable parts (`children` or paired subcomponents like `Card` / `CardHeader` / `CardContent`) over a single monolithic component controlled by many conditional boolean props. Extract repeated internal markup into subcomponents only when it clarifies structure or enables reuse.

```tsx
import { type ComponentProps } from 'react';
import { cn } from '@/lib/cn';

const variantClasses = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700',
  secondary: 'bg-slate-100 text-slate-900 hover:bg-slate-200',
  ghost: 'bg-transparent text-slate-700 hover:bg-slate-100',
} as const;

const sizeClasses = {
  sm: 'min-h-9 px-3 text-sm rounded-md',
  md: 'min-h-11 px-4 text-base rounded-lg',
  lg: 'min-h-12 px-6 text-lg rounded-xl',
} as const;

export interface ButtonProps extends ComponentProps<'button'> {
  variant?: keyof typeof variantClasses;
  size?: keyof typeof sizeClasses;
  isLoading?: boolean;
}

export function Button({
  type = 'button',
  variant = 'primary',
  size = 'md',
  isLoading = false,
  disabled,
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      type={type}
      disabled={disabled || isLoading}
      aria-busy={isLoading || undefined}
      className={cn(
        'inline-flex items-center justify-center gap-2 font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 disabled:pointer-events-none disabled:opacity-50',
        variantClasses[variant],
        sizeClasses[size],
        className,
      )}
      {...props}
    >
      {children}
    </button>
  );
}
```

## Storybook Rules (`*.stories.tsx`)

- Use **CSF3** format (`Meta<typeof Component>` and `StoryObj<typeof Component>`).
- Include `tags: ['autodocs']`.
- Cover all meaningful visual states: `Default`, all `variant` and `size` options, `Disabled`, `Loading`, and `Error` (when applicable).

## Test Rules (`*.test.tsx`)

- Test with **Vitest + React Testing Library** (`@testing-library/user-event`).
- Assert accessible roles, text, attributes (`disabled`, `aria-busy`, `aria-invalid`), and callbacks (`onClick`), never Tailwind class strings or internal implementation details.
