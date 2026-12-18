---
name: form-rhf-zod
description: >-
  Implement accessible, type-safe forms using React Hook Form and Zod schemas.
  Use when creating or updating any form, validation schema, or form field
  integration.
---

# Forms with React Hook Form + Zod

## Schema & Types

1. **Separate schema file:** Define Zod schemas in `<feature>/schemas/<name>.schema.ts` so they can be shared between client forms and server validation (Route Handlers / Server Actions).
2. **Infer types from Zod:** Always derive form types with `z.infer<typeof schema>`. Do not duplicate separate manual TypeScript interfaces for form values.
3. **Clear Portuguese/localized user messages** (matching the app's UI language) directly inside schema rules.

```ts
import { z } from 'zod';

export const exampleFormSchema = z.object({
  title: z.string().trim().min(1, 'Campo obrigatório'),
  quantity: z.coerce.number().positive('Informe um valor maior que zero'),
});

export type ExampleFormValues = z.infer<typeof exampleFormSchema>;
```

## React Hook Form Setup

- Always pass `resolver: zodResolver(schema)` and explicit `defaultValues` to `useForm<ExampleFormValues>()` so inputs stay controlled/predictable without uncontrolled-to-controlled warnings.
- Handle submission errors gracefully via `setError('root', { message })` (or field-level `setError`) and surface root errors in an accessible alert region.
- Prevent double submission by disabling submit actions while `formState.isSubmitting` or the mutation `isPending` is true.

## Accessible Field Wiring

Every form field wrapper must connect label, input, and error state:
- `<label htmlFor={id}>` matching input `id`.
- `aria-invalid={Boolean(error)}` on the input when validation fails.
- `aria-describedby={error ? `${id}-error` : undefined}` pointing to the error message element.
- Error text rendered with `id={`${id}-error`}` and `role="alert"`.
