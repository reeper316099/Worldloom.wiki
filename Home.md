<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/reeper316099/Worldloom/blob/main/.gitignore)
- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/adhoc-sign.cjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/adhoc-sign.cjs)

</details>



Worldloom is a local-first desktop wiki builder designed for deep fictional lore, web novels, anime canons, and TTRPG campaigns [README.md:1-3](https://github.com/reeper316099/Worldloom/blob/main/README.md#L1-L3). It combines traditional wiki mechanics with multi-continuity canon handling [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5), granular server-side spoiler protection [README.md:6](https://github.com/reeper316099/Worldloom/blob/main/README.md#L6), and rich visual lore tools [README.md:8](https://github.com/reeper316099/Worldloom/blob/main/README.md#L8) while maintaining strict privacy and zero cloud dependencies [README.md:9](https://github.com/reeper316099/Worldloom/blob/main/README.md#L9).

This parent page provides a high-level summary of the system's architecture, core concepts, and monorepo structure. For detailed installation guides, development workflows, or repository breakdowns, see the child pages:
- [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow)
- [Repository Layout and Monorepo Packages](Repository-Layout-and-Monorepo-Packages)

Sources: [README.md:1-10](https://github.com/reeper316099/Worldloom/blob/main/README.md#L1-L10), [docs/ARCHITECTURE.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L12)

---

## High-Level Architecture

Worldloom is structured as an Electron desktop shell wrapping a local Fastify backend and a React single-page application (SPA), persisting all data as plain Markdown and JSON files in the user's local application data directory [docs/ARCHITECTURE.md:4-9](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L4-L9). 

The runtime lifecycle starts in `apps/desktop/src/desktop.ts`, which acquires a single-instance lock, resolves the data directory, and initializes the Fastify API server in-process on an ephemeral port (`127.0.0.1`) with a cryptographically secure random bearer token [docs/ARCHITECTURE.md:15](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L15). The React frontend (`apps/web`) is served from the same local origin with a strict Content Security Policy (CSP), communicating via REST endpoints and Server-Sent Events (SSE) for incremental change notifications [docs/ARCHITECTURE.md:15-17](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L15-L17).

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]
    
    sub0_desktop["Electron Shell"] ---> sub1_desktop["apps/desktop/src/desktop.ts"]
    sub0_server["Fastify Server"] ---> sub1_server["packages/server/src/app.ts"]
    sub0_storage["World Storage Engine"] ---> sub1_storage["packages/jsonstore/src/store.ts"]
    sub0_ui["React Frontend"] ---> sub1_ui["apps/web/src/App.tsx"]

    sub1_desktop -->|spawns in-process| sub1_server
    sub1_server -->|reads/writes| sub1_storage
    sub1_ui -->|HTTP/SSE + Bearer Token| sub1_server

    classDef default fill:#fff,stroke:#333,stroke-width:1px;
```
*Figure 1: High-level architectural mapping from system components to code entry points.*

Sources: [docs/ARCHITECTURE.md:14-18](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L14-L18)

---

## Key Concepts and Data Flow

Worldloom organizes user-generated lore into distinct worlds managed by `WorldManager` (`packages/server/src/manager.ts`) and queried via `WorldRepo` (`packages/server/src/repo.ts`) [docs/ARCHITECTURE.md:20-21](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L20-L21). Key functional pillars include:
- **Multi-Continuity Canon**: A single entity page can maintain different truths across alternate timelines or media adaptations (e.g., Web Novel vs. Anime) backed by citation markers [README.md:5](https://github.com/reeper316099/Worldloom/blob/main/README.md#L5).
- **Server-Side Spoiler Gating**: Viewer contexts, progression tracking, arcs, and checkpoints dynamically redact or filter restricted content across all search indexes, relationship graphs, and API export paths [README.md:6](https://github.com/reeper316099/Worldloom/blob/main/README.md#L6), [docs/ARCHITECTURE.md:22](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L22) (see [Spoiler Gating & Security Model](Spoiler-Gating-and-Security-Model)).
- **Atomic File Storage**: All pages, relations, timelines, and entity types are stored as human-editable Markdown and JSON files protected by atomic write cycles (`tmp → fsync → rename`) and per-key advisory locking via `packages/jsonstore` [docs/ARCHITECTURE.md:23](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L23) (see [Storage Layer (packages/jsonstore & shared)](Storage-Layer-packages-jsonstore-and-shared)).

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]

    sub0_manager["World Manager"] ---> sub1_manager["packages/server/src/manager.ts"]
    sub0_repo["World Repository"] ---> sub1_repo["packages/server/src/repo.ts"]
    sub0_visibility["Spoiler Evaluator"] ---> sub1_visibility["packages/server/src/visibility.ts"]
    sub0_atomic["Atomic JSON Store"] ---> sub1_atomic["packages/jsonstore/src/atomic.ts"]

    sub1_manager -->|instantiates| sub1_repo
    sub1_repo -->|evaluates gates| sub1_visibility
    sub1_repo -->|persists via| sub1_atomic

    classDef default fill:#fff,stroke:#333,stroke-width:1px;
```
*Figure 2: Core server domain services and persistence mapping.*

Sources: [docs/ARCHITECTURE.md:20-23](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L20-L23)

---

## Child Pages

For more detailed technical documentation, please refer to the following child pages:

- [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow) — Covers local installation, development scripts (`npm run dev`, `npm start`), test suites, and workspace configuration.
- [Repository Layout and Monorepo Packages](Repository-Layout-and-Monorepo-Packages) — Detailed breakdown of monorepo directories (`apps/desktop`, `apps/web`, `packages/*`, `starter-worlds`) and inter-package dependencies.

Sources: [package.json:6-9](https://github.com/reeper316099/Worldloom/blob/main/package.json#L6-L9), [docs/ARCHITECTURE.md:1-12](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L1-L12)

---

## All pages

  - [Getting Started & Development Workflow](Getting-Started-and-Development-Workflow)
  - [Repository Layout and Monorepo Packages](Repository-Layout-and-Monorepo-Packages)
- [Server & API Layer](Server-and-API-Layer)
  - [HTTP API Surface (buildApp Routes)](HTTP-API-Surface-buildApp-Routes)
  - [WorldManager and Server Bootstrap](WorldManager-and-Server-Bootstrap)
  - [WorldRepo: Storage, Indexing and Transactions](WorldRepo-Storage-Indexing-and-Transactions)
    - [Page Files and Data Format](Page-Files-and-Data-Format)
    - [Search, Search Suggestions, and Infoboxes](Search-Search-Suggestions-and-Infoboxes)
  - [Visual Tools Backend (Graph, Tree, Timeline, Tiers, Boards)](Visual-Tools-Backend-Graph-Tree-Timeline-Tiers-Boards)
  - [Import, Export and Transfer](Import-Export-and-Transfer)
- [Spoiler Gating & Security Model](Spoiler-Gating-and-Security-Model)
  - [Visibility, Progress and Reveals](Visibility-Progress-and-Reveals)
  - [Leak Testing and Enforcement](Leak-Testing-and-Enforcement)
  - [World Encryption and At-Rest Security](World-Encryption-and-At-Rest-Security)
- [Wiki Syntax Engine](Wiki-Syntax-Engine)
  - [Rendering Pipeline and Directives](Rendering-Pipeline-and-Directives)
  - [Links, Sections and Claims Extraction](Links-Sections-and-Claims-Extraction)
- [Web UI (apps/web)](Web-UI-apps-web)
  - [App Shell, Routing and API Client](App-Shell-Routing-and-API-Client)
  - [Reading and Editing Screens](Reading-and-Editing-Screens)
  - [Visual Lore Screens](Visual-Lore-Screens)
  - [Shared Components and Overlays](Shared-Components-and-Overlays)
- [Storage Layer (packages/jsonstore & shared)](Storage-Layer-packages-jsonstore-and-shared)
  - [jsonstore: Atomic Writes, Locks, Watchers, Backups](jsonstore-Atomic-Writes-Locks-Watchers-Backups)
  - [Shared Schemas and Field Types](Shared-Schemas-and-Field-Types)
- [Sync, Integrations and Starter Content](Sync-Integrations-and-Starter-Content)
  - [Bundles and Three-Way Folder Sync](Bundles-and-Three-Way-Folder-Sync)
  - [Lorekeeper Progress Link](Lorekeeper-Progress-Link)
  - [Starter Worlds and Type Packs](Starter-Worlds-and-Type-Packs)
    - [The Ashen Ascent (Demo World)](The-Ashen-Ascent-Demo-World)
    - [Gloamreach Campaign (TTRPG Starter)](Gloamreach-Campaign-TTRPG-Starter)
- [Desktop App, Build and Release](Desktop-App-Build-and-Release)
  - [Electron Shell and Build Scripts](Electron-Shell-and-Build-Scripts)
  - [CI/CD and Installer Distribution](CI-CD-and-Installer-Distribution)
- [Testing & Quality](Testing-and-Quality)
  - [Server and Package Unit/API Tests](Server-and-Package-Unit-API-Tests)
  - [End-to-End Tests (Playwright + Electron)](End-to-End-Tests-Playwright-Plus-Electron)
  - [Performance Budgets](Performance-Budgets)
- [Glossary](Glossary)

---

> **About this wiki.** These pages were generated by [DeepWiki](https://deepwiki.com/reeper316099/Worldloom) from the repository and may lag behind the code or contain mistakes. The files in [`docs/`](https://github.com/reeper316099/Worldloom/tree/main/docs) are the maintained documentation. Line references (e.g. `README.md:1-3`) point at the current `main` branch and may have drifted.
