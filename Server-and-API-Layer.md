# Server & Layer & API Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/app.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go)
- [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)
- [go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go)

</details>



The server and API layer of Worldloom, implemented in Go under [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server), provides a high-performance, local-first backend architecture. It handles application wiring, bearer-token authentication, request routing, world lifecycle management, virtual folder organization, and comprehensive domain services such as visual graph generation, search indexing, and data transfer.

For details on specific subsystems, refer to the child pages:
- [HTTP API Surface (buildApp Routes)](HTTP-API-Surface-buildApp-Routes)
- [WorldManager and Server Bootstrap](WorldManager-and-Server-Bootstrap)
- [WorldRepo: Storage, Indexing and Transactions](WorldRepo-Storage-Indexing-and-Transactions)
- [Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)](Visual-Tools-Backend-Graph-Tree-Timeline-Tiers-Boards)
- [Import, Export and Transfer](Import-Export-and-Transfer)
- [Virtual Folders](Virtual-Folders)

---

### Backend Architecture Overview

The following diagram maps high-level server concepts to their concrete code entities across [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server).

Title: Server Subsystem Architecture and Code Entities

```mermaid
graph TD
    Client["Client App / Wails Desktop Shell"] -->|HTTP / Bearer Token| App["NewApp() go/internal/server/app.go"]
    App -->|Manages Worlds| Manager["WorldManager go/internal/server/manager.go"]
    App -->|Virtual Folders| Folders["FoldersView go/internal/server/folders.go"]
    Manager -->|Repo Instance per World| Repo["WorldRepo go/internal/server/repo.go"]
    Repo -->|Atomic Storage & Locking| JsonStore["jsonstore go/internal/jsonstore/"]
```

Sources: [go/internal/server/app.go:33-47](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L33-L47), [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123), [go/internal/server/folders.go:91-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L91-L98)

---

## 2.1 HTTP API Surface (buildApp Routes)

The HTTP application router is initialized via `NewApp()` in [go/internal/server/app.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go). It establishes standardized API routes under `/api/v1`, enforces strict Content Security Policy (CSP) headers, manages request identification via `X-Request-Id`, and performs timing-safe bearer token authentication on requests.

For a complete route walkthrough, request body limits, error mapping (`errors.go`), and Server-Sent Events (SSE), see [HTTP API Surface (buildApp Routes)](HTTP-API-Surface-buildApp-Routes).

Sources: [go/internal/server/app.go:33-111](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L33-L111), [go/internal/server/app.go:157-207](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L157-L207)

---

## 2.2 WorldManager and Server Bootstrap

Server startup is coordinated by entrypoints such as `cmd/worldloom-server/main.go`, initializing the `WorldManager` data directory and managing encryption keys, instance locking, and auto-lock loops (`manager.go`). `WorldManager` scans available world repositories, handles world creation, and tracks global application settings.

For details on world discovery, settings, and lifecycle management, see [WorldManager and Server Bootstrap](WorldManager-and-Server-Bootstrap).

Sources: [go/internal/server/manager.go:73-132](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L73-L132), [go/internal/server/manager.go:139-168](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L139-L168)

---

## 2.3 WorldRepo: Storage, Indexing and Transactions

Each individual world repository (`WorldRepo`) manages parallel file ingestion, frontmatter parsing, in-memory indexes, and transactional modifications. It supports rename operations with automatic link rewriting, undo/redo history, and watcher-driven reloads.

- **Page Files and Data Format**: Markdown frontmatter structures, `world.json`, relations, and entity type schemas handled via `pagefile.go`. For details, see [Page Files and Data Format](Page-Files-and-Data-Format).
- **Search, Suggest and Infoboxes**: BM25 search index construction, autocomplete suggestions, and infobox generation via `search.go` and `infobox.go`. For details, see [Search, Suggest and Infoboxes](Search-Suggest-and-Infoboxes).

For the full persistence and transaction architecture, see [WorldRepo: Storage, Indexing and Transactions](WorldRepo-Storage-Indexing-and-Transactions).

Sources: [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123)

---

## 2.4 Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)

The visual tools backend (`visual.go`) processes world pages, relations, and timelines to compute structural representations. It generates relation graphs, hierarchical trees, parallel timelines, tier ladders, comparisons, and dashboard boards.

For details on algorithms and visual test suites, see [Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)](Visual-Tools-Backend-Graph-Tree-Timeline-Tiers-Boards).

---

## 2.5 Import, Export and Transfer

Data interchange is managed by `transfer.go`, supporting exports to JSON bundles, Markdown ZIP archives, CSV, HTML, and standalone static sites. It also handles import validation, previews, and backup restorations.

For details on export serialization and import flows, see [Import, Export and Transfer](Import-Export-and-Transfer).

---

## 2.6 Virtual Folders

Virtual folders (`folders.go`) provide hierarchical organization over flat on-disk world directories using `config/folders.json`. Folder trees manage nesting, ordering, and world placements without altering underlying disk paths.

For details on folder APIs, validation, and cycle detection, see [Virtual Folders](Virtual-Folders).

Sources: [go/internal/server/folders.go:21-98](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L21-L98), [go/internal/server/folders.go:125-160](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L125-L160)

---

### Request Lifecycle and Domain Coordination

The following diagram illustrates how incoming HTTP requests flow through authentication, routing, and domain subsystems.

Title: Request Handling and Subsystem Flow

```mermaid
sequenceDiagram
    participant C as "Client"
    participant A as "App go/internal/server/app.go"
    participant M as "WorldManager go/internal/server/manager.go"
    participant R as "WorldRepo go/internal/server/repo.go"
    participant F as "FoldersFile go/internal/server/folders.go"

    C->>A: "HTTP Request + Authorization Header"
    A->>A: "ServeHTTP: authorized() timing-safe check"
    A->>M: "WorldManager / FoldersView()"
    M-->>A: "Folders or Repo instance"
    alt Folder Management
        A->>F: "CreateFolder() / UpdateFolder()"
        F-->>A: "Folder Payload"
    else World Repo Operations
        A->>R: "Page CRUD / Search / Visuals"
        R-->>A: "Domain Payload"
    end
    A-->>C: "JSON Response / Stream"
```

Sources: [go/internal/server/app.go:157-207](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go#L157-L207), [go/internal/server/folders.go:125-145](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L125-L145), [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123)

---
