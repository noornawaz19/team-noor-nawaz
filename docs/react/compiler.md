# React Compiler - Research

## What is it?
React Compiler is a new tool from React team that automatically optimizes React code. We don't need to manually write `useMemo` and `useCallback` everywhere.

## Should We Enable It In accounting-app?

**Decision: Not Now, Later - Yes**

Our app is still in development right now, so enabling it now is risky. We will enable it when the app becomes stable.

### Pros
- Code becomes fast automatically
- No need to write `useMemo` / `useCallback` everywhere
- Reduces unnecessary re-renders

### Cons / Risks
- Still new, can have bugs sometimes
- May not work correctly with some libraries
- Debugging can become difficult

## How To Enable? (In Next.js)

When we want to enable it, we need to add this in `next.config.ts`:

```ts
const nextConfig = {
  reactCompiler: true,
}