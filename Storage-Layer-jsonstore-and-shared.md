# Storage Layer (jsonstore & shared)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/shared/schemas.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go)

</details>



The storage and shared data layer forms the foundation of Worldloom's local-first architecture in Go. It is split into two primary internal packages: [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore), which handles low-level persistence, atomic file operations, advisory locking, file watching, backups, and encryption codecs; and [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared), which establishes canonical data models and field type definitions utilized uniformly by the Go server and frontend.

Sources: [go/internal/jsonstore/atomic.go:1-20](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/atomic.go#L1-L20), [go/internal/shared/schemas.go:1-57](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L1-L57)

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]
    
    sub0_1["Atomic File Persistence"] --> sub1_1["atomic.go"]
    sub0_2["Advisory File Locking"] --> sub1_2["lock.go"]
    sub0_3["Directory Watcher"] --> sub1_3["watcher.go"]
    sub0_4["Backup Rotation"] --> sub1_4["backup.go"]
    sub0_5["Encryption Codec"] --> sub1_5["codec.go"]
    sub0_6["Typed JSON Store"] --> sub1_6["store.go"]
```

Sources: [go/internal/jsonstore/atomic.go:1-50](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/atomic.go#L1-L50), [go/internal/jsonstore/lock.go:1-40](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/lock.go#L1-L40)

---

## 6.1. jsonstore: Atomic Writes, Locks, Watchers, Backups

The [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore) package isolates all filesystem interactions into safe, concurrent-resistant primitives. It prevents data corruption during sudden power loss or concurrent process writes through write-temp-fsync-rename mechanics, coordinates multi-process access via advisory locking, detects external file modifications via watchers, maintains rotating historical backups, and transparently handles at-rest encryption codecs.

For details, see [jsonstore: Atomic Writes, Locks, Watchers, Backups](jsonstore-Atomic-Writes-Locks-Watchers-Backups).

Sources: [go/internal/jsonstore/atomic.go:1-60](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/atomic.go#L1-L60), [go/internal/jsonstore/backup.go:1-50](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/backup.go#L1-L50)

---

## 6.2. Shared Schemas and Field Types

The [go/internal/shared](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared) package defines the universal type contracts and validation rules for Worldloom worlds, pages, entity types, timelines, and progression systems. Built with robust Go structs and validation hooks, these models ensure strict type safety across the server backend. It also defines custom field types, slug verification, and spoiler-gated attributes.

For details, see [Shared Schemas and Field Types](Shared-Schemas-and-Field-Types).

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]

    sub0_1["World & Page Models"] --> sub1_1["schemas.go"]
    sub0_2["Field Type Coercion"] --> sub1_2["fields.go"]
    sub0_3["Slug Verification"] --> sub1_3["slug.go"]
    sub0_4["Spoiler Reveals"] --> sub1_4["reveal.go"]
    sub0_5["Constants & Limits"] --> sub1_5["constants.go"]
```

Sources: [go/internal/shared/schemas.go:50-100](https://github.com/reeper316099/Worldloom/blob/main/go/internal/shared/schemas.go#L50-L100)

---
