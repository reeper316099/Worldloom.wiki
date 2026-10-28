<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts)
- [packages/shared/src/schemas.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts)
- [packages/wikisyntax/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/index.ts)

</details>



The storage and shared data layer forms the foundation of Worldloom's local-first architecture. It is split into two primary packages: `packages/jsonstore`, which handles low-level persistence, atomic file operations, advisory locking, file watching, backups, and encryption codecs; and `packages/shared`, which establishes the canonical Zod data models and field type definitions utilized uniformly by the server, desktop shell, and web frontend.

Sources: [`packages/jsonstore/src/index.ts:1-7`](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts#L1-L7), [`packages/shared/src/schemas.ts:1-195`](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L1-L195)

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]
    
    sub0_1["Atomic File Persistence"] --> sub1_1["atomic.ts"]
    sub0_2["Advisory File Locking"] --> sub1_2["lock.ts"]
    sub0_3["Directory Watcher"] --> sub1_3["watcher.ts"]
    sub0_4["Backup Rotation"] --> sub1_4["backup.ts"]
    sub0_5["Encryption Codec"] --> sub1_5["codec.ts"]
    sub0_6["Typed JSON Store"] --> sub1_6["store.ts"]

    style sub0 fill:#f9f,stroke:#333,stroke-width:2px
    style sub1 fill:#bbf,stroke:#333,stroke-width:2px
```

Sources: [`packages/jsonstore/src/index.ts:1-7`](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts#L1-L7)

---

## 6.1. jsonstore: Atomic Writes, Locks, Watchers, Backups

The `packages/jsonstore` package isolates all filesystem interactions into safe, concurrent-resistant primitives. It prevents data corruption during sudden power loss or concurrent process writes through write-temp-and-rename mechanics, coordinates multi-process access via advisory locking, detects external file modifications using a `chokidar` wrapper, maintains rotating historical backups, and transparently handles at-rest encryption codecs.

For details, see [jsonstore: Atomic Writes, Locks, Watchers, Backups](jsonstore-Atomic-Writes-Locks-Watchers-Backups).

Sources: [`packages/jsonstore/src/index.ts:1-7`](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/index.ts#L1-L7)

---

## 6.2. Shared Schemas and Field Types

The `packages/shared` package defines the universal type contracts and validation rules for Worldloom worlds, pages, entity types, timelines, and progression systems. Built on top of `zod`, these schemas ensure strict type safety across the Fastify backend and React frontend. It also defines custom field types ranging from primitives to relational pointers and spoiler-gated attributes.

For details, see [Shared Schemas and Field Types](Shared-Schemas-and-Field-Types).

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]

    sub0_1["World Settings Model"] --> sub1_1["WorldSchema"]
    sub0_2["Page Metadata Model"] --> sub1_2["PageMetaSchema"]
    sub0_3["Entity Type Definition"] --> sub1_3["EntityTypeSchema"]
    sub0_4["Progress & Visibility"] --> sub1_4["ProgressSchema & RevealSchema"]
    sub0_5["Relation Mapping"] --> sub1_5["RelationSchema"]
    sub0_6["Field Definitions"] --> sub1_6["FieldDefSchema & FieldTypes"]

    style sub0 fill:#f9f,stroke:#333,stroke-width:2px
    style sub1 fill:#bbf,stroke:#333,stroke-width:2px
```

Sources: [`packages/shared/src/schemas.ts:7-195`](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/schemas.ts#L7-L195)
