# Monorepo Structure Reference

This document defines the exact Turborepo monorepo layout for all HTML-to-React conversions.

## Directory Tree

```
my-app/
├── apps/
│   └── web/                        # Next.js 16 application
│       ├── app/                    # App Router
│       │   ├── page.tsx
│       │   ├── layout.tsx
│       │   ├── about/
│       │   │   └── page.tsx
│       │   ├── contact/
│       │   │   └── page.tsx
│       │   └── api/                # API routes
│       ├── components/             # App-specific components
│       ├── stores/                 # Zustand stores
│       ├── i18n/                   # Translation files
│       │   ├── routing.ts
│       │   ├── en.json
│       │   └── zh.json
│       ├── lib/                    # App utilities
│       ├── schemas/                # Zod schemas
│       ├── middleware.ts           # next-intl middleware
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       ├── tsconfig.json
│       └── package.json
├── packages/
│   ├── ui/                         # shadcn/ui components (isolated)
│   │   ├── src/
│   │   │   ├── components/         # All shadcn/ui components
│   │   │   ├── hooks/              # Shared hooks
│   │   │   ├── lib/
│   │   │   │   └── utils.ts        # cn() utility
│   │   │   └── styles/
│   │   │       └── globals.css     # Tailwind base + CSS variables
│   │   ├── components.json         # shadcn/ui configuration
│   │   ├── tsconfig.json
│   │   └── package.json
│   ├── lib/                        # Shared utilities
│   │   ├── src/
│   │   │   ├── utils.ts
│   │   │   └── types.ts
│   │   ├── tsconfig.json
│   │   └── package.json
│   ├── eslint-config/              # Shared ESLint config
│   │   ├── base.js
│   │   ├── next.js
│   │   └── package.json
│   └── typescript-config/          # Shared TS config
│       ├── base.json
│       ├── nextjs.json
│       └── package.json
├── turbo.json
├── pnpm-workspace.yaml
├── package.json
└── .env.example
```

## Workspace Configuration

### pnpm-workspace.yaml

```yaml
packages:
  - apps/*
  - packages/*
```

### Root package.json

```json
{
  "name": "my-app",
  "private": true,
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "type-check": "turbo run type-check",
    "format": "prettier --write \"**/*.{ts,tsx,md}\""
  },
  "devDependencies": {
    "prettier": "^3.0.0",
    "turbo": "^2.0.0",
    "typescript": "^5.0.0"
  },
  "packageManager": "pnpm@9.0.0"
}
```

## Package Rules

### packages/ui

- This is the **only** workspace that contains shadcn/ui components.
- Never install shadcn/ui components directly into `apps/web`.
- The package name must be `@repo/ui` (or project-scoped equivalent).
- All components are exported via `src/components/index.ts`.
- `components.json` must use `"rsc": true` and `"tsx": true`.

### packages/lib

- Shared utilities that are not UI-related.
- Examples: API clients, date formatters, type guards.
- The package name must be `@repo/lib`.

### apps/web

- The Next.js 16 application.
- Imports components from `@repo/ui`.
- Imports utilities from `@repo/lib`.
- Contains all app-specific code: pages, layouts, API routes, stores, i18n.

## Dependency Rules

| Package | Can Depend On |
|---------|--------------|
| `apps/web` | `@repo/ui`, `@repo/lib`, any npm package |
| `packages/ui` | `@repo/lib`, React, Tailwind, Radix, class-variance-authority |
| `packages/lib` | No workspace packages, only npm utilities |

### Forbidden Patterns

- `packages/ui` must NOT depend on `apps/web`.
- `packages/ui` must NOT contain Zustand stores or business logic.
- `packages/lib` must NOT import React or browser APIs.
- No circular dependencies between any packages.

## Turborepo Pipeline

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "globalEnv": ["NODE_ENV", "SENTRY_DSN", "NEXT_PUBLIC_SENTRY_DSN"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "type-check": {
      "dependsOn": ["^type-check"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

## TypeScript Paths

### packages/ui/tsconfig.json

```json
{
  "extends": "@repo/typescript-config/react-library.json",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"],
  "exclude": ["node_modules"]
}
```

### apps/web/tsconfig.json

```json
{
  "extends": "@repo/typescript-config/nextjs.json",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"],
      "@repo/ui/*": ["../../packages/ui/src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

## Adding a New shadcn/ui Component

```bash
cd packages/ui
npx shadcn@latest add button
```

After adding, update `src/components/index.ts`:

```ts
export { Button, buttonVariants } from "./button";
```

Then in `apps/web`:

```tsx
import { Button } from "@repo/ui/components/button";
```

## Build Order

Turborepo automatically resolves the build order:

1. `packages/typescript-config` (no deps)
2. `packages/eslint-config` (no deps)
3. `packages/lib` (no workspace deps)
4. `packages/ui` (depends on `@repo/lib` if applicable)
5. `apps/web` (depends on `@repo/ui`, `@repo/lib`)

This ensures downstream packages always use the latest built upstream code.
