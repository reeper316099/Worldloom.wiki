<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/app.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/app.ts)
- [packages/server/src/main.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts)

</details>



The server and API layer of Worldloom, housed in `packages/server`, provides a robust, local-first backend built on Fastify. It manages world discovery, atomic file storage, index building, visual graph/tree/timeline computations, and data transfer formats. The Fastify application is designed to run locally, protected by a bearer token and strict Content Security Policy (CSP), serving both the desktop Electron shell and web clients.

For details on specific subsystems, refer to the child pages:
- [HTTP API Surface (buildApp Routes)](HTTP-API-Surface-buildApp-Routes)
- [WorldManager and Server Bootstrap](WorldManager-and-Server-Bootstrap)
- [WorldRepo: Storage, Indexing and Transactions](WorldRepo-Storage-Indexing-and-Transactions)
- [Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)](Visual-Tools-Backend-Graph-Tree-Timeline-Tiers-Boards)
- [Import, Export and Transfer](Import-Export-and-Transfer)

---

### Backend Architecture Overview

The following diagram maps high-level server concepts to their concrete code entities across `packages/server`.

Title: Server Subsystem Architecture and Code Entities

```mermaid
graph TD
    Client["Client App / Electron Shell"] -->|HTTP / Bearer Token| FastifyApp["buildApp() packages/server/src/app.ts"]
    FastifyApp -->|Manages Worlds| Manager["WorldManager packages/server/src/manager.ts"]
    FastifyApp -->|Domain Service| Visual["visual.ts packages/server/src/visual.ts"]
    FastifyApp -->|Domain Service| Transfer["transfer.ts packages/server/src/transfer.ts"]
    Manager -->|Repo Instance per World| Repo["WorldRepo packages/server/src/repo.ts"]
    Repo -->|Atomic Storage & Locking| JsonStore["jsonstore packages/jsonstore/src/"]
```

Sources: `packages/server/src/app.ts:20-109`, `packages/server/src/main.ts:1-24`

---

## HTTP API Surface & App Wiring

The Fastify instance is constructed via `buildApp()` in `packages/server/src/app.ts`. It enforces security best practices including bearer token authentication (`onRequest` hook with timing-safe comparison), strict CSP headers, request ID generation, and centralized error handling mapped to standardized error payloads (`ApiError` and `ZodError`).

For a complete route-by-route walkthrough, validation rules, SSE event streams, and static file serving, see [HTTP API Surface (buildApp Routes)](HTTP-API-Surface-buildApp-Routes).

Sources: `packages/server/src/app.ts:1-109`, `packages/server/test/api.test.ts:40-60`

---

## WorldManager and Server Bootstrap

Server startup is handled by `startServer()` in `packages/server/src/main.ts`, which coordinates instance locking (`acquireInstanceLock`), initializes the `WorldManager` data directory, generates an ephemeral authorization token, and listens on an ephemeral loopback port (`127.0.0.1`). `WorldManager` scans for world directories, handles world creation/unlock lifecycles, and provisions `WorldRepo` instances.

For details on world discovery, settings, and entrypoints (`main.ts`, `index.ts`, `dev.ts`), see [WorldManager and Server Bootstrap](WorldManager-and-Server-Bootstrap).

Sources: `packages/server/src/main.ts:1-24`, `packages/server/test/api.test.ts:23-36`

---

## WorldRepo: Storage, Indexing and Transactions

Each active world is managed by a `WorldRepo` instance (`packages/server/src/repo.ts`). It handles Markdown page frontmatter parsing/serialization, in-memory indexes, chokidar watcher-driven reloads, full CRUD operations, link rewriting during renames, history snapshots, and transactional undo/redo flows.

- **Page Files and Data Format**: Markdown files with YAML frontmatter, alongside `world.json`, `relations.json`, `timeline.json`, and entity type schemas. For details, see [Page Files and Data Format](Page-Files-and-Data-Format).
- **Search, Suggest and Infoboxes**: Indexing mechanisms, fuzzy search, autocomplete suggestions, and infobox generation. For details, see [Search, Suggest and Infoboxes](Search-Search-Suggestions-and-Infoboxes).

For the full persistence and transaction architecture, see [WorldRepo: Storage, Indexing and Transactions](WorldRepo-Storage-Indexing-and-Transactions).

Sources: `packages/server/test/api.test.ts:62-131`

---

## Visual Tools Backend

Worldloom computes complex structural relationships entirely on the server via `visual.ts`. This module processes pages, relations, timelines, and entity types to produce graph node-link structures, hierarchical trees, parallel timelines, tier ladders, comparisons, and dashboard boards.

For details on algorithms and visual test suites, see [Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)](Visual-Tools-Backend-Graph-Tree-Timeline-Tiers-Boards).

Sources: `packages/server/src/app.ts:16-16`

---

## Import, Export and Transfer

The `transfer.ts` module handles multi-format data interchange. It supports exporting worlds to JSON bundles, Markdown ZIP vaults, CSV, HTML pages, standalone static sites, and viewer packages. It also provides import preview and commit flows for Markdown vaults and CSV tables, plus backup restoration.

For details on export serialization and import validation, see [Import, Export and Transfer](Import-Export-and-Transfer).

Sources: `packages/server/src/app.ts:15-15`

---

### Request Lifecycle and Domain Coordination

The following diagram illustrates how incoming requests flow through authentication, routing, repository access, and domain services.

Title: Request Handling and Subsystem Flow

```mermaid
sequenceDiagram
    participant C as "Client"
    participant A as "buildApp() app.ts"
    participant M as "WorldManager manager.ts"
    participant R as "WorldRepo repo.ts"
    participant V as "Visual / Transfer Services"

    C->>A: "HTTP Request + Bearer Token"
    A->>A: "onRequest: timingSafeEqual(token)"
    A->>M: "manager.get(slug)"
    M-->>A: "WorldRepo instance"
    alt Page / World CRUD
        A->>R: "getPage() / createPage() / renamePage()"
        R-->>A: "Page / Transaction Result"
    else Visual Computations
        A->>V: "buildGraph() / buildTimeline()"
        V-->>A: "Computed Payload"
    end
    A-->>C: "JSON Response / SSE Stream"
```

Sources: `packages/server/src/app.ts:45-64`, `packages/server/src/main.ts:6-24`
