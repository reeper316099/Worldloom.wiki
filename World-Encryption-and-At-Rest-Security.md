# World Encryption and At-Rest Security

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Worldloom/blob/main/README.md)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [docs/SPOILERS.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SPOILERS.md)
- [go/internal/server/cryptoworld.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go)
- [go/internal/server/encryption_test.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go)
- [package-lock.json](https://github.com/reeper316099/Worldloom/blob/main/package-lock.json)

</details>



This page details the implementation of at-rest encryption, passphrase-based unlocking and locking, key derivation, and security hardening mechanisms in Worldloom. Spanning [go/internal/server/cryptoworld.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go) and the `jsonstore` codec ([go/internal/jsonstore/codec.go](https://github.com/reeper316099/Worldloom/blob/main/go/internal/jsonstore/codec.go)), these features ensure that sensitive campaign lore remains cryptographically protected when stored on local disk [docs/SECURITY.md:14-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L14).

---

## 1. Cryptographic Architecture and Key Derivation

Worldloom implements opt-in, per-world encryption using AES-256-GCM symmetric encryption with keys wrapped via `scrypt` key derivation [go/internal/server/cryptoworld.go:39-46](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L39-L46), [go/internal/server/cryptoworld.go:76-88](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L76-L88).

### The Codec and Encryption Headers

Per-file transformations are managed via codecs provided by the `jsonstore` package. Files are recognized as encrypted by inspecting a magic bytes header prefix (`WLENC1\n`) [go/internal/server/cryptoworld.go:199-199](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L199).

### AES-256-GCM Layout and Sealing

`jsonstore.NewAESCodec` instantiates an encryption-at-rest codec using a 32-byte data key. Every write generates a fresh initialization vector (`iv`), and GCM seals the ciphertext along with an authentication tag.

During decoding, GCM verifies the authentication tag, returning an error if tampering or key mismatch occurs [go/internal/server/encryption_test.go:134-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L134-L144).

### Key Derivation and Key Wrapping

To prevent the need to rewrite every file in a world repository when a user changes their passphrase, Worldloom separates the **data key** (which encrypts the files) from the **Key Encryption Key (KEK)** derived from the user's passphrase [go/internal/server/cryptoworld.go:90-103](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L90-L103).

- **`scrypt` Derivation:** User passphrases are normalized using Unicode NFKC (`norm.NFKC.String`) and processed through `scrypt.Key` with a randomized 16-byte salt, cost parameter $N$, block size $r = 8$, and parallelization $p = 1$ [go/internal/server/cryptoworld.go:76-82](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L76-L82), [go/internal/server/cryptoworld.go:84-88](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L84-L88).
- **Key Wrapping:** `wrapKey` encrypts the random 32-byte data key using the KEK via AES-256-GCM, persisting the resulting IV, auth tag, and ciphertext inside `crypto.json` (`CryptoMeta`) [go/internal/server/cryptoworld.go:39-46](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L39-L46), [go/internal/server/cryptoworld.go:90-103](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L90-L103).
- **Key Unwrapping:** `unwrapKey` recovers the data key when a correct passphrase is provided; incorrect passphrases fail authentication and return `nil` [go/internal/server/cryptoworld.go:106-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L106-L124).

Title: "Key Derivation and Encryption Pipeline"
```mermaid
graph TD
  Passphrase["Passphrase String"] -->|Normalize NFKC| Scrypt["scrypt.Key()"]
  Salt["CryptoMeta.KDF.Salt"] --> Scrypt
  Scrypt --> KEK["Key Encryption Key (KEK)"]
  
  KEK --> Unwrap["unwrapKey() / wrapKey()"]
  EncryptedDataKey["CryptoMeta.Wrapped (CT, IV, Tag)"] --> Unwrap
  Unwrap --> DataKey["32-Byte Data Key"]
  
  DataKey --> AES["jsonstore.NewAESCodec(key)"]
  PlainText["Plaintext File Buffer"] --> AES
  AES --> DiskFile["Encrypted Disk File (WLENC1 + IV + Tag + CT)"]
```
Sources: [go/internal/server/cryptoworld.go:22-124](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L22-L124), [docs/SECURITY.md:14-14](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L14)

---

## 2. World State Transitions: Enabling, Locking, and Unlocking

World encryption states are recorded in `crypto.json` (`CryptoFile`) under the world root directory [go/internal/server/cryptoworld.go:22-46](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L22-L46).

### Enabling Encryption

When a user enables encryption via a request to the server, the process executes the following steps [go/internal/server/encryption_test.go:60-62](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L60-L62):
1. Generates a new random 32-byte data key and a KEK derived from the provided passphrase.
2. Writes `crypto.json` containing the `CryptoMeta` record [go/internal/server/cryptoworld.go:66-74](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L66-L74).
3. Executes `convertTree()` to encrypt all existing markdown files, JSON stores, and asset files in place [go/internal/server/cryptoworld.go:176-249](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L176-L249).
4. **Filename Obfuscation:** Page markdown files are renamed from human-readable slugs (`<slug>.md`) to unique IDs (`<id>.md`) so that file names on disk do not leak page titles [go/internal/server/cryptoworld.go:215-225](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L215-L225).
5. Purges plaintext backups under `backups/` to eliminate unencrypted artifacts [go/internal/server/encryption_test.go:49-51](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L49-L51), [go/internal/server/encryption_test.go:66-68](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L66-L68).

### Locking and Unlocking Flow

- **Locking (`POST /worlds/:slug/lock`):** Discards the in-memory data key for the world. Subsequent read or write operations receive a `423 Locked` HTTP status code or an error code of `locked` [go/internal/server/encryption_test.go:88-93](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L88-L93). The world name is hidden in listings, replaced by the user-defined `label` stored in `CryptoMeta` [go/internal/server/encryption_test.go:94-103](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L94-L103).
- **Unlocking (`POST /worlds/:slug/unlock`):** Accepts a passphrase, invokes `unwrapKey()`, and if successful, restores the data key in memory, returning the world to an active state [go/internal/server/encryption_test.go:106-115](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L106-L115). Brute-force protection and rate limiting throttle failed unlock attempts [go/internal/server/encryption_test.go:109-111](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L109-L111).

Title: "World State Transition Flow"
```mermaid
stateDiagram-v2
  [*] --> Plaintext: World Creation
  Plaintext --> EncryptedUnlocked: POST /encryption/enable (convertTree)
  EncryptedUnlocked --> EncryptedLocked: POST /lock (drop dataKey)
  EncryptedLocked --> EncryptedUnlocked: POST /unlock (unwrapKey)
  EncryptedUnlocked --> Plaintext: POST /encryption/disable (convertTree)
```
Sources: [go/internal/server/cryptoworld.go:176-249](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L176-L249), [go/internal/server/encryption_test.go:34-129](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L34-L129)

---

## 3. At-Rest Security, Tampering, and Application Hardening

In addition to per-world encryption codecs, Worldloom enforces defense-in-depth security across the API and desktop shell boundaries [docs/SECURITY.md:3-8](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L3-L8).

### Tampering Detection and Integrity
If an encrypted file on disk is modified or corrupted (e.g., bit flips in ciphertext or tags), `WorldRepo` ingestion catches the decryption failure during file loading [go/internal/server/encryption_test.go:131-144](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L131-L144). The health report exposes these via `fileErrors` while maintaining valid pages in memory [go/internal/server/encryption_test.go:140-147](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L140-L147). Restoring the correct file content allows the health check to clear automatically [go/internal/server/encryption_test.go:148-152](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L148-L152).

### Passphrase Management
Users can update their passphrase using `POST /worlds/:slug/encryption/change` without rewriting all underlying world files [go/internal/server/cryptoworld.go:90-90](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/cryptoworld.go#L90), [go/internal/server/encryption_test.go:154-165](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L154-L165). This operation re-wraps the existing data key with a newly derived KEK generated from the new passphrase, leaving file modification timestamps untouched [go/internal/server/encryption_test.go:163-165](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L163-L165).

### Network and Process Isolation
- **No Remote Telemetry:** The application operates entirely offline. The only network exception is an optional local loopback integration with Lorekeeper (`http://127.0.0.1`) [docs/SECURITY.md:3-3](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L3).
- **Desktop Shell:** The Wails app serves the UI and API in-process through its custom asset handler: **no TCP port is opened** [docs/SECURITY.md:4-4](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L4).
- **API and Token Authentication:** Every `/api` route requires a per-launch random bearer token evaluated using constant-time string comparison [docs/SECURITY.md:5-5](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L5).
- **Content Security Policy (CSP):** The web UI is served with a strict CSP header disallowing unsafe-eval and remote sources [docs/SECURITY.md:6-6](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L6).
- **Asset Sanitization:** Uploaded images and media are validated via magic bytes, content-addressed, size-limited, and served with a sandboxing CSP and `nosniff` directives [docs/SECURITY.md:7-7](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L7).

Sources: [docs/SECURITY.md:1-15](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md#L1-L15), [go/internal/server/encryption_test.go:131-171](https://github.com/reeper316099/Worldloom/blob/main/go/internal/server/encryption_test.go#L131-L171)

---
