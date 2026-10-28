<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/DATA_FORMAT.md](https://github.com/reeper316099/Worldloom/blob/main/docs/DATA_FORMAT.md)
- [packages/server/src/assets.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/assets.ts)
- [packages/server/src/errors.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/errors.ts)
- [packages/server/src/infobox.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/infobox.ts)
- [packages/server/src/transfer.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts)
- [packages/server/test/transfer.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts)
- [packages/wikisyntax/src/links.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/links.ts)

</details>



## Purpose and Scope

The import, export, and transfer subsystem—implemented primarily in `[packages/server/src/transfer.ts](packages/server/src/transfer.ts:1-220)` and tested in `[packages/server/test/transfer.test.ts](packages/server/test/transfer.test.ts:1-130)`—manages data ingress and egress for Worldloom worlds. It provides multi-format data exports (Worldloom JSON backups, Obsidian-compatible Markdown ZIP archives, CSV entity tables, standalone HTML pages, and complete static HTML sites) while rigorously applying viewer-context and spoiler/gating rules so that restricted secrets never escape un-redacted. Conversely, it handles file imports (Markdown vaults and CSV files) through a two-phase preview and transactional commit workflow with atomic rollbacks (`[packages/server/test/transfer.test.ts:69-106]`).

Sources: `[packages/server/src/transfer.ts](packages/server/src/transfer.ts:1-220)`, `[packages/server/test/transfer.test.ts](packages/server/test/transfer.test.ts:1-130)`

---

## Export Architecture and Formats

Exports are mediated by the `exportViewer` function, which constructs a `Viewer` context (`[packages/server/src/transfer.ts:11-12](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L11-L12)`). When exporting with spoilers disabled (`spoilers: false`), the viewer context forces reader mode and activates `hideTitles: true`, ensuring that the titles of gated or hidden pages do not leak into output payloads (`[packages/server/src/transfer.ts:12](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L12)`).

### Export Formats

1. **JSON Backup (`exportJson`)**: Serializes the world metadata, types, filtered pages, relations, and timeline events into a structured JSON payload (`[packages/server/src/transfer.ts:60-73](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L60-L73)`). Gated relations and events have their reveal requirements stripped or omitted depending on author privileges.
2. **Markdown ZIP (`exportMarkdownZip`)**: Bundles pages into a hierarchical directory structure matching their entity types (`${p.type}/${p.slug}.md`), complete with a generated `README.md` and serialized frontmatter via `serializePage` (`[packages/server/src/transfer.ts:75-81](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L75-L81)`).
3. **CSV Export (`exportCsv`)**: Exports rows for a specific entity type (`typeSlug`), outputting standard metadata (`title`, `aliases`, `tags`, `status`), dynamic field definitions, and markdown bodies with proper cell quoting and value serialization via `csvCell` (`[packages/server/src/transfer.ts:83-95](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L83-L95)`).
4. **HTML and Static Site**: Generates self-contained, sandboxed HTML outputs embedding strict Content Security Policies (CSP) and layout styles for offline reading or publishing (`[packages/server/src/transfer.ts:97-219](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L97-L219)`).

### Diagram: Export Data Flow and Visibility Masking

```mermaid
graph TD
    Client["HTTP GET /export/*"] --> EV["exportViewer(repo, o)"]
    EV --> VContext["Viewer Context (author / reader, hideTitles: true)"]
    VContext --> EP["exportPages(repo, v)"]
    EP --> Check["exportablePage(repo, p, v)"]
    Check -->|Gated/Hidden| Skip["Exclude Page"]
    Check -->|Visible| Redact["flattenHidden() & Redact Fields"]
    Redact --> Formats{Select Format}
    Formats -->|json| EJ["exportJson()"]
    Formats -->|markdown| EM["exportMarkdownZip()"]
    Formats -->|csv| EC["exportCsv()"]
    Formats -->|site| ES["Static HTML Generator"]
```

Sources: `[packages/server/src/transfer.ts:11-95]`, `[packages/server/test/transfer.test.ts:28-67]`

---

## Content Sanitization and Link Flattening

To prevent information leaks through wiki links or transclusions pointing to unrevealed pages, `transfer.ts` uses `flattenHidden` (`[packages/server/src/transfer.ts:15-30](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L15-L30)`). 

When processing page bodies during export:
- All wiki links are extracted via `extractLinks` (`[packages/wikisyntax/src/links.ts:52-62](https://github.com/reeper316099/Worldloom/blob/main/packages/wikisyntax/src/links.ts#L52-L62)`).
- Each link target is resolved against the repository (`[packages/server/src/transfer.ts:18-19](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L18-L19)`).
- If the viewer lacks permission to see the target page (`pageVisible(v, t)` evaluates to false), the link is flattened into plain text (substituting the label or `???`), preventing title disclosure (`[packages/server/src/transfer.ts:20-23](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/transfer.ts#L20-L23)`).
- Embed directives (`{{embed:...}}`) targeting hidden pages are stripped entirely (`[packages/server/src/transfer.ts:25-29]`).

Sources: `[packages/server/src/transfer.ts:15-30]`, `[packages/wikisyntax/src/links.ts:52-62]`

---

## Import Preview, Commit, and Transaction Control

The import pipeline supports batch importing from Markdown vaults and CSV files. Imports execute in two distinct phases: preview and commit (`[packages/server/test/transfer.test.ts:77-84](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L77-L84)`).

### Preview and Conflict Resolution

The `/import/preview` endpoint parses incoming files, identifies frontmatter metadata, checks against existing repository pages, and computes a diff categorization:
- **`create`**: New pages to be added.
- **`overwrite`**: Existing pages whose content will be updated.
- **`rename`**: Conflict resolution strategy keeping both pages by appending indices (e.g., `Kael Marrow (2)`) (`[packages/server/test/transfer.test.ts:96-101](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L96-L101)`).
- **`skip`**: Conflicting pages ignored based on user mode.

Warnings (such as un-indexed properties or unrecognized frontmatter fields) are gathered during the preview phase (`[packages/server/test/transfer.test.ts:81]`).

### Transactional Commits and Undo

Commits are wrapped in an atomic transaction managed by the underlying repository and storage layers. 
1. Executing `/import/commit` applies the changes, writes backup snapshots (`pre-import`), and returns a transaction ID (`txId`) (`[packages/server/test/transfer.test.ts:83-90](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L83-L90)`).
2. If an import introduces errors or unwanted changes, issuing a POST request to `/tx/{txId}/undo` rolls back the state completely, restoring prior files and removing created entities (`[packages/server/test/transfer.test.ts:91-94](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L91-L94)`).

### Diagram: Import and Transactional Lifecycle

```mermaid
graph TD
    Upload["Client Payload (Markdown/CSV files)"] --> Prev["POST /import/preview"]
    Prev --> Parse["Parse Frontmatter & Validate Schema"]
    Parse --> Diff["Categorize: create, overwrite, rename, skip"]
    Diff --> Commit["POST /import/commit (mode, files)"]
    Commit --> Backup["Create pre-import backup snapshot"]
    Backup --> Apply["Apply atomic writes to WorldRepo"]
    Apply --> Return["Return txId and counts"]
    ClientRollback["POST /tx/{txId}/undo"] --> Undo["Restore storage state from transaction journal"]
```

Sources: `[packages/server/test/transfer.test.ts:69-106]`, `[packages/server/src/transfer.ts:1-220]`

---

## CSV Import Processing

CSV imports convert tabular data into wiki pages (`[packages/server/test/transfer.test.ts:102-106](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L102-L106)`). The importer parses headers (`title`, `aliases`, `tags`, `status`, custom field columns, and `body`), handles quoted multiline cells and escaped quotes, and tokenizes multi-value fields separated by semicolons or pipes (`[packages/server/test/transfer.test.ts:103](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/transfer.test.ts#L103)`). Malformed inputs or rows missing required constraints are caught and rejected with descriptive bad request errors.

Sources: `[packages/server/test/transfer.test.ts:102-106]`
