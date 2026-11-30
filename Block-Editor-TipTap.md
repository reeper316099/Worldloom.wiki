# Block Editor (TipTap)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/blockeditor/BlockEditor.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx)
- [apps/web/src/blockeditor/markdown.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts)
- [apps/web/src/blockeditor/nodes.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/nodes.tsx)
- [apps/web/src/desktop.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/desktop.ts)
- [apps/web/test/blockmarkdown.test.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts)

</details>



### Purpose and Scope
This page details the implementation of [apps/web/src/blockeditor](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor), Worldloom’s AppFlowy- and Notion-style rich text block editor built on top of TipTap and ProseMirror [apps/web/src/blockeditor/BlockEditor.tsx:1-5](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L1-L5). The editor edits the same Markdown files stored on disk [apps/web/src/blockeditor/markdown.ts:1-8](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L1-L8) via a lossless conversion engine, supporting a command slash menu, `[[wiki link]]` autocomplete, drag handles, and custom domain-specific blocks such as spoiler gates, continuity versions, DM-only blocks, callouts, and infoboxes [apps/web/src/blockeditor/BlockEditor.tsx:2-6](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L2-L6).

---

## 1. Core Architecture and TipTap Extension Suite

The block editor is assembled around TipTap and ProseMirror, augmenting the standard `StarterKit` [apps/web/src/blockeditor/BlockEditor.tsx:10](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L10) with custom extensions for global spacing persistence, custom node views, and interactive markdown nodes [apps/web/src/blockeditor/nodes.tsx:1-40](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/nodes.tsx#L1-L40).

Every block preserves its preceding newline count via a global ProseMirror extension called `Spacing` [apps/web/src/blockeditor/nodes.tsx:11-26](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/nodes.tsx#L11-L26). This ensures that saving a document never alters vertical whitespace formatting or layout unexpectedly. Inline elements such as wiki links and metadata macros are implemented as atomic inline nodes (`wikiLink`, `macro`) that render interactive chips with double-click edit unwrapping [apps/web/src/blockeditor/nodes.tsx:50-85](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/nodes.tsx#L50-L85).

```mermaid
graph TD
    sub5["Natural_Language_Space"] --> sub6["Code_Entity_Space"]
    sub5 -- "Markdown String" --> mdToDoc["markdown.ts: mdToDoc()"]
    sub6 -- "ProseMirror Node Tree" --> TipTapEditor["BlockEditor.tsx: useEditor()"]
    TipTapEditor -- "Nodes & Marks" --> CustomNodes["nodes.tsx: WikiLink, Macro, RawBlock, Directive"]
    CustomNodes -- "Serialization" --> docToMd["markdown.ts: docToMd()"]
    docToMd -- "Byte-Fidelity Roundtrip" --> MarkdownFile["Page File on Disk"]
```
*Sources: [apps/web/src/blockeditor/BlockEditor.tsx:1-17](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L1-L17), [apps/web/src/blockeditor/nodes.tsx:1-125](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/nodes.tsx#L1-L125), [apps/web/src/blockeditor/markdown.ts:1-122](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L1-L122)*

---

## 2. Slash Menu and Command Palette

Typing `/` on an empty line or utilizing shortcuts triggers the command palette (`commands`), which provides quick insertion paths for standard document structures and Worldloom-specific lore blocks [apps/web/src/blockeditor/BlockEditor.tsx:44-70](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L44-L70).

When a command is executed, `insertBlock` evaluates the current selection context [apps/web/src/blockeditor/BlockEditor.tsx:27-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L27-L42). If invoked on an empty line, the command replaces the empty line and immediately moves the text cursor into the newly inserted block's first text-holding position [apps/web/src/blockeditor/BlockEditor.tsx:27-42](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L27-L42).

| Command ID | Label | Hint / Description | Code / Node Generated |
| --- | --- | --- | --- |
| `p` | Text | Plain paragraph | `setParagraph()` [apps/web/src/blockeditor/BlockEditor.tsx:48](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L48) |
| `h1` - `h3` | Headings | Section titles | `setHeading({ level })` [apps/web/src/blockeditor/BlockEditor.tsx:49-51](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L49-L51) |
| `spoiler` | Spoiler block | Hidden until reader progress | Directive container `spoiler` [apps/web/src/blockeditor/BlockEditor.tsx:58](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L58) |
| `continuity` | Continuity block | Version-gated content | Directive container `continuity` [apps/web/src/blockeditor/BlockEditor.tsx:59](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L59) |
| `dm` | DM-only block | Hidden in player view | Directive container `dm` [apps/web/src/blockeditor/BlockEditor.tsx:61](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L61) |
| `callout` | Callout | Highlighted note | Directive container `callout` [apps/web/src/blockeditor/BlockEditor.tsx:62](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L62) |
| `infobox` | Infobox | Page field summary | `MacroBlock` (`{{infobox}}`) [apps/web/src/blockeditor/BlockEditor.tsx:63](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L63) |
| `raw` | Markdown block | Unmodeled raw blocks | `RawBlock` [apps/web/src/blockeditor/BlockEditor.tsx:68](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L68) |

```mermaid
graph TD
    sub1["User Interaction"] --> sub2["BlockEditor.tsx: findTrigger()"]
    sub2 -- "Slash Trigger" --> sub3["BlockEditor.tsx: commands()"]
    sub3 --> sub4["BlockEditor.tsx: insertBlock()"]
    sub4 -- "Replaces Empty Line" --> sub5["nodes.tsx: directive() / MacroBlock"]
    sub5 --> sub6["ProseMirror State Update"]
```
*Sources: [apps/web/src/blockeditor/BlockEditor.tsx:27-93](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/BlockEditor.tsx#L27-L93)*

---

## 3. Lossless Markdown <-> Block Conversion

To prevent data loss when editing complex Markdown files, Worldloom implements a strict round-trip conversion engine in [apps/web/src/blockeditor/markdown.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts) [apps/web/src/blockeditor/markdown.ts:1-8](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L1-L8). 

### Round-Trip Strategy
1. **Rich Parsing**: Standard Markdown blocks (paragraphs, lists, blockquotes, headings) and known Worldloom directives are parsed into structured ProseMirror node trees (`mdToDoc`) [apps/web/src/blockeditor/markdown.ts:1-150](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L1-L150).
2. **Raw Block Fallback**: Any block structure not recognized by the model (e.g., complex HTML tables, nested footnote definitions, unusual syntax) is safely captured inside a `rawBlock` node, preserving its literal contents without risk of corruption [apps/web/src/blockeditor/markdown.ts:125-132](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L125-L132).
3. **Serialization**: `docToMd` converts the ProseMirror tree back into text. A round-trip guard guarantees that serializing a parsed document yields byte-for-byte identical output to the source input under test [apps/web/test/blockmarkdown.test.ts:21-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts#L21-L27).

```typescript
// Example from markdown.ts showing inline parsing for wiki links and macros
export function parseInline(src: string, marks: Mark[] = []): PMNode[] {
  // Parses inline syntax into marks and atomic chips
}
```
*Sources: [apps/web/src/blockeditor/markdown.ts:1-122](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/blockeditor/markdown.ts#L1-L122), [apps/web/test/blockmarkdown.test.ts:1-53](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts#L1-L53)*

---

## 4. Testing and Byte-Fidelity Harness

The block editor's conversion engine is validated by an extensive test suite under [apps/web/test/blockmarkdown.test.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts) [apps/web/test/blockmarkdown.test.ts:1-53](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts#L1-L53).

The test runner scans all markdown pages across bundled starter worlds (`the-ashen-ascent` and `gloamreach-campaign`), confirming that every page passes a byte-for-byte round-trip check (`md -> doc -> md === md`) [apps/web/test/blockmarkdown.test.ts:7-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts#L7-L27).

```typescript
describe('block editor markdown', () => {
  const files = ['the-ashen-ascent', 'gloamreach-campaign'].flatMap((w) => pages(path.join(root, w, 'pages')));
  it('round-trips every starter page byte for byte', () => {
    expect(files.length).toBeGreaterThan(60);
    for (const f of files) {
      const md = body(readFileSync(f, 'utf8'));
      expect(docToMd(mdToDoc(md)), f).toBe(md);
    }
  });
});
```
*Sources: [apps/web/test/blockmarkdown.test.ts:19-27](https://github.com/reeper316099/Worldloom/blob/main/apps/web/test/blockmarkdown.test.ts#L19-L27)*

---
