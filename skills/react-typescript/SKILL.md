---
name: react-typescript
description: Write and review React and TypeScript code using the Rules of React and Google TypeScript style. Use for any .ts or .tsx file.
---

# React and TypeScript

TypeScript rules: [references/google-typescript-style.md](references/google-typescript-style.md).
The project's own lint and formatter config wins where they differ.

## Rules of React (https://react.dev/reference/rules)
- Components and hooks are pure: same inputs, same output.
- Side effects run outside render.
- Never mutate props, state, hook arguments or return values, or values already passed to JSX.
- Use components in JSX; never call them as functions. Do not pass hooks as values.
- Call hooks only at the top level of components and hooks, before any early return.

## Common bugs
- Effects synchronise with external systems. Derive values during render; handle user actions in handlers.
- List every effect dependency. Clean up subscriptions, timers and requests.
- Use stable ids as keys.
- Handle loading, empty and error states. Ignore or abort stale responses.

## TypeScript
- `strict` on. No `any`; use `unknown` and narrow.
- Validate data from APIs at the boundary; a type assertion checks nothing.
- `===`, `const` by default, no floating promises.

## Accessibility and security
- Real `button` and `label` elements; everything works by keyboard.
- No `dangerouslySetInnerHTML` with unsanitised input. No secrets in frontend code.
