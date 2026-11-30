# Desktop App, Build and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Worldloom/blob/main/.gitattributes)
- [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)
- [docs/go-port/phase-4-desktop.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-4-desktop.md)
- [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)
- [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go)
- [go/desktop/measure.sh](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/measure.sh)
- [go/internal/ui/dist/.gitkeep](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist/.gitkeep)

</details>



## Purpose and Scope
This page provides a high-level overview of the Worldloom desktop application shell, the Node-free web build pipeline, continuous integration (CI), and release distribution. Worldloom packages its Go backend server, Wails desktop shell, and embedded React frontend into a lightweight, standalone desktop client without requiring Node or Electron at runtime [go/desktop/main.go:1-3](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L1-L3).

For deep technical details on specific implementation sub-topics, refer to the child pages:
- [Wails Desktop Shell](Wails-Desktop-Shell) — Details on [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go), Wails desktop bindings (`Config`, `ChooseFolder`, `ChooseDataDir`, `RevealDataDir`, `Smoke`), in-process asset handlers, window state tracking, and smoke/measure scripts [go/desktop/main.go:73-135](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L73-L135).
- [Node-free Web Build (cmd/webbuild)](Node-free-Web-Build-cmd-webbuild) — Details on [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild), hash-verified npm tarball caching, esbuild bundling, and embedded UI distribution [docs/go-port/phase-4-desktop.md:33-43](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-4-desktop.md#L33-L43).
- [CI/CD and Installer Distribution](CI-CD-and-Installer-Distribution) — Details on GitHub Actions workflows (`release.yml`), matrix testing, cross-platform Wails builds, and artifact packaging [.github/workflows/release.yml:1-62](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L62).

---

## Desktop Shell & Packaging Architecture Overview
Worldloom is built using Wails v2 ([go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop)), embedding a Go server and native webview directly into a compact binary [go/desktop/main.go:1-3](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L1-L3). Unlike traditional Electron apps that run a local TCP server, Wails uses an in-process asset handler to serve frontend routes securely with a per-launch authentication token [go/desktop/main.go:81-84](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go#L81-L84). 

The build and packaging pipeline compiles frontend assets via [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild), packs embedded starter worlds via [go/cmd/syncstarters](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/syncstarters), and executes cross-platform Wails compilation [.github/workflows/release.yml:38-55](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L38-L55).

```mermaid
graph TD
  subgraph CodeEntitySpace["Code Entity Space"]
    wb["webBuildCmd<br/>`go/cmd/webbuild`"] --> ss["syncStartersCmd<br/>`go/cmd/syncstarters`"]
    ss --> wails["wailsBuild<br/>`go/desktop`"]
    wails --> rel["releaseWorkflow<br/>`.github/workflows/release.yml`"]
  end
  subgraph NaturalLanguageSpace["Natural Language Space"]
    NL1["Bundle React UI without Node"] --> NL2["Embed starter worlds into binary"] --> NL3["Compile cross-platform Wails desktop app"]
  end
  NL1 -.-> wb
  NL2 -.-> ss
  NL3 -.-> wails

  classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 1: High-level desktop build and release pipeline connecting Go commands to packaging workflows.*

**Sources:** [go/desktop/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/desktop/main.go), [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml), [docs/go-port/phase-4-desktop.md](https://github.com/reeper316099/Worldloom/blob/main/docs/go-port/phase-4-desktop.md)

---

## CI/CD and Release Pipelines
Automated validation and distribution are managed via GitHub Actions workflows. The CI pipeline executes cross-platform validation matrices covering linting, type-checking, Go unit tests, and Playwright end-to-end suites ([e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)) [.github/workflows/release.yml:1-62](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L62). The release workflow compiles unsigned binaries across `darwin/universal`, `windows/amd64`, and `linux/amd64`, archives them into standard formats (`.zip`, `.tar.gz`), and attaches them to GitHub Releases [.github/workflows/release.yml:12-61](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L12-L61).

### CI/CD Pipeline Execution
```mermaid
graph TD
  subgraph CodeEntitySpace["Code Entity Space"]
    dist["distJob<br/>`.github/workflows/release.yml`"] --> matrix["matrixOS<br/>`macos-latest`, `windows-latest`, `ubuntu-latest`"]
    matrix --> attach["attachJob<br/>`gh release upload`"]
  end
  subgraph NaturalLanguageSpace["Natural Language Space"]
    N1["Run multi-OS continuous integration and quality gates"] --> N2["Compile cross-platform Wails binaries and package archives"]
  end
  N1 -.-> dist
  N2 -.-> attach

  classDef default stroke:#000,fill:#fff,color:#000;
```
*Figure 2: Workflow mapping for continuous integration and release distribution.*

**Sources:** [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)

---

## Child Pages Reference
- [Wails Desktop Shell](Wails-Desktop-Shell)
- [Node-free Web Build (cmd/webbuild)](Node-free-Web-Build-cmd-webbuild)
- [CI/CD and Installer Distribution](CI-CD-and-Installer-Distribution)

---
