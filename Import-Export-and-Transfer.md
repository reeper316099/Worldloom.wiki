# Import, Export and Transfer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/internal/server/data.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/data.go)
- [go/internal/server/repo_write.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go)

</details>



## Purpose and Scope

The import, export, and transfer subsystem—implemented within the Go backend server package [go/internal/server](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server) (with data structures such as `ImportItem` defined in [go/internal/server/repo_write.go:78-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L78-L90) and transaction handling in [go/internal/server/repo_write.go:204-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L204-L248))—manages data ingress and egress for Worldloom worlds. It provides multi-format data exports (Worldloom JSON backups, Obsidian-compatible Markdown ZIP archives, CSV entity tables, standalone HTML pages, and complete static HTML sites) while rigorously applying viewer-context and spoiler/gating rules so that restricted secrets never escape un-redacted. Conversely, it handles file imports (Markdown vaults and CSV files) through a preview and transactional commit workflow with atomic rollbacks.

Sources: [go/internal/server/repo_write.go:78-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L78-L90), [go/internal/server/repo_write.go:204-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L204-L248)

---

## Export Architecture and Formats

Exports are mediated by viewer contexts that determine visibility and redaction rules. When exporting with spoilers disabled, the viewer context forces reader mode and activates title-masking options, ensuring that the titles of gated or hidden pages do not leak into output payloads.

### Export Formats

1. **JSON Backup**: Serializes world metadata, types, filtered pages, relations, and timeline events into a structured JSON payload. Gated relations and events have their reveal requirements stripped or omitted depending on author privileges.
2. **Markdown ZIP**: Bundles pages into a hierarchical directory structure matching their entity types (`${typ}/${slug}.md`), complete with generated frontmatter and metadata serialization.
3. **CSV Export**: Exports rows for a specific entity type, outputting standard metadata (`title`, `aliases`, `tags`, `status`), dynamic field definitions, and markdown bodies with proper cell quoting and value serialization.
4. **HTML and Static Site**: Generates self-contained, sandboxed HTML outputs embedding strict Content Security Policies (CSP) and layout styles for offline reading or publishing.

### Diagram: Export Data Flow and Visibility Masking

```mermaid
graph TD
    Client["HTTP GET /api/v1/export/*"] --> EV["exportViewer()"]
    EV --> VContext["Viewer Context (author / reader, hideTitles: true)"]
    VContext --> EP["ExportPages()"]
    EP --> Check["exportablePage()"]
    Check -->|Gated/Hidden| Skip["Exclude Page"]
    Check -->|Visible| Redact["flattenHidden() & Redact Fields"]
    Redact --> Formats{"Select Format"}
    Formats -->|json| EJ["exportJson()"]
    Formats -->|markdown| EM["exportMarkdownZip()"]
    Formats -->|csv| EC["exportCsv()"]
    Formats -->|site| ES["Static HTML Generator"]
```

Sources: [go/internal/server/repo_write.go:78-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L78-L90)

---

## Content Sanitization and Link Flattening

To prevent information leaks through wiki links or transclusions pointing to unrevealed pages, export processors sanitize page bodies:
- Wiki links are extracted and resolved against the repository index.
- If the viewer lacks permission to see a target page, the link is flattened into plain text (substituting the label or placeholder), preventing title disclosure.
- Embed directives targeting hidden pages are stripped entirely.

Sources: [go/internal/server/repo_write.go:152-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L152-L189)

---

## Import Preview, Commit, and Transaction Control

The import pipeline supports batch importing from Markdown vaults and CSV files, utilizing data structures such as `ImportItem` ([go/internal/server/repo_write.go:78-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L78-L90)). Imports execute in distinct phases: preview and transactional commit.

### Preview and Conflict Resolution

The import preview endpoint parses incoming files, identifies frontmatter metadata, checks against existing repository pages using helpers like `titleTaken` ([go/internal/server/repo_write.go:119-127](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L119-L127)) and `assertTitleFree` ([go/internal/server/repo_write.go:129-134](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L129-L134)), and computes a diff categorization:
- **`create`**: New pages to be added.
- **`overwrite`**: Existing pages whose content will be updated.
- **`rename`**: Conflict resolution strategy keeping both pages by appending indices.
- **`skip`**: Conflicting pages ignored based on user mode.

Warnings (such as un-indexed properties or unrecognized frontmatter fields) are gathered during the preview phase into the `Warnings` slice of `ImportItem` ([go/internal/server/repo_write.go:88](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L88)).

### Transactional Commits and Undo

Commits are wrapped in an atomic transaction managed by `beginTx` ([go/internal/server/repo_write.go:204-206](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L204-L206)), `commitTx` ([go/internal/server/repo_write.go:208-217](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L208-L217)), and `UndoTx` ([go/internal/server/repo_write.go:221-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L221-L248)).
1. Executing the commit applies changes via `persist` ([go/internal/server/repo_write.go:152-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L152-L189)), writes backup snapshots, and returns a transaction ID (`txID`).
2. If an import introduces errors or unwanted changes, calling `UndoTx(id)` rolls back the state completely, restoring prior files from transaction journals stored under `history/_tx/` ([go/internal/server/repo_write.go:235-243](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L235-L243)) and removing created entities.

### Diagram: Import and Transactional Lifecycle

```mermaid
graph TD
    Upload["Client Payload (Markdown/CSV files)"] --> Prev["Import Preview API"]
    Prev --> Parse["Parse Frontmatter & Validate Meta"]
    Parse --> Diff["Categorize: create, overwrite, rename, skip"]
    Diff --> Commit["repo_write.go:commitTx()"]
    Commit --> Backup["Create Pre-Import Snapshot"]
    Backup --> Apply["repo_write.go:persist()"]
    Apply --> Return["Return txID and Counts"]
    ClientRollback["UndoTx(id)"] --> Undo["Restore Storage State from history/_tx/"]
```

Sources: [go/internal/server/repo_write.go:78-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L78-L90), [go/internal/server/repo_write.go:152-189](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L152-L189), [go/internal/server/repo_write.go:204-248](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L204-L248)

---

## CSV Import Processing

CSV imports convert tabular data into wiki pages. The importer parses headers (`title`, `aliases`, `tags`, `status`, custom field columns, and `body`), handles quoted multiline cells and escaped quotes, and tokenizes multi-value fields separated by delimiters. Field coercion is handled via `coerce` ([go/internal/server/repo_write.go:136-150](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L136-L150)), which validates types against entity definitions. Malformed inputs or rows missing required constraints are caught and rejected with descriptive errors.

Sources: [go/internal/server/repo_write.go:136-150](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/repo_write.go#L136-L150)

---
