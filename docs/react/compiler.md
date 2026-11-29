---
title: React Compiler
description: React Compiler ke baare me notes
---

# React Compiler

React Compiler ek naya tool hai jo React code ko automatically optimize karta hai.

## Kya karta hai?

- Manual `useMemo`, `useCallback` ki zaroorat kam kar deta hai
- Re-renders ko kam karta hai
- Code ko fast banata hai

## Config

```js
const config = {
  reactCompiler: true,
}
