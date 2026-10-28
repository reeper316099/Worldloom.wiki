<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/jsonstore/src/atomic.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts)
- [packages/jsonstore/src/backup.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts)
- [packages/jsonstore/src/lock.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts)
- [packages/jsonstore/src/watcher.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts)
- [packages/jsonstore/test/jsonstore.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/test/jsonstore.test.ts)
- [packages/wikisyntax/test/wikisyntax.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/test/wikisyntax.test.ts)

</details>



The `packages/jsonstore` package serves as Worldloom's foundational persistence layer. It provides corruption-resistant file storage, typed schema validation, sequential version migrations, atomic writes, per-key asynchronous mutexes, process-level instance locking, external file system watching via Chokidar, rolling backups, full-world zip archives, and transparent encryption hooks. 

---

## 1. Atomic Writes and Deterministic Serialization

To prevent data corruption caused by mid-write interruptions, system crashes, or concurrent I/O, `packages/jsonstore/src/atomic.ts` implements an atomic write strategy based on the "write-to-temporary-file, fsync, and rename" pattern.

When `atomicWrite(file, data, codec)` is invoked:
1. If an optional `Codec` is supplied, the input string or `Uint8Array` is encoded into ciphertext or transformed binary payload [packages/jsonstore/src/atomic.ts:35-36](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L35-L36).
2. The target directory is recursively created using `fs.mkdir` [packages/jsonstore/src/atomic.ts:37-38](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L37-L38).
3. A unique temporary file path is generated within the same directory using the process ID, an incrementing counter, and a `.tmp` suffix [packages/jsonstore/src/atomic.ts:39](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L39).
4. Data is written to the file descriptor, followed by an explicit `fsync` (`fh.sync()`) to flush buffers to non-volatile storage before closing [packages/jsonstore/src/atomic.ts:40-46](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L40-L46).
5. The temporary file is renamed to the destination file path atomically via `fs.rename` [packages/jsonstore/src/atomic.ts:48](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L48).
6. If an operating system error occurs during rename, `retryBusy` handles transient locks (common on Windows with file indexers or antivirus tools encountering error codes `EPERM`, `EBUSY`, `EACCES`) before failing and cleaning up the temporary file [packages/jsonstore/src/atomic.ts:19-30, 47-52](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L19-L30).

For consistent JSON presentation and version control friendliness, `stableStringify` serializes JavaScript objects by recursively sorting object keys alphabetically, filtering out `undefined` values, applying a 2-space indentation, and appending a trailing newline [packages/jsonstore/src/atomic.ts:60-75](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L60-L75).

```mermaid
graph TD
    sub5["NaturalLanguageSpace: Atomic Persistence"]
    sub6["CodeEntitySpace: atomic.ts"]
    
    DataInput[""Input Data or Object""] --> Stable[""stableStringify()""]
    Stable --> CodecCheck{{"Codec Provided?"}}
    CodecCheck -- Yes --> Encode[""codec.encode()""]
    CodecCheck -- No --> RawData[""Raw Buffer/String""]
    Encode --> WriteTmp[""fs.open / writeFile / sync (.tmp)""]
    RawData --> WriteTmp
    WriteTmp --> Rename[""retryBusy(fs.rename)""]
    Rename --> TargetFile[""Target JSON File on Disk""]

    style sub5 fill:none,stroke:none
    style sub6 fill:none,stroke:none
```

**Sources:** `[packages/jsonstore/src/atomic.ts:8-75](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L8-L75)`

---

## 2. Typed JSON Store and Schema Migrations

The `JsonFile<T>` class in `packages/jsonstore/src/store.ts` manages individual JSON documents on disk, integrating Zod schema validation, default generators, versioned schema migrations, and automatic recovery routines [packages/jsonstore/src/store.ts:55-167](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L55-L167).

### Core Operations
* **`load()`**: Acquires a file-level lock, reads the raw file buffer, decodes it via an optional `codec`, parses the JSON text, applies schema version migrations if necessary, validates it against the Zod schema, and caches the result [packages/jsonstore/src/store.ts:67-90](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L67-L90).
* **`parse(text)`**: Validates raw JSON strings without touching disk or cache, returning parsed data or throwing a detailed `JsonStoreError` containing line and position data [packages/jsonstore/src/store.ts:92-108](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L92-L108).
* **`save(data)`**: Validates and serializes the state to disk atomically under a lock [packages/jsonstore/src/store.ts:147-149](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L147-L149).
* **`update(fn)`**: Executes a read-modify-write cycle under the file lock, ensuring concurrent mutations do not race [packages/jsonstore/src/store.ts:151-166](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L151-L166).

### Migration Engine
When files carry an older `schemaVersion`, `migrate()` sequentially invokes registered migration functions from `packages/jsonstore/src/store.ts`, upgrading data structure versions step-by-step until the current target version is reached [packages/jsonstore/src/store.ts:37-47](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L37-L47). If a file's version exceeds the supported version, an error is thrown [packages/jsonstore/src/store.ts:39](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L39).

```mermaid
graph TD
    sub1["NaturalLanguageSpace: JsonStore Workflow"]
    sub2["CodeEntitySpace: store.ts & atomic.ts"]

    LoadCall[""JsonFile.load()""] --> Lock[""withLock(locked(file))""]
    Lock --> ReadDisk[""fs.readFile()""]
    ReadDisk --> Decode[""codec.decode()""]
    Decode --> ParseJSON[""JSON.parse()""]
    ParseJSON --> CheckVersion{{"Schema Version Match?"}}
    CheckVersion -- "Older Version" --> MigrateFn[""migrate()""]
    CheckVersion -- "Current Version" --> ZodParse[""schema.parse()""]
    MigrateFn --> ZodParse
    ZodParse -- "Valid" --> CacheReturn[""Cache & Return""]
    ZodParse -- "Invalid / Corrupt" --> Recover[""recover()""]
    Recover --> Quarantine[""Write .corrupt-* file""]
    Quarantine --> Restore[""restoreLatest() from backupDir""]

    style sub1 fill:none,stroke:none
    style sub2 fill:none,stroke:none
```

**Sources:** `[packages/jsonstore/src/store.ts:10-167](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L10-L167)`

---

## 3. Advisory Locking and Mutexes

Concurrency control in `packages/jsonstore` operates at two levels: asynchronous in-memory mutexes for file operations and process-level advisory locks to prevent multiple desktop app instances from writing to the same world directory simultaneously.

### In-Memory File Mutex (`withLock`)
`withLock(key, fn)` maintains a global map of promise chains (`queues`) indexed by absolute file paths. It serialises asynchronous operations targeting the same file, ensuring that read-modify-write cycles in `JsonFile` never interleave [packages/jsonstore/src/atomic.ts:5-17](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L5-L17).

### Instance Locking (`acquireInstanceLock`)
To prevent data corruption from concurrent Electron instances accessing the same world directory, `acquireInstanceLock(dir)` manages a `.lock` file containing the active process ID [packages/jsonstore/src/lock.ts:14-29](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts#L14-L29). 
* It reads the existing PID from `.lock` [packages/jsonstore/src/lock.ts:18](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts#L18).
* If a live process holds the lock (verified via `process.kill(pid, 0)`), it throws an error indicating another instance is running [packages/jsonstore/src/lock.ts:4-11, 19](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts#L4-L11).
* If the process is dead or the file is missing, it writes the current `process.pid` and returns a cleanup function that removes the lock file upon shutdown [packages/jsonstore/src/lock.ts:20-28](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts#L20-L28).

**Sources:** `[packages/jsonstore/src/atomic.ts:5-17]`, `[packages/jsonstore/src/lock.ts:1-29](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/lock.ts#L1-L29)`

---

## 4. File Watchers

The `watchDir(dir, onEvent)` utility in `packages/jsonstore/src/watcher.ts` wraps `chokidar` to monitor world directories for external file additions, modifications, and deletions [packages/jsonstore/src/watcher.ts:10-18](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts#L10-L18).

Key configuration details:
* **`ignoreInitial: true`**: Suppresses events for pre-existing files when the watcher starts [packages/jsonstore/src/watcher.ts:12](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts#L12).
* **`awaitWriteFinish`**: Stabilizes write events with an 80ms threshold and 20ms polling interval to prevent partial reads while files are being written [packages/jsonstore/src/watcher.ts:13](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts#L13).
* **`ignored` filter**: Automatically filters out temporary write files (`.tmp`), quarantine files (`.corrupt-*`), and rolling backup files (`.bak`) to prevent recursive feedback loops [packages/jsonstore/src/watcher.ts:14](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts#L14).

**Sources:** `[packages/jsonstore/src/watcher.ts:4-18](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/watcher.ts#L4-L18)`

---

## 5. Backup and Recovery

To safeguard against power loss, disk write failures, or application crashes, `packages/jsonstore/src/backup.ts` provides two tiers of redundancy: per-file rolling snapshots and full-directory zip backups.

### Rolling Snapshots (`snapshotFile` & `restoreLatest`)
* `snapshotFile(file, dir, keep)` copies raw file bytes (preserving ciphertext for encrypted files) into a backup directory with a timestamped `.bak` extension [packages/jsonstore/src/backup.ts:10-22](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L10-L22).
* It enforces a rotation limit (`keep`), purging older backup files beyond the configured threshold [packages/jsonstore/src/backup.ts:21](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L21).
* `restoreLatest(dir, base, codec)` scans rolling backups in reverse chronological order, decoding and parsing each candidate until it finds a valid, uncorrupted snapshot to restore [packages/jsonstore/src/backup.ts:24-42](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L24-L42).

### Zip Archives (`zipBackup` & `restoreZip`)
* `zipBackup(srcDir, backupsDir, o)` walks the source directory recursively, compresses files using `fflate` (`zipSync`), records the backup reason in a `.backup-reason` entry, and writes out a timestamped `.zip` archive [packages/jsonstore/src/backup.ts:44-79](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L44-L79).
* It supports throttling via `minAgeMs` (skipping backup creation if the latest backup is too recent) and excludes specified top-level directories [packages/jsonstore/src/backup.ts:55-58, 65-68](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L55-L58).
* `restoreZip(zipFile, destDir)` unzips archives safely, validating target paths against directory traversal attacks before writing files via `atomicWrite` [packages/jsonstore/src/backup.ts:81-90](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L81-L90).

**Sources:** `[packages/jsonstore/src/backup.ts:1-90](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L1-L90)`

---

## 6. Encryption Hooks

The `Codec` interface provides extension points for at-rest encryption across the persistence layer. When configured, `JsonFile` and `atomicWrite` delegate data transformation to the codec:
* `atomicWrite` encodes outgoing payloads before disk writing [packages/jsonstore/src/atomic.ts:35-36](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/atomic.ts#L35-L36).
* `JsonFile.load` decodes raw buffers before JSON parsing [packages/jsonstore/src/store.ts:73](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L73).
* `snapshotFile` preserves raw encrypted bytes directly on disk [packages/jsonstore/src/backup.ts:13](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/backup.ts#L13).

**Sources:** `[packages/jsonstore/src/atomic.ts:35-36]`, `[packages/jsonstore/src/backup.ts:5-34]`, `[packages/jsonstore/src/store.ts:22-23](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/store.ts#L22-L23)`
