# AGENTS.md

## Project Overview

`multi-tenant-task-frontend` is a React + TypeScript + Vite single-page application (currently initialized from the Vite React-TS template).

## Tech Stack

- **Framework**: React 19 (`react`, `react-dom`)
- **Language**: TypeScript 6 (strict bundler mode)
- **Build Tool**: Vite 8 (`@vitejs/plugin-react`, `@vitejs/devtools`)
- **Linting**: ESLint 10 with `typescript-eslint`, `eslint-plugin-react-hooks`, and `eslint-plugin-react-refresh`
- **Module System**: ESM (`"type": "module"`)

## Commands

- `npm run dev` — Start the Vite development server (with Vite DevTools enabled in serve mode)
- `npm run build` — Type-check (`tsc -b`) and build for production (`vite build`)
- `npm run lint` — Run ESLint across the repository
- `npm run preview` — Preview the production build locally

## Project Structure

- `index.html` — Application HTML entry point
- `src/main.tsx` — React root mount
- `src/App.tsx` — Main application component
- `src/index.css`, `src/App.css` — Stylesheets
- `src/assets/` — Static assets
- `vite.config.ts` — Vite configuration
- `eslint.config.js` — Flat ESLint configuration (ignores `dist/`)
- `tsconfig.json` — Root TypeScript project references (`tsconfig.app.json`, `tsconfig.node.json`)

## TypeScript & Code Conventions

- `verbatimModuleSyntax: true` — Use `import type` for type-only imports.
- `erasableSyntaxOnly: true` — Avoid non-erasable TypeScript syntax (e.g., `enum`, `namespace`, parameter properties).
- `noUnusedLocals: true` and `noUnusedParameters: true` — Keep code free of unused variables and parameters.
- `noFallthroughCasesInSwitch: true` — Ensure switch cases do not fall through unintentionally.
- Run `npm run lint` and `npm run build` after making changes to verify linting and type-checking pass.
