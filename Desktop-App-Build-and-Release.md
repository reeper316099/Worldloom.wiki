<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)
- [apps/desktop/package.json](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json)
- [apps/desktop/tsconfig.json](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/tsconfig.json)

</details>



## Purpose and Scope
This page provides a high-level overview of the Worldloom desktop application shell, build scripting, continuous integration (CI), and release distribution pipelines. Worldloom bundles its React frontend (`apps/web`), Fastify backend (`packages/server`), and storage layer into a standalone desktop client powered by Electron (`apps/desktop`). 

For deep technical details on specific implementation sub-topics, refer to the child pages:
- [Electron Shell and Build Scripts](Electron-Shell-and-Build-Scripts) — Details on the main process (`apps/desktop/src/desktop.ts`), preload bridge (`preload.ts`), sandboxing, build orchestration (`scripts/build-desktop.mjs`), code signing hooks (`adhoc-sign.cjs`), and Vite bundling configuration.
- [CI/CD and Installer Distribution](CI-CD-and-Installer-Distribution) — Details on matrix testing workflows, cross-platform compilation, `electron-builder` targets, signing secrets management, and automated GitHub releases.

---

## Desktop Architecture Overview
Worldloom operates as a local-first desktop application where the Electron main process spawns an embedded Fastify server instance locally. The React user interface communicates with this local server over HTTP and Server-Sent Events (SSE). Packaging this architecture requires building both the web frontend assets and the desktop TypeScript entrypoints into production bundles, which are then processed by `electron-builder` to generate native installers (`.dmg`, `.exe`, `.AppImage`, `.deb`, and `.zip`) [apps/desktop/package.json:13-56](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L13-L56).

### Build and Packaging Pipeline
The build pipeline compiles the desktop bundle and runs packaging scripts defined in the desktop package configuration [apps/desktop/package.json:13-18](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L13-L18).

```mermaid
graph TD
  subgraph CodeEntitySpace ["Code Entity Space"]
    bp["buildDesktopScript<br/>`scripts/build-desktop.mjs`"] --> pkg["desktopPackage<br/>`apps/desktop/package.json`"]
    pkg --> eb["electronBuilder<br/>`electron-builder`"]
    eb --> sign["adhocSign<br/>`scripts/adhoc-sign.cjs`"]
  end
  subgraph NaturalLanguageSpace ["Natural Language Space"]
    NL1["Compile Vite web bundle & Electron main process"] --> NL2["Configure app identifiers, icons, and targets"] --> NL3["Execute platform packaging & post-pack signing"]
  end
  NL1 -.-> bp
  NL2 -.-> eb
  NL3 -.-> sign

  classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 1: Desktop packaging flow connecting build scripts to packaging tools.*

**Sources:** [apps/desktop/package.json:13-56](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L13-L56), [.github/workflows/release.yml:1-84](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L84)

---

## CI/CD and Release Workflows
Automated validation and distribution are managed via GitHub Actions workflows. The continuous integration pipeline runs cross-platform validation matrices on every push and pull request, executing linters, type checks, unit tests, and End-to-End (E2E) suites with virtual framebuffer support (`xvfb`) on Linux [.github/workflows/ci.yml:1-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L32). 

The release workflow triggers upon tagging (`v*`) or manual dispatch, building unsigned or signed installers across operating systems and uploading release artifacts to GitHub [.github/workflows/release.yml:1-83](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L83).

### CI/CD Pipeline Execution
```mermaid
graph TD
  subgraph CodeEntitySpace ["Code Entity Space"]
    ci["ciWorkflow<br/>`.github/workflows/ci.yml`"] --> mat["matrixJob<br/>`strategy: matrix: os`"]
    mat --> steps["testSteps<br/>`npm run lint`, `npm test`, `npm run e2e`"]
    rel["releaseWorkflow<br/>`.github/workflows/release.yml`"] --> dist["distJob<br/>`npm run dist -w @worldloom/desktop`"]
    dist --> attach["attachJob<br/>`gh release upload`"]
  end
  subgraph NaturalLanguageSpace ["Natural Language Space"]
    N1["Multi-OS continuous integration and quality gates"] --> N2["Cross-platform installer compilation and artifact upload"]
  end
  N1 -.-> ci
  N2 -.-> rel

  classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 2: Workflow mapping for continuous integration and release automation.*

**Sources:** [.github/workflows/ci.yml:1-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L32), [.github/workflows/release.yml:1-84](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L84)

---

## Child Pages Reference
- [Electron Shell and Build Scripts](Electron-Shell-and-Build-Scripts)
- [CI/CD and Installer Distribution](CI-CD-and-Installer-Distribution)
