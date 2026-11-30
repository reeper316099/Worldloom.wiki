# Repository Layout and Monorepo Packages

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [go/.gitignore](https://github.com/reeper316099/Worldloom/blob/main/go/.gitignore)
- [go/go.mod](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod)
- [go/go.sum](https://github.com/reeper316099/Worldloom/blob/main/go/go.sum)
- [go/internal/wikisyntax/render.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax/render.go)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)

</details>



## Purpose and Scope
This page details the repository architecture and package layout of Worldloom. Worldloom is structured as a single repository containing a Go backend server, a Wails-based desktop shell, a Node-free asset builder, a React single-page application frontend, specialized Go packages for storage and markdown parsing, starter worlds, scripts, and end-to-end test suites. This layout ensures a clear separation of business logic, high-fidelity markdown rendering, atomic local-first file persistence, and safe isolation between desktop runtime bindings and web APIs.

Sources: [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L16), [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31)

---

## Directory Structure and Layout

The repository aggregates its source code, packages, applications, and support assets into distinct top-level directories:

```
worldloom/
├── apps/
│   └── web/              # React 18 single-page application frontend
├── go/
│   ├── cmd/              # Entrypoints for server and webbuild tools
│   ├── desktop/          # Wails v2 desktop shell application
│   └── internal/         # Core Go packages (server, jsonstore, shared, wikisyntax, ui)
├── starter-worlds/       # Bundled demo worlds and type packs
├── scripts/              # Development orchestration scripts
├── docs/                 # Wiki and technical architecture guides
└── e2e/                  # Playwright end-to-end test suites
```

Sources: [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L16), [package.json:1-31](https://github.com/reeper316099/Worldloom/blob/main/package.json#L1-L31)

---

## Tour of Go Packages (`go/internal/*` and `go/cmd/*`)

The backend and core logic reside within the `go/` directory, organized into standalone internal packages and command executables.

```mermaid
graph TD
    subgraph "Go Internal Packages"
        node_server["Server API & Domain Logic<br/>[go/internal/server]"]
        node_jsonstore["Storage Engine<br/>[go/internal/jsonstore]"]
        node_wikisyntax["Markdown & Wiki Engine<br/>[go/internal/wikisyntax]"]
        node_shared["Shared Schemas & Reveal Evaluators<br/>[go/internal/shared]"]
        node_ui["Embedded Web UI Assets<br/>[go/internal/ui]"]
    end

    subgraph "Go Commands & Desktop"
        node_cmdserver["Standalone Server Entry<br/>[go/cmd/worldloom-server]"]
        node_webbuild["Node-Free UI Builder<br/>[go/cmd/webbuild]"]
        node_desktop["Wails Desktop Shell<br/>[go/desktop]"]
    end

    node_cmdserver --> node_server
    node_cmdserver --> node_jsonstore
    node_cmdserver --> node_wikisyntax
    node_desktop --> node_server
    node_webbuild --> node_ui
    node_server --> node_shared
    node_server --> node_jsonstore
    node_server --> node_wikisyntax
    node_server --> node_ui
    node_wikisyntax --> node_shared
    node_jsonstore --> node_shared
```
*(Diagram: Code Entity Space showing structural dependencies among Go internal packages and command modules.)*

Sources: [docs/ARCHITECTURE.md:4-12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L4-L12), [go/go.mod:1-15](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod#L1-L15)

### [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared)
Contains domain-agnostic data models, type coercion rules, validation helpers, constants, and the core spoiler reveal evaluator [docs/ARCHITECTURE.md:4](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L4). It defines schemas for worlds, pages, entity types, reveals, and progress tracking, ensuring consistent data handling across backend subsystems.

### [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore)
Implements the local atomic storage engine [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5). It handles atomic writes (`atomic.go` via temp file, fsync, and rename), advisory per-key file locking (`lock.go`), filesystem chokidar-style watching (`watcher.go`), backup rotation and quarantine (`backup.go`), typed JSON loading (`store.go`), and encryption codecs (`codec.go`).

### [go/internal/wikisyntax](https://github.com/reeper316099/Worldloom/blob/main/go/internal/wikisyntax)
Implements markdown rendering, redirection, and wiki extensions built on `goldmark` [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L6). It provides sanitization (`render.go`), redaction, link parsing, extraction, rewriting, and claim extraction used during page renames and health reports.

### [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server)
Houses the core application wiring, world manager bootstrap logic, spoiler filtering, visual graph computation, import/export utilities, virtual folders, and the `/api/v1` HTTP API [docs/ARCHITECTURE.md:7-8](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L7-L8). It coordinates world repo instances (`repo.go`, `repo_write.go`) and integrates with `jsonstore` and `wikisyntax`.

### [go/internal/ui](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui)
Embeds the pre-built React Single Page Application into the Go binary [docs/ARCHITECTURE.md:9](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L9). Assets are generated by the `webbuild` tool and served directly by the server or Wails asset handler.

### [go/cmd/worldloom-server](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server) and [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild)
- [go/cmd/worldloom-server](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server): The standalone HTTP server entrypoint that exposes the API and UI for browser usage, development, and end-to-end testing [docs/ARCHITECTURE.md:10](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L10).
- [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild): A Node-free UI builder that reads [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json), downloads locked npm packages with hash verification, and bundles the UI via `esbuild` into [go/internal/ui/dist](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist) [docs/ARCHITECTURE.md:12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L12).

Sources: [docs/ARCHITECTURE.md:4-12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L4-L12)

---

## Tour of Applications & UI Layer

```mermaid
graph TD
    subgraph "Natural Language & Frontend Layer"
        node_appshell["App Routing Shell<br/>[App.tsx]"]
        node_apiclient["API Client Wrapper<br/>[api.ts]"]
        node_desktopbridge["Wails Desktop Bridge<br/>[desktop.ts]"]
        node_blocked["TipTap Block Editor<br/>[blockeditor]"]
    end

    subgraph "Go Runtime Layer"
        node_wails["Wails Desktop Shell<br/>[go/desktop]"]
        node_serverapp["HTTP Server Wiring<br/>[app.go]"]
    end

    node_appshell --> node_apiclient
    node_appshell --> node_desktopbridge
    node_appshell --> node_blocked
    node_desktopbridge --> node_wails
    node_apiclient --> node_serverapp
```
*(Diagram: Bridging frontend application components to the underlying Go runtime and API server modules.)*

Sources: [docs/ARCHITECTURE.md:11-13](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L11-L13), [docs/ARCHITECTURE.md:20-22](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L20-L22)

### [apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)
The React 18 frontend single-page application [docs/ARCHITECTURE.md:13](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L13). It utilizes TanStack Query for data hooks, Zustand for client state, TipTap for block-based editing, CodeMirror 6 for raw editing, and sigma.js for graph rendering. It communicates via HTTP/SSE in browser mode or Wails bindings in desktop mode.

### [go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)
The desktop application package wrapping the web UI and Go backend using Wails v2 [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L11). It manages native window lifecycles, configuration bindings, single-instance locking, and in-process asset handlers.

Sources: [docs/ARCHITECTURE.md:11-13](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L11-L13), [docs/ARCHITECTURE.md:20-22](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L20-L22)

---

## Supporting Directories

### `starter-worlds`
Contains bundled demo worlds (such as *The Ashen Ascent*) and campaign templates structured as plain Markdown and JSON files [docs/ARCHITECTURE.md:14](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L14). They are automatically unpacked into user data directories upon initialization.

### `scripts`
Houses development orchestration utilities like [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs), which coordinates the Go API server and Vite hot-reload development loop [scripts/dev.mjs:1-19](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L19).

### `docs`
Stores system architecture guides, markdown reference documentation, and historical port migration logs [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L16).

### `e2e`
Contains Playwright-based end-to-end integration test suites that spin up the Go server alongside headless Chromium to test core workflows [docs/ARCHITECTURE.md:15](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L15).

Sources: [docs/ARCHITECTURE.md:14-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L14-L16), [scripts/dev.mjs:1-20](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs#L1-L20)

---
