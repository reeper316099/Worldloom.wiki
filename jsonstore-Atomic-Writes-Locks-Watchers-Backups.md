# jsonstore: Atomic Writes, Locks, Watchers, Backups

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md)
- [eslint.config.js](https://github.com/reeper316099/Worldloom/blob/main/eslint.config.js)
- [go/internal/server/cryptoworld.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go)
- [package.json](https://github.com/reeper316099/Worldloom/blob/main/package.json)
- [scripts/dev.mjs](https://github.com/reeper316099/Worldloom/blob/main/scripts/dev.mjs)

</details>



## Purpose and Scope
The [go/internal/jsonstore](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore) package serves as Worldloom's foundational persistence layer in the Go backend [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5). It provides corruption-resistant file storage, typed schema handling, atomic writes, per-key asynchronous locks, process-level instance locking, file system watching, rolling backups with quarantine, and transparent encryption codecs (`codec.go`) [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5). This page details the implementation of each component within the storage engine.

---

## 1. Atomic Writes and Platform Shims (`atomic.go`)

To prevent data corruption caused by mid-write interruptions, system crashes, or concurrent I/O, `atomic.go` implements an atomic write strategy based on the "write-to-temporary-file, `fsync`, and rename" pattern [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).

When performing an atomic write:
1. Data is optionally encoded via a `Codec` if encryption or transformation is enabled.
2. Target directories are created recursively as needed.
3. A unique temporary file is written in the same directory.
4. An explicit `fsync` syscall ensures data is flushed to non-volatile storage before closing the file descriptor.
5. The temporary file is renamed to the final destination path atomically.
6. Platform-specific rename and "alive" shims handle transient file locks (frequently encountered on Windows due to antivirus scanners or file indexers locking temporary descriptors).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace: Atomic Persistence Flow"
      node_input["Input Data or Payload"]
      node_codec["Codec Encryption Hook"]
      node_temp["Temporary File (.tmp)"]
      node_fsync["fsync Buffer Flush"]
      node_rename["Atomic File Rename"]
      node_target["Target File on Disk"]
    end

    node_input --> node_codec
    node_codec --> node_temp
    node_temp --> node_fsync
    node_fsync --> node_rename
    node_rename --> node_target

    style node_input fill:none,stroke:none
    style node_codec fill:none,stroke:none
    style node_temp fill:none,stroke:none
    style node_fsync fill:none,stroke:none
    style node_rename fill:none,stroke:none
    style node_target fill:none,stroke:none
```

**Sources:** [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28)

---

## 2. Typed JSON Store (`store.go`)

The `jsonstore` package manages typed JSON persistence, handling structured data serialization and deserialization [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5). 

Key characteristics of the store implementation:
* **Validation & Error Reporting**: Invalid hand edits or corrupted JSON files are never allowed to silently overwrite in-memory state; parsing errors report exact file locations and line numbers [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).
* **Byte-Fidelity**: Saving pages and metadata preserves untouched fields and frontmatter byte-for-byte (retaining formatting, key ordering, and date structures).
* **Integration with Codecs**: Seamlessly wraps serialization with encryption codecs when a world is encrypted [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5).

**Sources:** [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28)

---

## 3. Advisory and Instance Locking (`lock.go`)

Concurrency control in `jsonstore` operates at multiple levels to ensure thread and process safety:
* **Per-Key Mutexes**: Asynchronous locks serialize read-modify-write cycles targeting the same file or resource within the server process.
* **Instance Locking**: Process-level advisory locks prevent multiple Worldloom instances or background workers from concurrently writing to the same world directory, avoiding split-brain scenarios and file corruption [docs/ARCHITECTURE.md:19](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L19), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace: Concurrency Control"
      node_req["Incoming Write Request"]
      node_keylock["Per-Key Mutex Lock"]
      node_instancelock["Process Instance Lock (.lock)"]
      node_execute["Safe Execution"]
    end

    node_req --> node_keylock
    node_keylock --> node_instancelock
    node_instancelock --> node_execute

    style node_req fill:none,stroke:none
    style node_keylock fill:none,stroke:none
    style node_instancelock fill:none,stroke:none
    style node_execute fill:none,stroke:none
```

**Sources:** [docs/ARCHITECTURE.md:19](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L19), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28)

---

## 4. File Watchers (`watcher.go`)

The watcher component monitors world directories for external file system modifications, additions, and deletions [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L26). 
* It triggers incremental reload events (such as updating in-memory maps, alias caches, and search indexes) when files are modified externally [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L26).
* Temporary files (`.tmp`), quarantine logs (`.corrupt-*`), and backup files are filtered out to prevent recursive event loops.

**Sources:** [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L26)

---

## 5. Backups, Rotation, and Quarantine (`backup.go`)

To safeguard user lore against power loss, disk write failures, or malformed manual edits, `jsonstore` implements robust backup and recovery strategies:
* **Rolling Snapshots**: Frequent snapshots are rotated and kept in backup folders [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).
* **Quarantine**: When corrupted JSON or unparseable files are encountered during load operations, they are isolated into `.corrupt-*` quarantine files rather than crashing the runtime or losing user data [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).
* **Restoration**: The store can restore latest valid states from rolling backups or full zip archives [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28).

```mermaid
graph TD
    subgraph "NaturalLanguageSpace: Backup & Quarantine Pipeline"
      node_read["Read File Operation"]
      node_check{{"Parse Successful?"}}
      node_success["Load into Memory"]
      node_quarantine["Quarantine to .corrupt-* File"]
      node_restore["Restore Latest Snapshot (.bak)"]
    end

    node_read --> node_check
    node_check -- "Yes" --> node_success
    node_check -- "No" --> node_quarantine
    node_quarantine --> node_restore
    node_restore --> node_success

    style node_read fill:none,stroke:none
    style node_check fill:none,stroke:none
    style node_success fill:none,stroke:none
    style node_quarantine fill:none,stroke:none
    style node_restore fill:none,stroke:none
```

**Sources:** [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L28)

---

## 6. Encryption Hooks (`codec.go`)

The encryption codec layer hooks directly into `jsonstore` persistence operations to provide transparent at-rest encryption [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5).
* When a world is encrypted with a user passphrase (via `cryptoworld.go` and AES-256-GCM), `codec.go` intercepts data payloads during serialization and deserialization [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [go/internal/server/cryptoworld.go:1-170](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L1-L170).
* Raw encrypted bytes are stored on disk, while unencrypted plaintexts remain exclusively in memory during active unlocking sessions.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace: Encryption Codec Integration"
      node_plain["Plaintext Data / Page Object"]
      node_codec["Codec Encode / Decode Hook [codec.go]"]
      node_cipher["Encrypted Ciphertext on Disk"]
    end

    node_plain --> node_codec
    node_codec --> node_cipher

    style node_plain fill:none,stroke:none
    style node_codec fill:none,stroke:none
    style node_cipher fill:none,stroke:none
```

**Sources:** [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Worldloom/blob/main/docs/ARCHITECTURE.md#L5), [go/internal/server/cryptoworld.go:1-170](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L1-L170)

---
