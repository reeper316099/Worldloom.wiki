# End-to-End Tests (Playwright)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Worldloom/blob/main/.gitattributes)
- [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)
- [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)
- [go/internal/ui/dist/.gitkeep](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist/.gitkeep)

</details>



## Purpose and Scope
This page details the end-to-end (E2E) testing framework for Worldloom, implemented using Playwright. It covers the test harness infrastructure in [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts), server spawning mechanisms for the Go backend (`worldloom-server`), token-based authentication helpers, accessibility audits via `axe-core`, and comprehensive verification scenarios including onboarding, spoiler gating, block editor interactions, virtual folders, state persistence across restarts, and world encryption workflows.

Sources: [e2e/app.spec.ts:1-60](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L60)

---

## Test Harness and Infrastructure (`app.spec.ts`)

Because the Wails desktop shell relies on native operating system webviews (`webkit2gtk`, WebView2, Cocoa WebKit) which cannot be driven directly by Playwright, the E2E test suite adopts a hybrid strategy. It compiles and spawns the Go backend binary (`worldloom-server`) locally, and runs Playwright against a headless Chromium (or WebKit) instance that connects to the server with an injected authentication token.

### Server Spawning and Data Isolation
The test environment initializes a temporary directory via `mkdtempSync` assigned to a unique test path, ensuring complete data isolation between test runs [e2e/app.spec.ts:10-11](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L10-L11). 

The `launch()` function spawns the Go server binary with dynamic port assignment (`-port 0`), a pre-configured token, and starter worlds path [e2e/app.spec.ts:24-34](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L24-L34).

```typescript
async function launch() {
  server = spawn(bin, ['-data', dataDir, '-port', '0', '-token', TOKEN, '-starters', path.join(root, 'starter-worlds')], { stdio: ['ignore', 'pipe', 'inherit'] });
  const port: number = await new Promise((resolve, reject) => {
    server!.once('error', reject);
    server!.stdout!.once('data', (d: Buffer) => resolve(JSON.parse(d.toString().split('\n')[0]!).port));
  });
  browser ??= await (process.env.E2E_BROWSER === 'webkit' ? webkit : chromium).launch();
  page = await browser.newPage({ viewport: { width: 1400, height: 900 } });
  await page.addInitScript((tok) => { (window as unknown as { worldloom: object }).worldloom = { baseUrl: '', token: tok }; }, TOKEN);
  await page.goto(`http://127.0.0.1:${port}/`);
}
```
*Sources: [e2e/app.spec.ts:24-34](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L24-L34)*

### Helper Utilities: `api()`, `shot()`, and `a11y()`
The test suite utilizes several core helper routines for backend interaction, visual regression recording, and accessibility validation:
1. **`api(p)`**: Evaluates JavaScript in the page context to perform `fetch` requests against `/api/v1${path}` using the Bearer token (`window.worldloom.token`) [e2e/app.spec.ts:43-47](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L43-L47).
2. **`shot(name)`**: Conditionally captures screenshots to [docs/screenshots](https://github.com/reeper316099/Worldloom/blob/main/docs/screenshots) when `process.env.SCREENSHOTS` is active [e2e/app.spec.ts:50](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L50).
3. **`a11y(label)`**: Injects `axe-core` (`axe.min.js`) into the page context to execute WCAG 2A and 2AA compliance audits, failing the test if serious or critical violations are found [e2e/app.spec.ts:48-59](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L48-L59).

```mermaid
graph TD
  subgraph "Test Harness Space"
    A["launch() [e2e/app.spec.ts:24]"] --> B["spawn(worldloom-server) [e2e/app.spec.ts:25]"]
    B --> C["chromium.launch() [e2e/app.spec.ts:30]"]
    C --> D["page.addInitScript() [e2e/app.spec.ts:32]"]
  end
  subgraph "API & Audit Utilities"
    E["api(p) [e2e/app.spec.ts:43]"] --> F["fetch(/api/v1) with Bearer Token"]
    G["a11y(label) [e2e/app.spec.ts:51]"] --> H["axe.run() WCAG 2A/2AA"]
  end
  D --> E
  D --> G
```
*Sources: [e2e/app.spec.ts:24-59](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L24-L59)*

---

## Scenario Walkthroughs

The test suite executes serialized test scenarios validating critical functional pillars of Worldloom.

### First Run, Onboarding, and Spoiler Gating
The onboarding and spoiler test verifies initial application startup, demo world loading, user progress tracking, and reader-mode visibility gating [e2e/app.spec.ts:64-111](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L64-L111).
* **Welcome & Onboarding**: Asserts that the welcome heading appears within performance thresholds and passes accessibility evaluations [e2e/app.spec.ts:67-70](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L67-L70).
* **Demo World Loading**: Triggers the loading of *The Ashen Ascent* starter world and audits the dashboard [e2e/app.spec.ts:72-75](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L72-L75).
* **Progress Configuration**: Updates the reading progress (e.g., setting Web Novel Chapter progress to `60`) and switches the view mode to reader mode [e2e/app.spec.ts:77-85](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L77-L85).
* **Gated Content Enforcement**: Navigates to a sensitive entity page (`kael-marrow`), verifying that spoiler-gated blocks display placeholders while confidential terms do not leak into the raw DOM, graph endpoints, or timeline APIs [e2e/app.spec.ts:87-107](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L87-L107).

```mermaid
graph TD
  subgraph "Onboarding & Spoiler Flow"
    A["launch() app & verify welcome heading [e2e/app.spec.ts:67]"] --> B["Click 'Open demo world' [e2e/app.spec.ts:72]"]
    B --> C["Set Progress to Chapter 60 [e2e/app.spec.ts:79]"]
    C --> D["Switch to Reader Mode [e2e/app.spec.ts:83]"]
    D --> E["Navigate to /w/W/p/kael-marrow [e2e/app.spec.ts:87]"]
    E --> F["Assert DOM & API do not leak gated strings [e2e/app.spec.ts:90]"]
  end
```
*Sources: [e2e/app.spec.ts:64-111](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L64-L111)*

### Editing, Block Editor, and Autocomplete
The editing suite verifies block editor behavior, autosave indicators, slash command menus, and wikilink autocompletion (`[[`) [e2e/app.spec.ts:113-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L113-L129).
* **Block Editor & Autocomplete**: Navigates to a page editor, types wikilink queries (`[[Ashm`), selects matching autocomplete suggestions, and verifies node rendering [e2e/app.spec.ts:113-127](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L113-L127).
* **Slash Commands**: Exercises block-level formatting commands such as spoiler containers and continuity gating [e2e/app.spec.ts:128-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L128-L129).

Sources: [e2e/app.spec.ts:113-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L113-L129)

---
Sources: [e2e/app.spec.ts:1-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L129)

---
