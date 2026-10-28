<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/web/src/screens/DataScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/DataScreen.tsx)
- [apps/web/src/screens/SettingsScreen.tsx](https://github.com/reeper316099/Worldloom/blob/main/apps/web/src/screens/SettingsScreen.tsx)
- [docs/SECURITY.md](https://github.com/reeper316099/Worldloom/blob/main/docs/SECURITY.md)
- [packages/jsonstore/src/codec.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/jsonstore/src/codec.ts)
- [packages/server/src/crypto-world.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/src/crypto-world.ts)
- [packages/server/test/encryption.test.ts](https://github.com/reeper316099/Worldloom/blob/main/packages/server/test/encryption.test.ts)

</details>



This page details the implementation of at-rest encryption, passphrase-based unlocking and locking, key derivation, and security hardening mechanisms in Worldloom. Spanning `packages/jsonstore/src/codec.ts` and `packages/server/src/crypto-world.ts`, these features ensure that sensitive campaign lore remains cryptographically protected when stored on local disk.

---

## 1. Cryptographic Architecture and Key Derivation

Worldloom implements opt-in, per-world encryption using AES-256-GCM symmetric encryption with keys wrapped via `scrypt` key derivation [docs/SECURITY.md:13-13] (`packages/jsonstore/src/codec.ts:14-37`, `packages/server/src/crypto-world.ts:32-58`).

### The Codec Interface

Per-file transformations are managed via the `Codec` interface defined in `packages/jsonstore/src/codec.ts:5-8`:

```typescript
export interface Codec {
  encode(plain: Uint8Array): Uint8Array;
  decode(raw: Uint8Array): Uint8Array;
}
```

Files are recognized as encrypted by inspecting a magic bytes header prefix `WLENC1\n` [packages/jsonstore/src/codec.ts:10-13]:

```typescript
const MAGIC = Buffer.from('WLENC1\n');
export const isEncrypted = (raw: Uint8Array) => 
  raw.length > MAGIC.length && Buffer.from(raw.subarray(0, MAGIC.length)).equals(MAGIC);
```

### AES-256-GCM Layout

`createAesCodec` instantiates an encryption-at-rest codec using a 32-byte data key [packages/jsonstore/src/codec.ts:14-37]. Every write generates a fresh 12-byte initialization vector (`iv`) via `crypto.randomBytes(12)`. 

The binary layout on disk consists of:
```
[ MAGIC (7 bytes) ] | [ IV (12 bytes) ] | [ Auth Tag (16 bytes) ] | [ Ciphertext (...) ]
```

During decoding, `crypto.createDecipheriv` verifies the GCM authentication tag, throwing an error if tampering or key mismatch occurs [packages/jsonstore/src/codec.ts:23-35].

### Key Derivation and Key Wrapping

To prevent the need to rewrite every file in a world repository when a user changes their passphrase, Worldloom separates the **data key** (which encrypts the files) from the **Key Encryption Key (KEK)** derived from the user's passphrase [packages/server/src/crypto-world.ts:40-41].

- **`scrypt` Derivation:** User passphrases are normalized using `NFKC` and processed through `crypto.scrypt` with a randomized 16-byte salt, cost parameter $N = 32768$, block size $r = 8$, and parallelization $p = 1$ [packages/server/src/crypto-world.ts:32-38].
- **Key Wrapping:** `wrapKey` encrypts the random 32-byte data key using the KEK via AES-256-GCM, persisting the resulting IV, auth tag, and ciphertext inside `crypto.json` [packages/server/src/crypto-world.ts:8-16, 40-47].
- **Key Unwrapping:** `unwrapKey` recovers the data key when a correct passphrase is provided; incorrect passphrases fail authentication and return `null` [packages/server/src/crypto-world.ts:49-58].

```
Title: Key Derivation and Encryption Pipeline
mermaid
graph TD
  Passphrase["Passphrase String"] -->|Normalize NFKC| Scrypt["crypto.scrypt()"]
  Salt["CryptoMeta.kdf.salt"] --> Scrypt
  Scrypt --> KEK["Key Encryption Key (KEK)"]
  
  KEK --> Unwrap["unwrapKey() / wrapKey()"]
  EncryptedDataKey["CryptoMeta.wrapped (CT, IV, Tag)"] --> Unwrap
  Unwrap --> DataKey["32-Byte Data Key"]
  
  DataKey --> AES["createAesCodec(key)"]
  PlainText["Plaintext File Buffer"] --> AES
  AES --> DiskFile["Encrypted Disk File (WLENC1 + IV + Tag + CT)"]
```

Sources: `packages/jsonstore/src/codec.ts:1-45`, `packages/server/src/crypto-world.ts:1-58`, `docs/SECURITY.md:13-13`

---

## 2. World State Transitions: Enabling, Locking, and Unlocking

World encryption states are recorded in `crypto.json` under the world root directory (`packages/server/src/crypto-world.ts:7-18`).

### Enabling Encryption

When a user enables encryption via `POST /worlds/:slug/encryption/enable`, the server:
1. Generates a new random 32-byte data key and a KEK derived from the provided passphrase.
2. Writes `crypto.json` containing the `CryptoMeta` record [packages/server/src/crypto-world.ts:22-30].
3. Executes `convertTree()` to encrypt all existing markdown files, JSON stores, and asset files in place [packages/server/src/crypto-world.ts:93-117].
4. **Filename Obfuscation:** Page markdown files are renamed from human-readable slugs (`<slug>.md`) to unique IDs (`<id>.md`) so that file names on disk do not leak page titles [packages/server/src/crypto-world.ts:105-109].
5. Purges plaintext backups under `backups/` to eliminate unencrypted artifacts [packages/server/test/encryption.test.ts:61].

### Locking and Unlocking Flow

- **Locking (`POST /worlds/:slug/lock`):** Discards the in-memory data key for the world. Subsequent read or write operations receive a `423 Locked` HTTP status code or an error code of `locked` [packages/server/test/encryption.test.ts:77-78]. The world name is hidden in listings, replaced by the user-defined `label` stored in `CryptoMeta` [packages/server/test/encryption.test.ts:80].
- **Unlocking (`POST /worlds/:slug/unlock`):** Accepts a passphrase, invokes `unwrapKey()`, and if successful, restores the data key in memory, returning the world to an active state [packages/server/test/encryption.test.ts:88-92]. Brute-force protection throttles failed unlock attempts [packages/server/test/encryption.test.ts:85-86].

```
Title: World State Transition Flow
mermaid
stateDiagram-v2
  [*] --> Plaintext: World Creation
  Plaintext --> EncryptedUnlocked: POST /encryption/enable (convertTree)
  EncryptedUnlocked --> EncryptedLocked: POST /lock (drop dataKey)
  EncryptedLocked --> EncryptedUnlocked: POST /unlock (unwrapKey)
  EncryptedUnlocked --> Plaintext: POST /encryption/disable (convertTree)
```

Sources: `packages/server/src/crypto-world.ts:22-117`, `packages/server/test/encryption.test.ts:56-100`

---

## 3. At-Rest Security and Application Hardening

In addition to per-world encryption codecs, Worldloom enforces defense-in-depth security across the API and Electron boundaries [docs/SECURITY.md:3-8].

### Network and Process Isolation
- **No Remote Telemetry:** The application operates entirely offline. The only network exception is an optional local loopback integration with Lorekeeper (`http://127.0.0.1`) [docs/SECURITY.md:3-3].
- **Electron Sandboxing:** The desktop shell launches with `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true` [docs/SECURITY.md:4-4].

### API and Token Authentication
- **Ephemeral Bearer Tokens:** The Fastify backend binds to `127.0.0.1` on an ephemeral port. Every `/api` route requires a per-launch random bearer token evaluated using constant-time string comparison [docs/SECURITY.md:5-5].
- **Content Security Policy (CSP):** The web UI is served with a strict CSP header [docs/SECURITY.md:6-6]:
  ```http
  default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self'; object-src 'none'; frame-ancestors 'none'
  ```
- **Asset Sanitization:** Uploaded images and media are validated via magic bytes, content-addressed, size-limited, and served with a sandboxing CSP and `nosniff` directives [docs/SECURITY.md:7-7].

### Auto-Lock Idle Security

The React frontend supports automatic locking of decrypted worlds after periods of inactivity, configured in `SettingsScreen.tsx`:

```typescript
interface Settings { autoLockMinutes: number; hideTitles: boolean; ... }
```
[apps/web/src/screens/SettingsScreen.tsx:6]

Users can select idle timeouts (5 minutes, 15 minutes, 1 hour, or never) via `SettingsScreen` [apps/web/src/screens/SettingsScreen.tsx:58-62], instructing the client to issue a lock command upon user inactivity.

Sources: `docs/SECURITY.md:1-14`, `apps/web/src/screens/SettingsScreen.tsx:1-75`
