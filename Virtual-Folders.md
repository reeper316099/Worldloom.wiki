# Virtual Folders

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/phase-5-folders.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md)
- [go/internal/server/app.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/app.go)
- [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)
- [go/internal/server/folders_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go)

</details>



The virtual folders subsystem provides a hierarchical organization layer for worlds without altering the underlying flat file system structure. Implemented in [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go) and configured via `config/folders.json`, this architecture allows nested folder groupings, reordering, and movement while ensuring that worlds remain isolated in flat on-disk directories (`worlds/<slug>`).

---

## 1. Data Model and Storage Architecture

Worlds are stored strictly flat on disk, but user-facing arrangement is modeled through a tree structure. The configuration model is defined by `Folder` and `FoldersFile` structs [go/internal/server/folders.go:21-34](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L21-L34) ([go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)).

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["App Config Directory"] --> B["Folder Configuration File"]
        B --> C["Virtual Folder Tree"]
        C --> D["World Placement Mapping"]
    end
    subgraph "Code Entity Space"
        E["WorldManager"] -->|"DataDir"| F["jsonstore.JSONFile[FoldersFile]"]
        F -->|"Decodes to"| G["FoldersFile"]
        G -->|"Slice of"| H["Folder"]
        G -->|"Map[string]string"| I["FoldersFile.Worlds"]
    end
    C -.-> H
    D -.-> I
```
*Diagram 1: Natural Language to Code Entity Mapping for Folder Storage*

Sources: [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)

---

## 2. API Endpoints and `WorldManager` Operations

The server exposes HTTP endpoints for managing the folder hierarchy and world associations. These routes interface directly with `WorldManager` methods in [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go) [go/internal/server/folders.go:125-228](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L125-L228).

| HTTP Method & Route | Handler Method | Description |
| :--- | :--- | :--- |
| `GET /api/v1/folders` | `WorldManager.FoldersView()` | Returns the complete folder tree and active world placements [go/internal/server/folders.go:125-145](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L125-L145). |
| `POST /api/v1/folders` | `WorldManager.CreateFolder()` | Creates a new folder under an optional parent ID [go/internal/server/folders.go:178-203](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L178-L203). |
| `PATCH /api/v1/folders/{id}` | `WorldManager.UpdateFolder()` | Renames, reparents, or reorders an existing folder [go/internal/server/folders.go:205-228](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L205-L228). |
| `DELETE /api/v1/folders/{id}` | Internal Update / Delete | Removes a folder, promoting its subfolders and worlds up one level [docs/go-port/phase-5-folders.md:25](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md#L25). |
| `PUT /api/v1/worlds/{w}/folder` | Route Handler | Moves a specified world slug into a folder (or unassigns via `null`) [docs/go-port/phase-5-folders.md:37](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md#L37). |

Sources: [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go), [docs/go-port/phase-5-folders.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md)

---

## 3. Validation, Depth Limits, and Cycle Detection

To maintain hierarchy integrity, `FoldersFile.Validate()` enforces strict structural checks [go/internal/server/folders.go:53-89](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L53-L89). These include matching IDs against a strict regular expression (`folderIDRe`) [go/internal/server/folders.go:36](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L36), ensuring name length boundaries (1 to 80 characters) [go/internal/server/folders.go:66](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L66), limiting maximum nesting depth to 8 levels (`maxFolderDepth`) [go/internal/server/folders.go:19](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L19), and preventing circular parent references [go/internal/server/folders.go:77](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L77).

```mermaid
graph TD
    subgraph "Validation Logic"
        V["FoldersFile.Validate()"] -->|Checks ID| R["folderIDRe Match"]
        V -->|Checks Depth| D["maxFolderDepth < 8"]
        V -->|Checks Cycles| C["Parent Chain Traversal"]
        C -->|Detects self or deep loop| E["shared.ValidationError"]
    end
    subgraph "Manager Actions"
        M["WorldManager.updateFolders()"] --> V
        V -->|Error found| Err["badRequest HTTP 400"]
    end
```
*Diagram 2: Folder Validation and Cycle Prevention Pipeline*

Sources: [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go)

---

## 4. Deletion and Mutation Semantics

Folder deletions and world removals follow specific safety constraints:
- **Folder Deletion:** Deleting a folder unlinks its immediate children (both subfolders and world assignments) and promotes them up one level to the deleted folder's parent. It never deletes actual world data directories on disk [docs/go-port/phase-5-folders.md:25](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md#L25).
- **World Deletion:** When a world is deleted, `WorldManager.forgetFolder()` removes its entry from `FoldersFile.Worlds` without touching the folder tree [go/internal/server/folders.go:113-121](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L113-L121).
- **Encryption Compatibility:** Locked and encrypted worlds retain their folder placements across application restarts, as `folders.json` only tracks slugs and folder metadata rather than world payload content [go/internal/server/folders.go:28](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go#L28), [go/internal/server/folders_test.go:138-146](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L138-L146).

Sources: [go/internal/server/folders.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders.go), [go/internal/server/folders_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go), [docs/go-port/phase-5-folders.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-5-folders.md)

---

## 5. Test Suite (`folders_test.go`)

Comprehensive validation and functional tests are implemented in [go/internal/server/folders_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go) via `TestWorldFolders` [go/internal/server/folders_test.go:10-150](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L10-L150). The test harness covers:
- Creation, nested hierarchy building, moving, and renaming folders [go/internal/server/folders_test.go:13-97](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L13-L97).
- Rejection of validation violations, including empty names, unknown parent IDs, circular parenting attempts, and path traversal slugs [go/internal/server/folders_test.go:61-92](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L61-L92).
- Verification that folder deletion promotes contents without destroying disk assets (`worlds/<slug>/world.json`) [go/internal/server/folders_test.go:99-125](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L99-L125).
- Persistence across restarts for standard and encrypted/locked worlds [go/internal/server/folders_test.go:138-150](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go#L138-L150).

Sources: [go/internal/server/folders_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/folders_test.go)

---
