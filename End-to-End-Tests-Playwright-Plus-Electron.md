<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)
- [playwright.config.ts](https://github.com/reeper316099/Worldloom/blob/main/playwright.config.ts)

</details>



## Purpose and Scope
This page details the end-to-end (E2E) testing framework for Worldloom, implemented using Playwright and Electron (`_electron`). It covers the test harness infrastructure in `e2e/app.spec.ts`, configuration settings in `playwright.config.ts`, accessibility audits via `axe-core`, and key verification scenarios including onboarding, spoiler gating, editor wikilink autocompletion, page renaming with link rewriting, continuity switching, and encryption workflows.

Sources: [e2e/app.spec.ts:1-124](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L124), [playwright.config.ts:1-11](https://github.com/reeper316099/Worldloom/blob/main/playwright.config.ts#L1-L11)

---

## Test Harness and Infrastructure (`app.spec.ts` & `playwright.config.ts`)

The Worldloom E2E suite runs against real packaged or built Electron binaries using Playwright's Electron automation driver. Because Electron applications load resources via custom protocols and enforce strict Content Security Policies (CSP), standard testing approaches require specialized harness functions.

### Electron Launch and Data Isolation
The test environment initializes a temporary directory via `mkdtempSync` assigned to the `WORLDLOOM_DATA_DIR` environment variable, ensuring complete isolation between test runs [e2e/app.spec.ts:4-10](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L4-L10). 

The `launch()` helper boots the Electron application using `_electron.launch()`, passing the desktop entry point `apps/desktop`, setting the environment variables, and adjusting sandbox flags when running in CI environments [e2e/app.spec.ts:15-22](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L15-L22).

```typescript
async function launch() {
  app = await electron.launch({
    args: [path.join(root, 'apps/desktop'), ...(process.env.CI ? ['--no-sandbox'] : [])],
    env: { ...process.env, WORLDLOOM_DATA_DIR: dataDir },
  });
  page = await app.firstWindow();
  await page.setViewportSize({ width: 1400, height: 900 });
}
```
*Sources: [e2e/app.spec.ts:15-22](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L15-L22)*

### Playwright Configuration
The test runner is configured in `playwright.config.ts` to execute tests serially (`workers: 1`) with a 120-second timeout per test and a single retry step when executing in CI [playwright.config.ts:1-11](https://github.com/reeper316099/Worldloom/blob/main/playwright.config.ts#L1-L11). Serial execution prevents file locking and port contention across concurrent test suites accessing the same local data storage layer.

```typescript
export default defineConfig({
  testDir: 'e2e',
  timeout: 120_000,
  expect: { timeout: 10_000 },
  workers: 1,
  fullyParallel: false,
  reporter: [['list']],
  retries: process.env.CI ? 1 : 0,
});
```
*Sources: [playwright.config.ts:1-11](https://github.com/reeper316099/Worldloom/blob/main/playwright.config.ts#L1-L11)*

### Helper Utilities: `api()`, `shot()`, and `a11y()`
The test suite defines utility functions to interact with the backend API and audit UI health:
1. **`api(p)`**: Evaluates JavaScript inside the renderer to query the local Fastify backend using the app's internal authentication token (`window.worldloom.token`) [e2e/app.spec.ts:23-27](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L23-L27).
2. **`shot(name)`**: Captures screenshots if `process.env.SCREENSHOTS` is set, storing them in `docs/screenshots/` [e2e/app.spec.ts:30](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L30).
3. **`a11y(label)`**: Injects `axe-core` directly into the page context via `page.evaluate()` to bypass Electron CSP restrictions on external script loading, running WCAG 2A and 2AA compliance checks [e2e/app.spec.ts:28-39](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L28-L39).

```mermaid
graph TD
  subgraph "Test Harness Utilities"
    A["launch()"] --> B["_electron.launch()"]
    C["api(p)"] --> D["window.worldloom.baseUrl / token"]
    E["a11y(label)"] --> F["axe.min.js injection"]
  end
  subgraph "Target Environment"
    B --> G["apps/desktop process"]
    D --> H["Fastify REST API /api/v1"]
    F --> I["WCAG 2A/2AA Audit"]
  end
```
*Sources: [e2e/app.spec.ts:15-39]*

---

## Scenario Walkthroughs

The E2E suite exercises complex user interactions across multiple functional domains.

### First Run, Onboarding, and Spoiler Gating
The initial test verifies the startup lifecycle, onboarding flow, and spoiler gating mechanics [e2e/app.spec.ts:44-91](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L44-L91).
* **Startup**: Asserts that the welcome heading appears within an 8-second threshold and passes accessibility checks [e2e/app.spec.ts:47-50](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L47-L50).
* **Demo World**: Clicks "Open demo world" for *The Ashen Ascent* and verifies dashboard rendering [e2e/app.spec.ts:52-55](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L52-L55).
* **Progress Settings**: Opens the progress dialog, sets the web novel chapter progress to `60`, and switches the viewer mode from author to reader [e2e/app.spec.ts:57-64](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L57-L64).
* **Gated Rendering Verification**: Navigates to a specific page (`kael-marrow`), asserts that spoiler containers display correctly while sensitive strings (e.g., `"splinter of the Cold Furnace"`) do not leak into raw DOM node contents or unauthenticated graph/timeline API responses [e2e/app.spec.ts:66-87](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L66-L87).

```mermaid
graph TD
  subgraph "User Actions in e2e/app.spec.ts"
    A["launch() app"] --> B["Click 'Open demo world'"]
    B --> C["Set Progress to Chapter 60"]
    C --> D["Switch to Reader Mode"]
    D --> E["Navigate to /w/W/p/kael-marrow"]
  end
  subgraph "Assertions & Checks"
    E --> F["Verify prose contains spoiler placeholder"]
    E --> G["Assert DOM does not leak secret strings"]
    E --> H["Validate /graph & /timeline API reader modes"]
  end
```
*Sources: [e2e/app.spec.ts:44-91]*

### Editing, Wikilink Autocomplete, and Rename Link Rewriting
The second test scenario covers content editing, live preview, autocomplete suggestions, and graph maintenance [e2e/app.spec.ts:93-124](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L93-L124).
* **Wikilink Autocomplete**: Navigates to an editor screen, types `[[Ashm`, waits for the CodeMirror autocomplete tooltip (`.cm-tooltip-autocomplete`), selects the target, and asserts live preview rendering [e2e/app.spec.ts:95-108](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L95-L108).
* **Rename with Link Rewriting**: Renames a page from `"Ember Ledger"` to `"Ash Ledger"`, verifies heading updates, and queries the raw page API to ensure inbound references across other pages were automatically rewritten [e2e/app.spec.ts:110-119](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L110-L119).
* **Continuity Switch**: Switches continuity selectors and validates that prose updates accordingly [e2e/app.spec.ts:121-124](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L121-L124).

Sources: [e2e/app.spec.ts:93-124](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L93-L124)
