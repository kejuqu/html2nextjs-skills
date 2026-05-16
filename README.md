# HTML to React Factory

A Claude Code skill that converts HTML and design templates into production-grade React applications.

## Overview

This skill transforms static HTML, design exports, or templates into fully functional Next.js 16 applications with enterprise-grade architecture. It is not a toy generator — it produces application-level code with monorepo structure, type safety, internationalization, form validation, state management, and monitoring.

## Target Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5.x |
| Styling | Tailwind CSS v4 |
| Components | shadcn/ui (isolated monorepo package) |
| Monorepo | Turborepo 2.x |
| Bundler | rspack |
| Forms | react-hook-form |
| Validation | zod |
| State | zustand |
| i18n | next-intl |
| Monitoring | Sentry |
| Lint | ESLint + Prettier (Vercel conventions) |

## Features

- **HTML Analysis**: Parse HTML structure, extract design tokens, identify component candidates
- **Component Extraction**: Automatically map HTML elements to shadcn/ui primitives or custom components
- **Monorepo Generation**: Scaffold complete Turborepo workspace with proper package boundaries
- **Multi-language Support**: Built-in i18n with next-intl, translation-ready from day one
- **Form Factory**: Convert form markup to react-hook-form + zod with typed schemas
- **State Management**: Zustand stores for cross-component state
- **Production Monitoring**: Sentry integration for error tracking and session replay
- **Vercel Conventions**: Strict TypeScript, import ordering, file naming, and code quality standards

## Skill Structure

```
.claude/skills/html2react/
├── SKILL.md                          # Main skill definition
├── references/
│   ├── monorepo-structure.md         # Turborepo layout rules
│   ├── stack-config.md               # Next.js, Tailwind, Sentry configs
│   └── component-patterns.md         # Component templates and HTML mapping
```

## Usage

Invoke this skill when converting HTML to React or scaffolding a new application with the target stack. The skill guides through:

1. Analyzing input HTML/design
2. Scaffolding the monorepo
3. Mapping elements to shadcn/ui
4. Generating typed components
5. Adding i18n translations
6. Implementing forms and validation
7. Configuring state, build, and monitoring
8. Running the quality checklist

## Generated Project Structure

```
my-app/
├── apps/
│   └── web/                  # Next.js 16 app with App Router
├── packages/
│   ├── ui/                   # shadcn/ui components (isolated)
│   ├── lib/                  # Shared utilities
│   ├── eslint-config/        # Shared lint rules
│   └── typescript-config/    # Shared TS configs
├── turbo.json
└── pnpm-workspace.yaml
```

## License

MIT
