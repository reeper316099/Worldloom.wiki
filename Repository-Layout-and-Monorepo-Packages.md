<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/package.json](https://github.com/reeper316099/Worldloom/blob/main/apps/web/package.json)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)
- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts)
- [packages/server/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/index.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/index.ts)
- [packages/wikisyntax/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/index.ts)

</details>



## Purpose and Scope
This page details the repository architecture and monorepo package layout of Worldloom. Worldloom is structured as an npm workspaces monorepo containing desktop shell wrappers, a React-based single-page application, a Fastify backend server, specialized storage and parsing packages, and test suites. This separation of concerns ensures clear encapsulation of business logic, testability across layers, and clean boundaries between the local file-system operations and the rendering user interface.

Sources: `package-lock.json:10-13`

---

## Monorepo Workspace Topology

Worldloom manages its packages and applications via npm workspaces, defined at the root configuration level. The workspace root aggregates packages under `packages/*` and applications under `apps/*`.

```
worldloom/
├── apps/
│   ├── desktop/          # Electron shell wrapper
│   └── web/              # React frontend client
├── packages/
│   ├── server/           # Fastify backend service & domain logic
│   ├── shared/           # Zod schemas, constants, and utilities
│   ├── jsonstore/        # Atomic file persistence, locks, & encryption
│   └── wikisyntax/       # Markdown pipeline & wikilink resolution
├── starter-worlds/       # Bundled demo worlds and TTRPG templates
├── scripts/              # Build, development, and release utilities
├── docs/                 # Wiki and technical documentation
└── e2e/                  # Playwright end-to-end test suites
```

The workspace structure establishes a dependency graph where leaf packages (`jsonstore`, `shared`, `wikisyntax`) have no internal workspace dependencies, while domain packages (`server`) and applications (`apps/web`, `apps/desktop`) depend upon them.

```mermaid
graph TD
    sub5[""apps/desktop""] --> sub4[""apps/web""]
    sub4 --> pkg_server[""packages/server/src/index.ts""]
    pkg_server --> pkg_shared[""packages/shared/src/index.ts""]
    pkg_server --> pkg_jsonstore[""packages/jsonstore/src/index.ts""]
    pkg_server --> pkg_wikisyntax[""packages/wikisyntax/src/index.ts""]
    apps_web[""apps/web/package.json""] --> pkg_shared
    apps_web --> pkg_wikisyntax
```
Sources: `package-lock.json:10-13`, `packages/server/src/index.ts:1-6`, `packages/shared/src/index.ts:1-6`

---

## Tour of Applications (`apps/*`)

### `apps/desktop`
The desktop application package wraps the web frontend and backend server inside an Electron container. It manages native window lifecycles, main-process bootstrapping, and secure inter-process communication (IPC) bridges. It depends on `electron` and build utilities to package the application for distribution [package-lock.json:28-36](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json#L28-L36).

### `apps/web`
The web application (`apps/web`) is a React 18 single-page application built with Vite [apps/web/package.json:1-36](https://github.com/reeper316099/Worldloom/blob/main/apps/web/package.json#L1-L36). It relies on `@tanstack/react-query` for data fetching, Zustand for client state management, CodeMirror 6 for markdown and wikilink editing, and Graphology alongside Sigma for visual lore graph rendering. It communicates with the Fastify backend via HTTP and Server-Sent Events (SSE).

Sources: `apps/web/package.json:1-36`, `package-lock.json:28-36`

---

## Tour of Core Packages (`packages/*`)

### `packages/server`
The server package provides the Fastify backend application, API routing, world manager bootstrap logic, and the `WorldRepo` markdown repository engine [packages/server/src/index.ts:1-5](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/index.ts#L1-L5). It exports core modules such as `app.ts`, `manager.ts`, and `repo.ts` to coordinate local disk storage and REST endpoints.

### `packages/shared`
The shared package contains domain-agnostic TypeScript definitions, constant definitions, and Zod validation schemas [packages/shared/src/index.ts:1-5](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/index.ts#L1-L5). It exports schema definitions for worlds, pages, entity types, reveals, and progress tracking, ensuring schema consistency across both the Fastify backend and the React frontend.

### `packages/jsonstore`
The jsonstore package handles low-level storage primitives [packages/jsonstore/src/index.ts:1-6](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts#L1-L6). It exposes modules for atomic writes (`atomic.ts`), advisory file locking (`lock.ts`), filesystem chokidar-based watching (`watcher.ts`), backup rotation (`backup.ts`), typed JSON storage (`store.ts`), and encryption codecs (`codec.ts`).

### `packages/wikisyntax`
The wikisyntax package implements the markdown parsing, link extraction, and rendering pipeline [packages/wikisyntax/src/index.ts:1-2](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/index.ts#L1-L2). It exposes utilities to parse wikilinks, extract claims, manage code masking, and transform markdown text for spoiler/continuity gating.

Sources: `packages/server/src/index.ts:1-6`, `packages/shared/src/index.ts:1-6`, `packages/jsonstore/src/index.ts:1-7`, `packages/wikisyntax/src/index.ts:1-3`

---

## Supporting Directories

### `starter-worlds`
Contains the domain-specific language (DSL) definitions, series configurations, and builder scripts used to generate default demo content (such as *The Ashen Ascent* and *Gloamreach Campaign*). These are bundled and can be installed via the server setup routines.

### `scripts`
Houses utility scripts for development orchestration (such as `scripts/dev.mjs`), build automation, desktop packaging, and signing procedures.

### `docs`
Stores project documentation files, markdown reference guides, and wiki page drafts.

### `e2e`
Contains end-to-end integration tests using Playwright and Axe accessibility auditing tools. It exercises complete workflows including onboarding, world unlocking, markdown editing, and graph navigation.

Sources: `package-lock.json:10-13`
