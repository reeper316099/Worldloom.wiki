# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)

</details>



Worldloom is a local-first desktop wiki builder designed for deep fictional lore, web novels, anime canons, and TTRPG campaigns [README.md:1-3](https://github.com/reeper316099/Worldloom/blob/main/README.md#L1-L3). It combines traditional wiki mechanics with multi-continuity canon handling [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5), granular server-side spoiler protection [README.md:6](https://github.com/reeper316099/Worldloom/blob/main/README.md#L6), and rich visual lore tools [README.md:8](https://github.com/reeper316099/Worldloom/blob/main/README.md#L8) while maintaining strict privacy and zero cloud dependencies [README.md:9](https://github.com/reeper316099/Worldloom/blob/main/README.md#L9).

This parent page provides a high-level summary of the system's architecture, core concepts, and repository layout. For detailed installation guides, monorepo layout, or migration history, see the child pages:
- [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow)
- [Repository Layout and Monorepo Packages](Repository-Layout-and-Monorepo-Packages)
- [Go Port: Migration History and Phases](Go-Port-Migration-History-and-Phases)

Sources: [README.md:1-10](https://github.com/reeper316099/Worldloom/blob/main/README.md#L1-L10), [docs/ARCHITECTURE.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L12)

---

## High-Level Architecture

Worldloom is structured around a Go backend ([go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server)) and a React single-page application ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)), running either inside a Wails desktop shell ([go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)) or as a standalone server ([go/cmd/worldloom-server](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server)) [docs/ARCHITECTURE.md:4-13](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L4-L13). All data is persisted as plain Markdown and JSON files in the user's local application data directory [README.md:38](https://github.com/reeper316099/Worldloom/blob/main/README.md#L38).

In desktop mode, the Wails application serves the UI and `/api/v1` routes **in-process** through its asset handler without opening a TCP port, using a per-launch random bearer token for security [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L18-L21). Live updates are pushed via Wails runtime events, while browser-based sessions (`worldloom-server`) use Server-Sent Events (SSE) [docs/ARCHITECTURE.md:20-21](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L20-L21).

```mermaid
flowchart TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
        sub0_desktop["Wails Desktop Shell"]
        sub0_server["Go HTTP API Server"]
        sub0_storage["World Storage Engine"]
        sub0_ui["React Frontend"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        sub1_desktop["go/desktop/main.go"]
        sub1_server["go/internal/server/app.go"]
        sub1_storage["go/internal/jsonstore/store.go"]
        sub1_ui["apps/web/src/App.tsx"]
    end

    sub0_desktop ---> sub1_desktop
    sub0_server ---> sub1_server
    sub0_storage ---> sub1_storage
    sub0_ui ---> sub1_ui

    sub1_desktop -->|"embeds and boots"| sub1_server
    sub1_server -->|"persists via"| sub1_storage
    sub1_ui -->|"HTTP/SSE + Token"| sub1_server

    classDef default fill:#fff,stroke:#333,stroke-width:1px;
```
*Figure 1: High-level architectural mapping from system components to code entry points.*

Sources: [docs/ARCHITECTURE.md:18-23](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L18-L23), [README.md:36-39](https://github.com/reeper316099/Worldloom/blob/main/README.md#L36-L39)

---

## Key Concepts and Data Flow

Worldloom organizes user-generated lore into distinct worlds managed by `WorldManager` ([go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go)) and queried via `WorldRepo` ([go/internal/server/repo.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo.go)) [docs/ARCHITECTURE.md:24-26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L24-L26). Key functional pillars include:
- **Multi-Continuity Canon**: A single entity page can maintain different truths across alternate timelines or media adaptations backed by citation markers [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5).
- **Server-Side Spoiler Gating**: Viewer contexts, progression tracking, arcs, and checkpoints dynamically redact or filter restricted content across all search indexes, relationship graphs, and API export paths [README.md:6](https://github.com/reeper316099/Worldloom/blob/main/README.md#L6), [docs/ARCHITECTURE.md:27](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L27) (see [Spoiler Gating & Security Model](Spoiler-Gating-and-Security-Model)).
- **Atomic File Storage**: All pages, relations, timelines, and entity types are stored as human-editable Markdown and JSON files protected by atomic write cycles (`tmp → fsync → rename`) and per-key advisory locking via [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore) [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28) (see [Storage Layer (jsonstore & shared)](Storage-Layer-jsonstore-and-shared)).

```mermaid
flowchart TD
    subgraph NaturalLanguageSpace["Natural Language Space"]
        sub0_manager["World Manager"]
        sub0_repo["World Repository"]
        sub0_visibility["Spoiler Evaluator"]
        sub0_atomic["Atomic JSON Store"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        sub1_manager["go/internal/server/manager.go"]
        sub1_repo["go/internal/server/repo.go"]
        sub1_visibility["go/internal/server/visibility.go"]
        sub1_atomic["go/internal/jsonstore/atomic.go"]
    end

    sub0_manager ---> sub1_manager
    sub0_repo ---> sub1_repo
    sub0_visibility ---> sub1_visibility
    sub0_atomic ---> sub1_atomic

    sub1_manager -->|"instantiates"| sub1_repo
    sub1_repo -->|"evaluates gates"| sub1_visibility
    sub1_repo -->|"persists via"| sub1_atomic

    classDef default fill:#fff,stroke:#333,stroke-width:1px;
```
*Figure 2: Core server domain services and persistence mapping.*

Sources: [docs/ARCHITECTURE.md:24-28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L24-L28)

---

## Child Pages

For more detailed technical documentation, please refer to the following child pages:

- [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow) — Covers local installation, development scripts (`npm run dev`, `go run ./cmd/worldloom-server`), test suites, and Go module layout.
- [Repository Layout and Monorepo Packages](Repository-Layout-and-Monorepo-Packages) — Detailed breakdown of directories ([go/cmd](https://github.com/reeper316099/Worldloom/blob/main/go/cmd), `go/internal/*`, [apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web), `starter-worlds`) and inter-package dependencies.
- [Go Port: Migration History and Phases](Go-Port-Migration-History-and-Phases) — Documentation on why TypeScript/Electron was replaced by Go/Wails and the migration phases.

Sources: [README.md:20-51](https://github.com/reeper316099/Worldloom/blob/main/README.md#L20-L51), [docs/ARCHITECTURE.md:1-16](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L16)

---
