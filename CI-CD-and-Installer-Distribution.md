<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Worldloom/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml)
- [apps/desktop/package.json](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json)
- [apps/desktop/tsconfig.json](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/tsconfig.json)

</details>



## Purpose and Scope

This page covers the continuous integration, continuous delivery, and desktop installer packaging pipelines for Worldloom. The system relies on GitHub Actions workflows (`ci.yml` and `release.yml`) and `electron-builder` configurations defined in `apps/desktop/package.json` to lint, typecheck, test, and distribute unsigned or ad-hoc signed native installers across Linux, Windows, and macOS.

Sources: [.github/workflows/ci.yml:1-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L32), [.github/workflows/release.yml:1-83](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L83), [apps/desktop/package.json:1-63](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L1-L63)

---

## Continuous Integration (`ci.yml`)

The continuous integration pipeline runs on every push and pull request via [.github/workflows/ci.yml:1-2](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L2) using a matrix strategy across three operating systems: `ubuntu-latest`, `windows-latest`, and `macos-latest` [.github/workflows/ci.yml:4-9](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L4-L9).

### Workflow Execution Steps

1. **Environment Setup**: Checks out the code and sets up Node.js version 22 with npm caching enabled [.github/workflows/ci.yml:11-15](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L11-L15).
2. **Dependencies**: Executes `npm ci` to install locked dependencies [.github/workflows/ci.yml:16](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L16).
3. **Quality Gates**: Runs `npm run lint`, `npm run typecheck`, and `npm test` [.github/workflows/ci.yml:17-19](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L17-L19).
4. **End-to-End (E2E) Testing**:
   - On macOS and Windows, runs `npm run e2e` directly against the built Electron application [.github/workflows/ci.yml:20-22](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L20-L22).
   - On Linux runners, execution is wrapped with `xvfb-run --auto-servernum` to provide a virtual frame buffer necessary for running headless Electron instances, passing `CI: 'true'` in the environment [.github/workflows/ci.yml:23-27](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L23-L27).
5. **Artifact Upload**: If any step fails, test results and failure artifacts under `test-results` are uploaded via `actions/upload-artifact@v4` [.github/workflows/ci.yml:28-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L28-L32).

```mermaid
graph TD
    subgraph "CIWorkflow"
        A["CheckoutCode"] --> B["SetupNode"]
        B --> C["NpmCi"]
        C --> D["NpmRunLint"]
        C --> E["NpmRunTypecheck"]
        C --> F["NpmTest"]
        F --> G{"IsLinuxRunner"}
        G -->|Yes| H["XvfbRunE2E"]
        G -->|No| I["StandardE2E"]
        H --> J["UploadArtifactOnError"]
        I --> J["UploadArtifactOnError"]
    end
```
Sources: [.github/workflows/ci.yml:1-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/ci.yml#L1-L32)

---

## Release and Artifact Distribution (`release.yml`)

Releases are triggered either by pushing a version tag matching `v*` or manually via `workflow_dispatch` with an optional `tag` input [.github/workflows/release.yml:1-10](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L10). The pipeline is divided into two primary jobs: `dist` and `attach` [.github/workflows/release.yml:12-60](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L12-L60).

### The `dist` Job

The `dist` job runs in parallel across all three operating systems using a matrix strategy [.github/workflows/release.yml:13-18](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L13-L18). 

- **Secret Sanitization**: Unset repository secrets are passed as empty strings by GitHub Actions. Shell logic unsets variables like `CSC_LINK` if empty, preventing `electron-builder` from attempting to read an empty string as a file path [.github/workflows/release.yml:27-32](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L27-L32).
- **Version Tag Resolution**: Resolves the target tag from GitHub events or `GITHUB_REF_NAME` and dynamically injects version metadata if a tag is present via `-c.extraMetadata.version` [.github/workflows/release.yml:34-37](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L34-L37).
- **Build Execution**: Invokes `npm run dist -w @worldloom/desktop -- --publish never` with `CSC_IDENTITY_AUTO_DISCOVERY: 'false'` [.github/workflows/release.yml:38-46](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L38-L46).
- **Artifact Archival**: Uploads all built installers (`.dmg`, `.zip`, `.exe`, `.AppImage`, `.deb`) matching `apps/desktop/release/*` [.github/workflows/release.yml:47-56](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L47-L56).

### The `attach` Job

The `attach` job depends on the completion of the `dist` job and runs on `ubuntu-latest` [.github/workflows/release.yml:58-61](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L58-L61).

- **Download**: Downloads all artifacts matching pattern `worldloom-*` and merges them into an `installers/` directory [.github/workflows/release.yml:68-72](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L68-L72).
- **GitHub Release Sync**: Uses the GitHub CLI (`gh`) to check if a release for the given tag exists. If it does not exist, it creates a draft release (`--draft`) with release notes [.github/workflows/release.yml:80-82](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L80-L82).
- **Asset Upload**: Uploads all binaries in `installers/*` to the release using `gh release upload` [.github/workflows/release.yml:83](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L83).

```mermaid
graph TD
    subgraph "ReleaseWorkflow"
        K["DistJobMatrix"] --> L["SanitizeSecrets"]
        L --> M["ResolveTagVersion"]
        M --> N["RunElectronBuilder"]
        N --> O["UploadReleaseArtifacts"]
        O --> P["AttachJob"]
        P --> Q["DownloadArtifacts"]
        Q --> R{"ReleaseExists"}
        R -->|No| S["GhReleaseCreateDraft"]
        R -->|Yes| T["GhReleaseUploadAssets"]
        S --> T
    end
```
Sources: [.github/workflows/release.yml:1-83](https://github.com/reeper316099/Worldloom/blob/main/.github/workflows/release.yml#L1-L83)

---

## Electron Builder Targets and Configuration (`apps/desktop/package.json`)

Desktop packaging parameters are centralized in `apps/desktop/package.json` under the `"build"` configuration key [apps/desktop/package.json:19-56](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L19-L56).

### Packaging Configuration Parameters

- **App ID & Product Name**: Configured as `dev.worldloom.app` and `Worldloom` respectively [apps/desktop/package.json:20-21](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L20-L21).
- **ASAR Archive**: `asar` is explicitly set to `false` to keep file extraction transparent for local data integration [apps/desktop/package.json:22](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L22).
- **Directories**: Output artifacts are written to the `release` directory [apps/desktop/package.json:23-25](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L23-L25).
- **Platform-Specific Targets**:
  - **macOS (`mac`)**: Targets `dmg` and `zip` archives under the `public.app-category.productivity` category [apps/desktop/package.json:30-36](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L30-L36).
  - **Windows (`win`)**: Targets `nsis` installer and `zip` bundles [apps/desktop/package.json:38-43](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L38-L43).
  - **Linux (`linux`)**: Targets `AppImage` and `deb` formats under the `Office` category with executable name `worldloom` [apps/desktop/package.json:44-52](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L44-L52).
- **Post-Pack Hook**: Configures `afterPack` to point to `../../scripts/adhoc-sign.cjs` for local/unsigned signing handling [apps/desktop/package.json:55](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L55).

```mermaid
graph TD
    subgraph "ElectronBuilderConfig"
        U["PackageJsonBuild"] --> V["MacTargets"]
        U --> W["WinTargets"]
        U --> X["LinuxTargets"]
        V --> V1["dmg"]
        V --> V2["zip"]
        W --> W1["nsis"]
        W --> W2["zip"]
        X --> X1["AppImage"]
        X --> X2["deb"]
        U --> Y["AdhocSignHook"]
    end
```
Sources: [apps/desktop/package.json:19-56](https://github.com/reeper316099/Worldloom/blob/main/apps/desktop/package.json#L19-L56)
