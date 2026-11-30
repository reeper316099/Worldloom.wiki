# Getting Started & Development Workflow

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Worldloom/blob/main/apps/web/package.json)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)
- [vitest.config.ts](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts)

</details>



This page details the local installation process, development scripts, testing commands, monorepo layout, and core tooling configurations (ESLint, Vitest, TypeScript) for Worldloom.

## Scope & Purpose

Worldloom is structured around a Go backend (`go/internal/...`), a Wails desktop shell ([go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)), and a React 18 SPA frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)), orchestrated via npm workspaces and root scripts [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31). This guide covers bootstrapping the environment, running concurrent development servers via [scripts/dev.mjs:1-20](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L20), executing unit, API, and E2E test suites, and understanding project configuration.

Sources: [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31), [scripts/dev.mjs:1-19](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L19)

---

## 1. Installation & Prerequisites

Worldloom requires **Node.js v22+**, npm, and **Go 1.22+** (with Wails v2 for desktop builds). To install all workspace dependencies for the web UI, run the root-level install:

```bash
npm install
```

Sources: [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31)

---

## 2. Development Workflow Scripts

The root [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json) coordinates tasks across the Go backend and Node frontend. The primary development scripts include:

| Script Command | Target / Description | Cited File / Implementation |
| :--- | :--- | :--- |
| `npm run dev` | Spawns the Go API server (`./cmd/worldloom-server` on port `4777`) and Vite frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)) concurrently with local data in `./.dev-data`. | [scripts/dev.mjs:1-19](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L19) |
| `npm run build` | Bundles the web UI via `cmd/webbuild` and compiles the standalone Go server into `go/bin/worldloom-server`. | [package.json:10-11](https://github.com/reeper316099/Worldloom/blob/main/package.json#L10-L11) |
| `npm run desktop` | Compiles the desktop application wrapper using Wails in [go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop). | [package.json:12-12](https://github.com/reeper316099/Worldloom/blob/main/package.json#L12) |
| `npm run test` | Runs web-side Vitest unit and component tests. | [package.json:14-14](https://github.com/reeper316099/Worldloom/blob/main/package.json#L14), [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4) |
| `npm run test:go` | Executes Go backend unit and API test suites across all packages. | [package.json:15-15](https://github.com/reeper316099/Worldloom/blob/main/package.json#L15) |
| `npm run e2e` | Builds binaries and executes Playwright end-to-end integration tests. | [package.json:18-18](https://github.com/reeper316099/Worldloom/blob/main/package.json#L18) |
| `npm run lint` | Runs ESLint checks over workspace files. | [package.json:16-16](https://github.com/reeper316099/Worldloom/blob/main/package.json#L16) |
| `npm run format` | Applies Prettier code style formatting globally. | [package.json:17-17](https://github.com/reeper316099/Worldloom/blob/main/package.json#L17) |

Sources: [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31), [scripts/dev.mjs:1-19](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L19), [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4)

### Concurrent Development Execution ([scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs))

When executing `npm run dev`, port `4777` is probed first using `net.createServer` [scripts/dev.mjs:6-11](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L6-L11). If another session holds the port, execution fails early with an `EADDRINUSE` error message [scripts/dev.mjs:7-10](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L7-L10). It then builds the Go server executable `worldloom-server` [scripts/dev.mjs:12-13](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L12-L13), assigns `WORLDLOOM_DATA_DIR` to `.dev-data` [scripts/dev.mjs:15](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L15), and spawns both the Go API backend and Vite concurrently [scripts/dev.mjs:14-16](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L14-L16):

```mermaid
graph TD
    node_dev["npm run dev script<br/>[package.json]"] --> node_script["Dev runner script<br/>[scripts/dev.mjs]"]
    node_script --> node_probe{"Port 4777 Available?"}
    node_probe -- "No (EADDRINUSE)" --> node_exit["Log error & exit(1)<br/>[scripts/dev.mjs]"]
    node_probe -- "Yes" --> node_build["Build Go server binary<br/>[cmd/worldloom-server]"]
    node_build --> node_spawn_api["Spawn Go API server<br/>[worldloom-server]"]
    node_build --> node_spawn_web["Spawn Vite dev server<br/>[apps/web]"]
    node_spawn_api --> node_api_endpoint["API Endpoint: http://127.0.0.1:4777<br/>[manager.go]"]
    node_spawn_web --> node_web_ui["Web UI: http://localhost:5173<br/>[App.tsx]"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Diagram 1.1A: Spawning sequence connecting the development runner script to the Go API server and Vite frontend.*

Sources: [scripts/dev.mjs:1-19](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L19)

---

## 3. Workspace & Go Module Layout

Worldloom combines Go packages under [go/internal](https://github.com/reeper316099/Worldloom/blob/main/go/internal) with an npm workspace at [apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web):

```mermaid
graph TD
    node_root["Root Repository<br/>[package.json]"] --> node_go["Go Modules<br/>[go/go.mod]"]
    node_root --> node_web["Web Application<br/>[apps/web]"]
    node_root --> node_starters["Starter Worlds<br/>[starter-worlds]"]
    node_root --> node_e2e["End-to-End Tests<br/>[e2e]"]

    node_go --> node_server["Server Package<br/>[go/internal/server]"]
    node_go --> node_jsonstore["Storage Engine<br/>[go/internal/jsonstore]"]
    node_go --> node_wikisyntax["Wiki Engine<br/>[go/internal/wikisyntax]"]
    node_go --> node_shared["Shared Models<br/>[go/internal/shared]"]
    node_go --> node_desktop["Desktop App<br/>[go/desktop]"]
    
    node_server --> node_jsonstore
    node_server --> node_wikisyntax
    node_server --> node_shared
    node_web --> node_shared

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Diagram 1.1B: Architectural dependency flow between Go backend packages and the React web application.*

Sources: [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L16), [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31)

---

## 4. Linting, Formatting, and Testing Configurations

### ESLint & Prettier
Linting is governed by [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js) with TypeScript-ESLint integration, explicitly ignoring build output, workspace apps, scripts, and Go directories [eslint.config.js:1-8](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js#L1-L8). Unused variables prefixed with `_` are allowed [eslint.config.js:7](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js#L7).

```javascript
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
export default tseslint.config(
  { ignores: ['**/dist/**', '**/node_modules/**', 'apps/**', 'scripts/**', 'go/**', 'test-results/**'] },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  { rules: { '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }] } },
);
```
Sources: [eslint.config.js:1-8](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js#L1-L8)

### Vitest Test Suite Configuration
Frontend unit and component tests are executed via Vitest, pointing to test suites located under [apps/web/test](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test) with a 20-second timeout [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4).

```typescript
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: { include: ['apps/web/test/**/*.test.ts'], testTimeout: 20000 },
});
```
Sources: [vitest.config.ts:1-4](https://github.com/reeper316099/Worldloom/blob/main/vitest.config.ts#L1-L4)

---
