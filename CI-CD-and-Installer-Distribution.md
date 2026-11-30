# CI/CD and Installer Distribution

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Worldloom/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)
- [e2e/app.spec.ts](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts)
- [go/internal/ui/dist/.gitkeep](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist/.gitkeep)

</details>



## Purpose and Scope

This page documents the continuous integration, testing, and release distribution pipelines for Worldloom. The system uses GitHub Actions workflows defined in [.github/workflows/ci.yml:1-75](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L75) and [.github/workflows/release.yml:1-88](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L88) to automate cross-platform Go linting, unit/race testing, Node.js lint/typecheck/unit testing, Playwright end-to-end testing, Wails desktop compilation, and GitHub Release asset publishing.

Sources: [.github/workflows/ci.yml:1-75](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L75), [.github/workflows/release.yml:1-88](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L88)

---

## Continuous Integration Pipeline (`ci.yml`)

The continuous integration pipeline triggers on every push and pull request [.github/workflows/ci.yml:1-2](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L2) and runs across two parallel jobs: `go` and `web` [.github/workflows/ci.yml:4-49](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L4-L49).

### The `go` Job Matrix

The `go` job runs on a matrix of three runners: `ubuntu-latest`, `windows-latest`, and `macos-latest` [.github/workflows/ci.yml:4-10](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L4-L10). 

1. **Setup & Dependencies**: Checks out the codebase, sets up Go using the version specified in [go/go.mod](https://github.com/reeper316099/Worldloom/blob/main/go/go.mod), and installs Linux system webview dependencies (`libgtk-3-dev`, `libwebkit2gtk-4.1-dev`, `xvfb`) when running on Linux [.github/workflows/ci.yml:15-23](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L15-L23).
2. **Web Bundle Pre-step**: Executes `go run ./cmd/webbuild` inside the `go` module working directory to compile the React frontend into static assets before testing or desktop builds [.github/workflows/ci.yml:24-25](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L24-L25).
3. **Go Quality Checks**: Executes `go vet ./...` and runs standard test suites via `go test ./...` [.github/workflows/ci.yml:26-28](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L26-L28).
4. **Race Detection**: On Linux runners, runs a short race-condition detector with `go test -race -short ./...` [.github/workflows/ci.yml:31-33](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L31-L33).
5. **Desktop Smoke Tests**: Installs Wails (`github.com/wailsapp/wails/v2/cmd/wails@v2.17.1`), compiles the desktop binary using `wails build`, and runs headless smoke checks via `desktop/smoke.sh` (wrapped with `xvfb-run` on Linux) [.github/workflows/ci.yml:34-45](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L34-L45).

### The `web` Job and End-to-End Tests

The `web` job runs on `ubuntu-latest` and handles frontend quality gates and browser automation [.github/workflows/ci.yml:47-49](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L47-L49).

1. **Node Environment**: Sets up Node.js version 22 with npm caching [.github/workflows/ci.yml:56-59](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L56-L59).
2. **Frontend Lints & Tests**: Runs `npm ci`, `npm run lint`, `npm run typecheck`, and unit tests via `npm test` [.github/workflows/ci.yml:60-63](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L60-L63).
3. **Server Compilation**: Compiles the Go backend server with embedded UI assets (`go run ./cmd/webbuild && go build -o bin/worldloom-server ./cmd/worldloom-server`) [.github/workflows/ci.yml:64-66](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L64-L66).
4. **Playwright Integration**: Installs Chromium dependencies and executes `npx playwright test` [.github/workflows/ci.yml:67-68](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L67-L68) driven by the test harness in [e2e/app.spec.ts:1-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L129).
5. **Failure Artifacts**: Uploads `test-results` if any validation step fails [.github/workflows/ci.yml:71-75](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L71-L75).

```mermaid
graph TD
    subgraph "CIWorkflow[ci.yml]"
        GoJob["GoJobMatrix"] --> SetupGo["actions/setup-go@v5"]
        SetupGo --> WebBuildGo["go run ./cmd/webbuild"]
        WebBuildGo --> GoTest["go test ./..."]
        GoTest --> RaceTest["go test -race -short"]
        RaceTest --> WailsBuild["wails build"]
        WailsBuild --> Smoke["desktop/smoke.sh"]
        
        WebJob["WebJob[ubuntu-latest]"] --> SetupNode["actions/setup-node@v4"]
        SetupNode --> NpmChecks["npm ci / lint / typecheck"]
        NpmChecks --> BuildServer["go build worldloom-server"]
        BuildServer --> Playwright["npx playwright test"]
        Playwright --> FailArtifacts["actions/upload-artifact@v4"]
    end
```
Sources: [.github/workflows/ci.yml:1-75](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L75), [e2e/app.spec.ts:1-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L129)

---

## Release and Artifact Distribution (`release.yml`)

Releases are triggered by pushing version tags matching `v*` or manually via GitHub `workflow_dispatch` with an optional `tag` input [.github/workflows/release.yml:1-10](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L10). The workflow consists of two sequential jobs: `dist` and `attach` [.github/workflows/release.yml:12-88](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L12-L88).

### The `dist` Job

The `dist` job uses a matrix strategy to build native packages across platforms [.github/workflows/release.yml:13-24](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L13-L24):
- `macos-latest` -> `darwin/universal`
- `windows-latest` -> `windows/amd64`
- `ubuntu-latest` -> `linux/amd64`

Steps executed per runner:
1. **Toolchain Initialization**: Sets up Go and installs Wails CLI `v2.17.1` [.github/workflows/release.yml:30-40](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L30-L40).
2. **Version Resolution**: Computes the semantic version string from `GITHUB_REF_NAME` or dispatch inputs [.github/workflows/release.yml:41-43](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L41-L43).
3. **Asset Generation**: Runs `go run ./cmd/webbuild` and `go run ./cmd/syncstarters` to bundle frontend assets and starter worlds into the Go binary [.github/workflows/release.yml:46-47](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L46-L47).
4. **Wails Compilation**: Executes `wails build -clean -trimpath -platform ... -ldflags "-s -w"` within the [go/desktop](https://github.com/reeper316099/Worldloom/blob/main/go/desktop) working directory [.github/workflows/release.yml:48-49](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L48-L49).
5. **Platform Packaging**: Archives binaries into platform-specific distribution formats inside `go/dist/`:
   - **macOS**: `ditto` archives `Worldloom.app` into a universal `.zip` [.github/workflows/release.yml:52](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L52).
   - **Windows**: `7z` compresses `Worldloom.exe` into a `.zip` bundle [.github/workflows/release.yml:53](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L53).
   - **Linux**: `tar` packs the `Worldloom` binary into a `.tar.gz` archive [.github/workflows/release.yml:54](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L54).
6. **Artifact Upload**: Uploads generated archives using `actions/upload-artifact@v4` [.github/workflows/release.yml:57-61](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L57-L61).

### The `attach` Job

The `attach` job runs on `ubuntu-latest` after `dist` completes successfully [.github/workflows/release.yml:63-66](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L63-L66).
1. **Download Artifacts**: Downloads all build artifacts matching `worldloom-*` into a merged staging folder [.github/workflows/release.yml:73-77](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L73-L77).
2. **GitHub Release Publication**: Uses the GitHub CLI (`gh`) to verify if the release tag exists. If absent, it creates a draft release (`gh release create --draft`) [.github/workflows/release.yml:84-87](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L84-L87).
3. **Asset Attachment**: Uploads all binaries in the builds folder to the target release via `gh release upload` [.github/workflows/release.yml:88](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L88).

```mermaid
graph TD
    subgraph "ReleaseWorkflow[release.yml]"
        Dist["DistJobMatrix[darwin/windows/linux]"] --> SetupWails["go install wails@v2.17.1"]
        SetupWails --> Prebuild["go run cmd/webbuild & syncstarters"]
        Prebuild --> WailsCompile["wails build"]
        WailsCompile --> Archive["Package Zip/Tar.gz"]
        Archive --> UploadDist["actions/upload-artifact@v4"]
        
        UploadDist --> Attach["AttachJob[ubuntu-latest]"]
        Attach --> DownloadAll["actions/download-artifact@v4"]
        DownloadAll --> CheckRelease["gh release view / create"]
        CheckRelease --> UploadRelease["gh release upload"]
    end
```
Sources: [.github/workflows/release.yml:1-88](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L88)

---

## End-to-End Test Runner Integration

The Playwright integration test harness ([e2e/app.spec.ts:1-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L129)) exercises the compiled Go backend in headless testing scenarios:
- Spawns `worldloom-server` binaries with ephemeral data directories, random ports, and injection tokens (`TOKEN`) [.github/workflows/ci.yml:64-70](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L64-L70), [e2e/app.spec.ts:24-34](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L24-L34).
- Drives headless Chromium instances to execute UI onboarding, spoiler gating, editor interactions, and graph rendering validations [e2e/app.spec.ts:30-111](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L30-L111).

Sources: [.github/workflows/ci.yml:64-70](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L64-L70), [e2e/app.spec.ts:1-129](https://github.com/reeper316099/Worldloom/blob/main/e2e/app.spec.ts#L1-L129)

---
