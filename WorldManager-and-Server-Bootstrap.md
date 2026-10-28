<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/server/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/index.ts)
- [packages/server/src/main.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts)
- [packages/server/src/manager.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts)
- [packages/server/test/api.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/api.test.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/index.ts)

</details>



## 1. Purpose and Scope

This page documents the server-side bootstrap sequence and core lifecycle management of Worldloom, implemented primarily in `packages/server/src/manager.ts`, `packages/server/src/main.ts`, and `packages/server/src/index.ts` [packages/server/src/manager.ts:1-16, packages/server/src/main.ts:1-29, packages/server/src/index.ts:1-6](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts#L1-L16). 

The scope covers:
- Data directory resolution across operating systems and custom environment variables.
- Cryptographic token generation and process single-instance locking.
- Entrypoints (`main.ts`, development runners, and library entrypoints via `index.ts`).
- `WorldManager` world discovery, unlocking, in-memory caching, concurrent request handling (`opening` maps), and lifecycle management.

---

## 2. Data Directory Resolution and Application Bootstrap

### Data Directory (`defaultDataDir`)
Worldloom resolves its local application data directory based on platform conventions or an explicit environment variable (`WORLDLOOM_DATA_DIR`) [packages/shared/src/constants.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/shared/src/constants.ts). The resolution order implemented in `defaultDataDir()` is:
1. `process.env.WORLDLOOM_DATA_DIR` (if set) [packages/server/src/manager.ts:33-34].
2. Windows: `%APPDATA%\Worldloom` (falling back to `AppData/Roaming` under the user home directory) [packages/server/src/manager.ts:35-36].
3. macOS: `~/Library/Application Support/Worldloom` [packages/server/src/manager.ts:37].
4. Linux/Other: `$XDG_CONFIG_HOME/Worldloom` (falling back to `~/.config/Worldloom`) [packages/server/src/manager.ts:38].

### Server Bootstrap & Single-Instance Lock
The server entrypoint (`startServer` in `main.ts`) ensures that only one instance of Worldloom accesses a given data directory concurrently by acquiring an advisory instance lock via `@worldloom/jsonstore` [packages/server/src/main.ts:7-10]. It then instantiates and initializes `WorldManager`, binds a cryptographically secure bearer token (`crypto.randomBytes(24)`), attaches the Fastify application instance (`buildApp`), and listens on an ephemeral or specified loopback port (`127.0.0.1`) [packages/server/src/main.ts:7-14].

```mermaid
graph TD
    subcode ["Code Entity Space"]
    main ["main.ts: startServer()"]
    lock ["@worldloom/jsonstore: acquireInstanceLock()"]
    manager ["manager.ts: WorldManager.init()"]
    app ["app.ts: buildApp()"]
    listen ["Fastify: app.listen()"]
    
    main --> lock
    lock --> manager
    manager --> app
    app --> listen
    end

    style main stroke:#333,stroke-width:2px
    style lock stroke:#333,stroke-width:2px
    style manager stroke:#333,stroke-width:2px
    style app stroke:#333,stroke-width:2px
    style listen stroke:#333,stroke-width:2px
```

*Sources: [packages/server/src/main.ts:7-24](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts#L7-L24), [packages/server/src/manager.ts:33-66](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts#L33-L66) *

---

## 3. WorldManager Architecture and Lifecycle

`WorldManager` acts as the orchestrator for all discovered worlds stored under the `worlds/` subdirectory of the data directory. It handles configuration persistence (`settings.json`), world creation, dynamic loading, and cryptographic unlocking.

### Core Fields and State Structures
`WorldManager` maintains several internal maps to coordinate concurrent access and security states [packages/server/src/manager.ts:41-88]:
- `repos`: A `Map<string, WorldRepo>` caching active repository instances by slug.
- `opening`: A `Map<string, Promise<WorldRepo>>` tracking in-flight world loading promises to prevent duplicate initialization races.
- `keys`: A `Map<string, Buffer>` holding decrypted symmetric data keys in memory only (never written to disk in plain text).
- `failed`: A tracking map for failed unlock/auth attempts.

```mermaid
graph TD
    subcode ["Code Entity Space"]
    req ["API Request for World"]
    get ["WorldManager.get(slug)"]
    checkRepo ["repos.has(slug)?"]
    checkOpening ["opening.has(slug)?"]
    loadMeta ["readCryptoMeta(dir)"]
    checkLocked ["keys.has(slug)?"]
    initRepo ["new WorldRepo().open()"]
    cacheRepo ["repos.set(slug, repo)"]

    req --> get
    get --> checkRepo
    checkRepo -- Yes --> returnHit["Return WorldRepo"]
    checkRepo -- No --> checkOpening
    checkOpening -- Yes --> awaitPromise["Await In-Flight Promise"]
    checkOpening -- No --> loadMeta
    loadMeta --> checkLocked
    checkLocked -- Locked & Missing Key --> throwErr["Throw 423 Locked"]
    checkLocked -- Unlocked / Plain --> initRepo
    initRepo --> cacheRepo
    cacheRepo --> returnHit
    end

    style req stroke:#333,stroke-width:2px
    style get stroke:#333,stroke-width:2px
    style checkRepo stroke:#333,stroke-width:2px
    style checkOpening stroke:#333,stroke-width:2px
    style loadMeta stroke:#333,stroke-width:2px
    style checkLocked stroke:#333,stroke-width:2px
    style initRepo stroke:#333,stroke-width:2px
    style cacheRepo stroke:#333,stroke-width:2px
```

*Sources: [packages/server/src/manager.ts:41-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts#L41-L121) *

### World Discovery and Slugs
`WorldManager.slugs()` scans the `worlds/` directory, checking for directories that contain a valid `world.json` file, and returns a sorted array of valid world slugs [packages/server/src/manager.ts:70-83]. 

### Unlocking and Encryption Lifecycle
When an encrypted world is accessed via `WorldManager.get(slug)`:
1. `readCryptoMeta(dir)` reads the cryptographic envelope parameters (`CRYPTO_FILE`) [packages/server/src/manager.ts:106].
2. If encryption metadata exists but the manager's memory does not contain the decrypted key (`this.keys.get(slug)`), the world throws an HTTP `423 Locked` error (`ApiError(423, 'locked', ...)`) [packages/server/src/manager.ts:108-110].
3. Unlocking requires a separate endpoint call that verifies the passphrase, unwraps the master key, and stores the buffer in `this.keys` before subsequent `get()` calls succeed [packages/server/src/manager.ts:85].

---

## 4. Settings and Configuration Schema

Global user configurations are stored in `config/settings.json` and managed via `JsonFile` backed by the `SettingsSchema` Zod model [packages/server/src/manager.ts:17-31, 51-53]. 

| Setting Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `theme` | `enum` | `'dark'` | UI color theme (`dark`, `light`, `system`) [packages/server/src/manager.ts:19]. |
| `density` | `enum` | `'comfortable'` | Interface layout spacing (`comfortable`, `compact`) [packages/server/src/manager.ts:20]. |
| `hideTitles` | `boolean` | `false` | Global spoiler gating option for unrevealed page titles [packages/server/src/manager.ts:21]. |
| `blurStrength` | `number` | `8` | Blur intensity (0–40px) applied to redacted spoiler content [packages/server/src/manager.ts:22]. |
| `hideImages` | `boolean` | `true` | Whether unrevealed asset images are blurred or hidden [packages/server/src/manager.ts:23]. |
| `deviceId` | `string` | *(random hex)* | Unique installation identifier used in sync bundles [packages/server/src/manager.ts:26]. |
| `autoLockMinutes` | `number` | `0` | Auto-lock timeout for encrypted worlds in idle minutes (0 = never) [packages/server/src/manager.ts:27]. |
| `vimMode` | `boolean` | `false` | CodeMirror editor keybinding mode [packages/server/src/manager.ts:28]. |

*Sources: [packages/server/src/manager.ts:17-31](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts#L17-L31) *

---

## 5. Module Entrypoints and API Summary

The server package exposes its public API surface through `packages/server/src/index.ts` [packages/server/src/index.ts:1-6]:
- `buildApp`: Assembles the Fastify server instance, registers plugins, authentication hooks, and API routes [packages/server/src/index.ts:1].
- `WorldManager`: Manages world repositories, directory resolution, and global settings [packages/server/src/index.ts:2].
- `startServer`: Main execution bootstrap routine for launching the listener and handling process signals [packages/server/src/index.ts:3].
- `WorldRepo`: Direct repository handle for file storage, indexing, and transactional operations [packages/server/src/index.ts:4].

*Sources: [packages/server/src/index.ts:1-5](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/index.ts#L1-L5), [packages/server/src/main.ts:7-24](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/main.ts#L7-L24), [packages/server/src/manager.ts:41-121](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/manager.ts#L41-L121)*
