<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Worldloom/blob/main/.gitignore)
- [.prettierrc](https://github.com/reeper316099/Worldloom/blob/main/.prettierrc)
- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [packages/jsonstore/package.json](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/package.json)
- [scripts/adhoc-sign.cjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)
- [tsconfig.json](https://github.com/reeper316099/Worldloom/blob/main/tsconfig.json)

</details>



This page details the local installation process, development scripts, testing commands, workspace monorepo layout, and core tooling configurations (TypeScript, ESLint, Prettier) for Worldloom. 

## Scope & Purpose

Worldloom is structured as a Node 22+ npm workspaces monorepo containing local-first desktop packages (`@worldloom/desktop`, `@worldloom/server`, `@worldloom/web`, `@worldloom/jsonstore`, `@worldloom/wikisyntax`, `@worldloom/shared`, and `@worldloom/starter-worlds`). This guide covers bootstrapping the environment, running concurrent development servers via `scripts/dev.mjs`, executing unit/API/E2E test suites, and understanding the codebase's strict linting and formatting guardrails.

---

## 1. Installation & Prerequisites

Worldloom requires **Node.js v22+** and npm. To install all workspace dependencies across packages and applications, run the root-level install:

```bash
npm install
```

Sources: [README.md:22-22](https://github.com/reeper316099/Worldloom/blob/main/README.md#L22-L22), [package.json:1-35](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L35)

---

## 2. Development Workflow Scripts

The root `package.json` coordinates monorepo tasks. The following scripts drive the daily development and release pipeline:

| Script Command | Target / Description | Cited File / Implementation |
| :--- | :--- | :--- |
| `npm run dev` | Spawns Fastify backend (`packages/server/src/dev.ts` on port `4777`) and Vite frontend (`apps/web`) concurrently with local data in `./.dev-data`. | `[scripts/dev.mjs:1-18](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L18)` |
| `npm start` | Builds packages and launches the Electron desktop shell (`apps/desktop`). | `[package.json:18-18](https://github.com/reeper316099/Worldloom/blob/main/package.json#L18-L18)` |
| `npm test` | Runs all unit, API, spoiler-leak, and package test suites (excluding perf by default). | `[package.json:12-12](https://github.com/reeper316099/Worldloom/blob/main/package.json#L12-L12)` |
| `npm run test:perf` | Executes large-world performance budgets and indexing benchmarks. | `[package.json:20-20](https://github.com/reeper316099/Worldloom/blob/main/package.json#L20-L20)` |
| `npm run e2e` | Builds desktop app bundles and runs Playwright integration tests. | `[package.json:16-16](https://github.com/reeper316099/Worldloom/blob/main/package.json#L16-L16)` |
| `npm run typecheck` | Validates TypeScript types across the root monorepo and web application. | `[package.json:11-11](https://github.com/reeper316099/Worldloom/blob/main/package.json#L11-L11)` |
| `npm run lint` | Runs ESLint rules over workspace source files. | `[package.json:13-13](https://github.com/reeper316099/Worldloom/blob/main/package.json#L13-L13)` |
| `npm run format` | Applies Prettier code style formatting globally. | `[package.json:14-14](https://github.com/reeper316099/Worldloom/blob/main/package.json#L14-L14)` |
| `npm run dist` | Generates OS-specific desktop installer packages via electron-builder. | `[package.json:19-19](https://github.com/reeper316099/Worldloom/blob/main/package.json#L19-L19)` |

Sources: [README.md:21-28](https://github.com/reeper316099/Worldloom/blob/main/README.md#L21-L28), [package.json:10-21](https://github.com/reeper316099/Worldloom/blob/main/package.json#L10-L21)

### Concurrent Development Execution (`scripts/dev.mjs`)

When executing `npm run dev`, port `4777` is probed first. If another session holds the port, execution fails early with an error message. It then assigns `WORLDLOOM_DATA_DIR` to `.dev-data` and sets fixed development tokens before spawning Fastify and Vite:

```mermaid
graph TD
    A["npm run dev"] --> B["scripts/dev.mjs"]
    B --> C{Port 4777 Available?}
    C -- "No (EADDRINUSE)" --> D["Log error & exit(1)"]
    C -- "Yes" --> E["Set WORLDLOOM_DATA_DIR=.dev-data"]
    E --> F["Spawn Fastify Server (packages/server/src/dev.ts)"]
    E --> G["Spawn Vite Dev Server (apps/web)"]
    F --> H["API Endpoint: http://127.0.0.1:4777"]
    G --> I["Web UI: http://localhost:5173"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```

Sources: [scripts/dev.mjs:1-18](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L18)

---

## 3. Workspace Layout & Monorepo Structure

Worldloom is organized into workspaces (`packages/*` and `apps/*`):

```mermaid
graph TD
    Root["Root Monorepo"] --> PServer["packages/server"]
    Root --> PWeb["apps/web"]
    Root --> PDesktop["apps/desktop"]
    Root --> PJsonStore["packages/jsonstore"]
    Root --> PWiki["packages/wikisyntax"]
    Root --> PShared["packages/shared"]
    Root --> PStarters["starter-worlds"]
    
    PServer --> PJsonStore
    PServer --> PWiki
    PServer --> PShared
    PWeb --> PShared
    PDesktop --> PServer
    PDesktop --> PWeb

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```

- `packages/server`: Fastify API backend, world repositories, domain logic, and spoiler security enforcement.
- `apps/web`: React SPA frontend providing reading, editing, graph, and timeline screens.
- `apps/desktop`: Electron shell, main process bridge (`desktop.ts`), and preload security isolation (`preload.ts`).
- `packages/jsonstore`: Atomic disk operations, advisory locking, chokidar folder watchers, backup rotation, and AES-GCM codecs.
- `packages/wikisyntax`: Unified markdown rendering, directive parsing (`[[wikilinks]]`, spoilers, DM blocks), and link extraction.
- `packages/shared`: Shared Zod domain models and field-type definitions.
- `starter-worlds`: DSL-based generation for built-in demo worlds (*The Ashen Ascent* and *Gloamreach Campaign*).

Sources: [package.json:6-9](https://github.com/reeper316099/Worldloom/blob/main/package.json#L6-L9)

---

## 4. Configuration Standards

### TypeScript Configuration

The monorepo uses base TypeScript compilation rules (`tsconfig.base.json`) extended by package-specific configs. Root type checking validates server and package test bundles:

```json
{
  "extends": "./tsconfig.base.json",
  "include": ["packages/*/src", "packages/*/test", "starter-worlds/src"]
}
```

Sources: [tsconfig.json:1-4](https://github.com/reeper316099/Worldloom/blob/main/tsconfig.json#L1-L4)

### ESLint & Prettier Rules

Linting is driven by `eslint.config.js` with TypeScript-ESLint integrations. Unused variables prefixed with `_` are explicitly ignored:

```javascript
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
export default tseslint.config(
  { ignores: ['**/dist/**', '**/node_modules/**', 'apps/**', 'scripts/**'] },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  { rules: { '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }] } },
);
```

Formatting is defined by `.prettierrc`:
```json
{ "singleQuote": true, "printWidth": 100, "trailingComma": "all" }
```

Sources: [eslint.config.js:1-8](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js#L1-L8), [.prettierrc:1](https://github.com/reeper316099/Worldloom/blob/main/.prettierrc#L1)

---

## Sources

- `README.md`
- `package.json`
- `scripts/dev.mjs`
- `scripts/adhoc-sign.cjs`
- `tsconfig.json`
- `eslint.config.js`
- `.prettierrc`
- `packages/jsonstore/package.json`
