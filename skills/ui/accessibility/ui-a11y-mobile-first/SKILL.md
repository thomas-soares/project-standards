---
name: ui-a11y-mobile-first
description: >-
  Enforce Tailwind CSS native scale/size tokens (xs, sm, md, lg, xl, 2xl),
  mobile-first responsive design, touch targets, and web accessibility. Use
  whenever styling UI, designing layouts, or reviewing components.
---

# UI, Tailwind Sizing, Mobile-First & Accessibility

## 1. Tailwind Sizing & Design Tokens (Mandatory Principle)

- **Always prefer Tailwind's native scale and size tokens** (`xs`, `sm`, `md`, `lg`, `xl`, `2xl`, and standard spacing steps like `1`, `2`, `3`, `4`, `6`, `8`, `11`, `12`) over arbitrary values:
  - **Typography:** `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl` (avoid `text-[15px]`).
  - **Spacing:** `p-2`, `p-4`, `px-3`, `py-2`, `gap-2`, `gap-4` (avoid `p-[14px]`, `gap-[10px]`).
  - **Border radius & shadows:** `rounded-sm`, `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `shadow-sm`, `shadow-md`, `shadow-lg` (avoid `rounded-[10px]`).
  - **Widths & containers:** `max-w-sm`, `max-w-md`, `max-w-lg`, `max-w-xl`, `max-w-2xl` (avoid `w-[342px]`).
  - **Breakpoints:** `sm:`, `md:`, `lg:`, `xl:`, `2xl:`.
  - **Component size props:** align custom component APIs to `sm`, `md`, `lg`, `xl` (and `xs`/`2xl` only when truly needed).
- **Avoid arbitrary bracket classes** (`[...]`) and raw hex colors (`bg-[#...]`). If a custom measurement or color is genuinely required repeatedly, define it as a semantic theme token in CSS/Tailwind config instead of hardcoding brackets inline.

## 2. Mobile-First Layout & Touch Targets

- Build layouts for narrow mobile viewports first, then layer larger breakpoints (`sm:`, `md:`, `lg:`, `xl:`).
- Ensure interactive controls (buttons, icon buttons, inputs, list items) meet comfortable touch target sizes (`min-h-11` / `min-w-11`, ~44px) with at least `gap-2` between adjacent tap targets.
- Keep primary actions reachable in the lower/thumb-friendly region on mobile screens when building action bars or quick-entry flows.

## 3. Web Accessibility (a11y)

- **Semantic elements:** Use `<button>` for actions and `<Link>` / `<a>` for navigation. Never attach click handlers to clickable `<div>` or `<span>` elements.
- **Form labels:** Every input must have an associated `<label>` (visible or `sr-only`). Never use `placeholder` as a substitute for a label.
- **Keyboard focus:** Always preserve clear `focus-visible` rings on interactive elements.
- **Icon-only buttons:** Always provide `aria-label` describing the action.
