# Node-free Web Build (cmd/webbuild)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/vite.config.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts)
- [go/cmd/webbuild/main.go](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go)
- [go/internal/ui/ui.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go)

</details>



## Purpose and Scope

Worldloom features a native Go command, [go/cmd/webbuild](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild), designed to compile the React frontend ([apps/web](https://github.com/reeper316099/Worldloom/blob/main/apps/web)) completely independently of Node.js and npm [go/cmd/webbuild/main.go:1-10](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L1-L10). This section details the architecture of the Node-free build pipeline, including lockfile parsing, dependency closure resolution, cryptographic tarball verification, tarball extraction safety guardrails, `esbuild` integration, binary embedding via [go/internal/ui/ui.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go) [go/internal/ui/ui.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L1-L22), and the Vite development server configuration [apps/web/vite.config.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L1-L15).

Sources: [go/cmd/webbuild/main.go:1-10](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L1-L10), [go/internal/ui/ui.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L1-L22), [apps/web/vite.config.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L1-L15)

---

## 1. Build Pipeline and Dependency Closure

The build utility `cmd/webbuild` runs via `go run ./cmd/webbuild` or `go run ./cmd/webbuild -dev` [go/cmd/webbuild/main.go:8-9](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L8-L9). It parses the root [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json) file to identify exact locked versions of all dependencies required by the web application [go/cmd/webbuild/main.go:3-5](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L3-L5). 

The traversal is handled by the `closure()` function, which mimics Node's module resolution algorithm over the lockfile's install tree [go/cmd/webbuild/main.go:71-120](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L71-L120). It evaluates dependencies, optional dependencies, and peer dependencies recursively, accumulating a deduplicated, alphabetically sorted list of package keys [go/cmd/webbuild/main.go:90-120](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L90-L120).

```mermaid
graph TD
    Lock["package-lock.json"] --> Cls["go/cmd/webbuild.closure()"]
    Cls --> KeyList["Sorted Package Keys"]
    KeyList --> Fch["go/cmd/webbuild.fetch()"]
    Fch --> Cache["User Cache Dir (worldloom-webbuild)"]
    Cache --> Unp["go/cmd/webbuild.unpack()"]
    Unp --> Vendor[".webvendor Tree"]
    Vendor --> Esbuild["evanw/esbuild.api.Build()"]
    Esbuild --> Output["go/internal/ui/dist"]
```
*Figure 1: High-level code execution flow from [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json) parsing to `esbuild` bundling.*

Sources: [go/cmd/webbuild/main.go:3-9](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L3-L9), [go/cmd/webbuild/main.go:71-120](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L71-L120)

---

## 2. Integrity Verification and Secure Fetching

Before any package tarball is unpacked, `cmd/webbuild` guarantees authenticity and integrity using hashes recorded in the lockfile [go/cmd/webbuild/main.go:3-5](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L3-L5). 

The `fetch()` function checks a local cache directory (`os.UserCacheDir()/worldloom-webbuild`) for previously downloaded archives [go/cmd/webbuild/main.go:63-70](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L63-L70), [go/cmd/webbuild/main.go:148-153](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L148-L153). If a cached `.tgz` file exists, its content is verified against the expected integrity string [go/cmd/webbuild/main.go:151](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L151). If missing or invalid, it enforces HTTPS URLs (`strings.HasPrefix(p.Resolved, "https://")`) before downloading [go/cmd/webbuild/main.go:154-156](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L154-L156).

Cryptographic checks are executed by `checkIntegrity()`, which supports `sha512` and `sha1` algorithms [go/cmd/webbuild/main.go:122-144](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L122-L144). It computes the hash of the downloaded byte slice and compares the base64-encoded checksum against the lockfile entry [go/cmd/webbuild/main.go:123-142](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L123-L142).

Sources: [go/cmd/webbuild/main.go:63-70](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L63-L70), [go/cmd/webbuild/main.go:122-144](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L122-L144), [go/cmd/webbuild/main.go:148-175](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L148-L175)

---

## 3. Tarball Unpacking and Safety Guardrails

Once verified, tarballs are extracted into the vendor directory (`.webvendor`) via `unpack()` [go/cmd/webbuild/main.go:59](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L59), [go/cmd/webbuild/main.go:178-216](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L178-L216). 

To prevent path traversal vulnerabilities (Zip/Tar Slip attacks), `unpack()` implements strict validation on every tar entry header [go/cmd/webbuild/main.go:195-202](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L195-L202). It strips the top-level directory prefix (typically `package/`), resolves target paths using `filepath.Join()`, and asserts that the resulting destination path strictly maintains the expected root prefix [go/cmd/webbuild/main.go:195-202](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L195-L202). Additionally, non-regular files (such as symbolic links, devices, or hard links) are ignored, and file streams are capped via `io.LimitReader` to prevent resource exhaustion [go/cmd/webbuild/main.go:192-194](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L192-L194), [go/cmd/webbuild/main.go:210](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L210).

Sources: [go/cmd/webbuild/main.go:59](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L59), [go/cmd/webbuild/main.go:178-216](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L178-L216)

---

## 4. Esbuild Bundling and Binary Embedding

After vendoring dependencies, `cmd/webbuild` invokes the Go API of `evanw/esbuild` (`api.Build`) to bundle [apps/web/src/main.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/main.tsx) into static assets [go/cmd/webbuild/main.go:34](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L34) (not fully shown in lines 1-231, but managed by the build controller). 

The compiled output is placed directly into [go/internal/ui/dist](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/dist) [go/cmd/webbuild/main.go:58](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L58). The [go/internal/ui](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui) package then embeds these static files into the compiled Go binary using Go's standard `embed` directive [go/internal/ui/ui.go:9-10](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L9-L10)`:

```go
//go:embed all:dist
var embedded embed.FS
```

The package exposes `FS() fs.FS`, which returns a sub-filesystem rooted at `dist` if and only if `index.html` is present, allowing binaries to run self-contained without external static folders [go/internal/ui/ui.go:12-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L12-L22).

Sources: [go/cmd/webbuild/main.go:34](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L34), [go/cmd/webbuild/main.go:58](https://github.com/reeper316099/Worldloom/blob/main/go/cmd/webbuild/main.go#L58), [go/internal/ui/ui.go:1-22](https://github.com/reeper316099/Worldloom/blob/main/go/internal/ui/ui.go#L1-L22)

---

## 5. Development Workflow and Vite Configuration

For local development where hot module replacement (HMR) is required, Worldloom relies on Vite rather than `cmd/webbuild` [apps/web/vite.config.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L1-L15). 

The Vite configuration ([apps/web/vite.config.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts)) establishes a development server running on port `5173`, configured with a proxy routing API requests (`/api` and `/healthz`) to the local Worldloom Go backend running on port `4777 [apps/web/vite.config.ts:11-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L11-L15):

```mermaid
graph LR
    Browser["Browser (Port 5173)"] --> ViteServer["Vite Dev Server apps/web/vite.config.ts"]
    ViteServer -->|"/api/*"| Proxy["Proxy Target: http://127.0.0.1:4777"]
    Proxy --> GoBackend["Worldloom Server (go/cmd/worldloom-server)"]
```
*Figure 2: Development proxy mapping between the Vite dev server and the Go backend.*

Furthermore, [apps/web/vite.config.ts](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts) injects a development-only Content Security Policy (`devCsp`) plugin during `serve` mode to permit inline scripts and WebSocket connections needed by HMR [apps/web/vite.config.ts:4-9](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L4-L9). Production builds receive their strict CSP headers directly from the Go server HTTP layer [apps/web/vite.config.ts:4-5](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L4-L5).

Sources: [apps/web/vite.config.ts:1-15](https://github.com/reeper316099/Worldloom/blob/main/apps/web/vite.config.ts#L1-L15)

---
