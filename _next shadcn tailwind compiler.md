# Next.js + shadcn + Tailwind Compiler

## Introduction
This document explains how Next.js works with shadcn/ui and Tailwind CSS Compiler in this project.

## What is Next.js?
Next.js is a React framework for building fast, SEO-friendly web apps with server-side rendering and routing.

## What is shadcn/ui?
shadcn/ui is a collection of reusable UI components built on Radix UI and Tailwind CSS. We copy components into our project and customize them.

## What is Tailwind Compiler?
Tailwind Compiler compiles utility classes into CSS. In Tailwind v4, it works with `@tailwindcss/postcss` and the new `@import "tailwindcss"` setup.

## Setup in This Project
1. Next.js App Router is used
2. Tailwind CSS is configured
3. shadcn/ui components are added in `components/ui`
4. Global styles are in `app/globals.css`

## How to Use
- Add a new component: `npx shadcn@latest add button`
- Use it in a page: `import { Button } from "@/components/ui/button"`
- Style with Tailwind classes: `className="bg-black text-white p-4 rounded"`

## Conclusion
Next.js + shadcn + Tailwind gives us fast development, clean UI, and easy customization.

Author: Noor Nawaz
