# WorldManager and Server Bootstrap

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/cmd/worldloom-server/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go)
- [go/internal/server/data.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go)
- [go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go)
- [go/internal/server/pagefile.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/pagefile.go)
- [go/internal/server/starters.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters.go)

</details>



## 1. Purpose and Scope

This page documents the server-side bootstrap sequence, command-line interface entrypoint, data directory resolution, and core lifecycle management of Worldloom, implemented in Go within [go/cmd/worldloom-server/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go) and [go/internal/server/manager.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go) [go/cmd/worldloom-server/main.go:1-82](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L1-L82), [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123). 

The scope covers:
- Command-line flags and server entrypoint configuration ([go/cmd/worldloom-server/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go)).
- Process single-instance locking and cryptographic bearer token generation.
- Cross-platform data directory resolution (`DefaultDataDir`).
- `WorldManager` orchestration, world discovery (`Slugs`), settings management, and live event subscriptions.
- Embedded static data (`data.go`) and starter world installation routines (`starters.go`).

---

## 2. Server Bootstrap and CLI Flags (`cmd/worldloom-server/main.go`)

The server entrypoint runs the Worldloom API on a loopback port and outputs a JSON status object (`{"port":N,"token":"…"}`) to standard output once it is ready to accept connections [go/cmd/worldloom-server/main.go:1-2](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L1-L2), [go/cmd/worldloom-server/main.go:65-66](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L65-L66).

### Command-Line Flags
The `main()` function defines and parses several flags configured via the standard `flag` library [go/cmd/worldloom-server/main.go:26-33](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L26-L33):
- `-data`: Specifies the path to the application data folder (defaults to `DefaultDataDir()`) [go/cmd/worldloom-server/main.go:26](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L26).
- `-port`: The TCP port on `127.0.0.1` (0 selects any free port) [go/cmd/worldloom-server/main.go:27](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L27).
- `-token`: An explicit API bearer token (if empty, a random cryptographic token is generated) [go/cmd/worldloom-server/main.go:28](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L28).
- `-static`: Directory containing the built web UI to serve (defaults to the Go-embedded UI asset bundle) [go/cmd/worldloom-server/main.go:29](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L29).
- `-starters`: Directory containing bundled starter worlds [go/cmd/worldloom-server/main.go:30](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L30).
- `-watch`: Enables or disables file-system watching for external world edits (default `true`) [go/cmd/worldloom-server/main.go:31](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L31).
- `-log`: Enables JSON-formatted request logging to standard error when set or when `WORLDLOOM_LOG` is present [go/cmd/worldloom-server/main.go:32](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L32).

### Instance Locking and Token Generation
Before initializing data stores, the bootstrap sequence acquires an advisory instance lock on the data directory via `jsonstore.AcquireInstanceLock(*data)` to prevent concurrent data corruption [go/cmd/worldloom-server/main.go:35-39](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L35-L39). If no token is provided via flags, 24 cryptographically secure random bytes are generated and encoded as a hex string [go/cmd/worldloom-server/main.go:44-48](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L44-L48).

```mermaid
graph TD
    subgraph subcode["Code Entity Space"]
    main["main.go: main()"]
    flag["flag.Parse()"]
    lock["jsonstore.AcquireInstanceLock()"]
    manager["server.NewWorldManager()"]
    token["crypto/rand Token Generation"]
    listen["net.Listen() & srv.Serve()"]
    
    main --> flag
    flag --> lock
    lock --> manager
    manager --> token
    token --> listen
    end

    style main stroke:#333,stroke-width:2px
    style flag stroke:#333,stroke-width:2px
    style lock stroke:#333,stroke-width:2px
    style manager stroke:#333,stroke-width:2px
    style token stroke:#333,stroke-width:2px
    style listen stroke:#333,stroke-width:2px
```

*Sources: [go/cmd/worldloom-server/main.go:25-66](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/worldloom-server/main.go#L25-L66)*

---

## 3. Data Directory Resolution (`DefaultDataDir`)

Worldloom resolves its local application data directory based on standard platform conventions or the `WORLDLOOM_DATA_DIR` environment variable [go/internal/server/manager.go:73-93](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L73-L93). 

The resolution order implemented in `DefaultDataDir()` is:
1. `WORLDLOOM_DATA_DIR` environment variable (if set and non-empty, converted to an absolute path) [go/internal/server/manager.go:75-78](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L75-L78).
2. Windows: `%APPDATA%\Worldloom` (falling back to `AppData/Roaming` under the user home directory) [go/internal/server/manager.go:81-85](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L81-L85).
3. macOS: `~/Library/Application Support/Worldloom` [go/internal/server/manager.go:86-87](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L86-L87).
4. Linux/Other: `$XDG_CONFIG_HOME/Worldloom` (falling back to `~/.config/Worldloom`) [go/internal/server/manager.go:89-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L89-L92).

*Sources: [go/internal/server/manager.go:73-93](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L73-L93)*

---

## 4. WorldManager Architecture and Lifecycle (`manager.go`)

`WorldManager` acts as the orchestrator for all discovered worlds stored under the `worlds/` subdirectory of the data folder. It manages global settings, world repositories, encryption keys, and live event distribution [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123).

### Core Struct Fields
The `WorldManager` struct holds references to configuration files and synchronization maps [go/internal/server/manager.go:103-123](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L123):
- `DataDir` and `StarterDir`: File system paths for data storage and templates [go/internal/server/manager.go:104-105](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L104-L105).
- `Settings`: A `jsonstore.JSONFile[Settings]` instance wrapping `config/settings.json` [go/internal/server/manager.go:109](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L109).
- `repos`: A map caching active `WorldRepo` instances by world slug [go/internal/server/manager.go:115](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L115).
- `keys`: A map storing decrypted symmetric data keys in memory only [go/internal/server/manager.go:116](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L116).
- `subs`: Subscription registry for broadcasting live events (`Emit` / `Subscribe`) [go/internal/server/manager.go:118-119](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L118-L119).

```mermaid
graph TD
    subgraph subcode["Code Entity Space"]
    init["WorldManager.Init()"]
    mkdir["os.MkdirAll(worldsDir)"]
    loadSettings["Settings.Load()"]
    folders["initFolders()"]
    autolock["go autoLockLoop()"]
    backup["launchBackup goroutine"]

    init --> mkdir
    mkdir --> loadSettings
    loadSettings --> folders
    folders --> autolock
    autolock --> backup
    end

    style init stroke:#333,stroke-width:2px
    style mkdir stroke:#333,stroke-width:2px
    style loadSettings stroke:#333,stroke-width:2px
    style folders stroke:#333,stroke-width:2px
    style autolock stroke:#333,stroke-width:2px
    style backup stroke:#333,stroke-width:2px
```

*Sources: [go/internal/server/manager.go:139-168](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L139-L168)*

### World Discovery and Slugs
`WorldManager.Slugs()` scans the `worlds/` directory, identifying subdirectories that contain a valid `world.json` configuration file, and returns a sorted slice of strings representing available world slugs [go/internal/server/manager.go:203-215](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L203-L215).

*Sources: [go/internal/server/manager.go:103-215](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L103-L215)*

---

## 5. Settings and Configuration Schema

Global application preferences are managed through the `Settings` struct and stored atomically in `config/settings.json` [go/internal/server/manager.go:23-34](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L23-L34), [go/internal/server/manager.go:129-130](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L129-L130).

| Setting Field | Go Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `schemaVersion` | `float64` | `1` | Configuration schema version [go/internal/server/manager.go:24](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L24). |
| `theme` | `string` | `"dark"` | UI color theme (`dark`, `light`, `system`) [go/internal/server/manager.go:25](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L25), [go/internal/server/manager.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L41). |
| `density` | `string` | `"comfortable"` | Interface spacing (`comfortable`, `compact`) [go/internal/server/manager.go:26](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L26), [go/internal/server/manager.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L41). |
| `hideTitles` | `bool` | `false` | Global spoiler gating option for unrevealed page titles [go/internal/server/manager.go:27](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L27). |
| `blurStrength` | `float64` | `8` | Blur intensity (0–40px) applied to redacted spoiler content [go/internal/server/manager.go:28](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L28), [go/internal/server/manager.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L41). |
| `hideImages` | `bool` | `true` | Whether unrevealed asset images are blurred or hidden [go/internal/server/manager.go:29](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L29), [go/internal/server/manager.go:41](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L41). |
| `deviceId` | `string` | *(random hex)* | Unique installation identifier used in sync bundles [go/internal/server/manager.go:30](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L30), [go/internal/server/manager.go:147](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L147). |
| `autoLockMinutes` | `float64` | `0` | Auto-lock timeout for encrypted worlds in idle minutes (0 = never) [go/internal/server/manager.go:31](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L31). |
| `vimMode` | `bool` | `false` | Editor keybinding mode [go/internal/server/manager.go:32](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L32). |

Validation is performed via `Settings.Validate()`, enforcing strict enum matching on themes and density parameters as well as numeric range limits on blur strength and timeout intervals [go/internal/server/manager.go:58-71](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L58-L71).

*Sources: [go/internal/server/manager.go:23-71](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L23-L71), [go/internal/server/manager.go:129-152](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/manager.go#L129-L152)*

---

## 6. Built-in Data and Starter World Installation (`data.go`, `starters.go`)

### Embedded Data (`data.go`)
Worldloom embeds type packs and default entity types directly into the binary using Go's `embed` directive [go/internal/server/data.go:3-16](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L3-L16):
- `packsJSON`: Embedded from `data/packs.json`, parsed into `BuiltinPacks` (`map[string]shared.TypePack`) [go/internal/server/data.go:11-12](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L11-L12), [go/internal/server/data.go:18-28](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L18-L28).
- `defaultTypesJSON`: Embedded from `data/default-types.json`, providing `DefaultEntityTypes()` for worlds initialized without an explicit pack [go/internal/server/data.go:14-15](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L14-L15), [go/internal/server/data.go:41-50](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L41-L50).

### Starter Worlds (`starters.go`)
`starters.go` handles discovery and installation of template worlds shipped with the distribution:
- `listStarters()` scans the starter directory, parses each starter's `world.json`, counts markdown pages (excluding iCloud duplicates), and returns summary metadata [go/internal/server/starters.go:34-52](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters.go#L34-L52).
- `installStarter()` validates starter IDs, resolves unique destination slugs if a name collision occurs, copies files recursively via `copyDir()`, and updates the world slug and creation timestamp in `world.json` [go/internal/server/starters.go:89-117](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters.go#L89-L117).

*Sources: [go/internal/server/data.go:1-50](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go#L1-L50), [go/internal/server/starters.go:15-117](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/starters.go#L15-L117)*

---
