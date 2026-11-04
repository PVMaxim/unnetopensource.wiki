# Storage Encryption & Cryptographic Architecture

The United Wallet implements a multi-tier cryptographic storage architecture designed to protect sensitive credentials, private card keys, and application state across persistent and session storage.

The subsystem replaces legacy plaintext and static-key `localStorage` storage with browser-isolated **AES-GCM** authenticated encryption inside **IndexedDB**, off-main-thread **Web Worker** key derivation, and a zero-downtime **automatic data migration pipeline**.

---

## 1. Cryptographic Architecture Overview

```
Application State / Credentials
              │
              ├── [Persistent State] ───────> Tier 1: IndexedDB (AES-GCM 256-bit, Non-extractable MasterKey)
              │                                      src/api/indexeddb-storage.ts
              │
              ├── [Off-Thread Crypto] ──────> Tier 2: Web Worker Crypto (PBKDF2 SHA-256 + gcm:v2)
              │                                      src/api/async-crypto.ts & src/workers/crypto-worker.ts
              │
              ├── [Session Cache] ──────────> Tier 3: Encrypted Session Storage (sessionStorage)
              │                                      src/api/session-storage.ts
              │
              └── [Legacy Fallback / Read] ─> Tier 4: LocalStorage AES-CBC (600,000-iteration PBKDF2)
                                                     src/api/encrypt-decrypt.ts
```

| Layer | Storage Engine | Algorithm | Key Management | IV / Nonce | Payload Format |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Primary)** | IndexedDB (`UnitedNetworkDB`) | **AES-GCM (256-bit)** | Non-extractable `CryptoKey` in `KeyStore` | 12-byte random IV | `{ iv: number[], data: ArrayBuffer }` |
| **Tier 2 (Worker)** | Off-Main-Thread Worker | **AES-GCM + PBKDF2** | SHA-256, 100,000 iterations | 12-byte random IV | `gcm:v2:${ivHex}:${cipherHex}` |
| **Tier 3 (Session)** | `sessionStorage` | **AES-CBC (256-bit)** | Derived key from `UNITED_CARDS_DERIVED_KEY` | 16-byte random IV | `${ivHex}:${cipherHex}` |
| **Tier 4 (Legacy)** | `localStorage` | **AES-CBC (256-bit)** | Build-time PBKDF2 (600k iter / 100 iter fallback) | 16-byte random IV / static fallback | `${ivHex}:${cipherHex}` |

---

## 2. Tier 1: IndexedDB AES-GCM Storage (`src/api/indexeddb-storage.ts`)

`src/api/indexeddb-storage.ts` is the primary persistent storage layer for wallet state, balances, and credentials.

### Database Specification
- **Database Name**: `UnitedNetworkDB`
- **Version**: `1`
- **Object Stores**:
  - `KeyStore`: Stores the hardware/browser-isolated master cryptographic key under the key `'masterKey'`.
  - `EncryptedStore`: Stores encrypted key-value pairs.

### Non-Extractable Master Key Generation
On initial launch, if `KeyStore` does not contain `'masterKey'`, a new 256-bit AES-GCM key is generated directly through Web Crypto:
```typescript
const newKey = await window.crypto.subtle.generateKey(
  { name: 'AES-GCM', length: 256 },
  false, // extractable: false — prevents key extraction via memory inspection or devtools
  ['encrypt', 'decrypt']
);

await idbOp<void>(db, 'KeyStore', 'readwrite', (store) => store.put(newKey, 'masterKey'));
```
Because `extractable` is set to `false`, the raw key bytes can never be exported or read from JavaScript runtime context.

### Encryption (`encryptStringDB`)
- **Algorithm**: `AES-GCM` with authenticated data integrity (AEAD).
- **IV Generation**: 12-byte cryptographically secure random array generated on each call:
  ```typescript
  const iv = cryptoObj.getRandomValues(new Uint8Array(12));
  ```
- **Storage Output**: Returns an object stored directly into `EncryptedStore`:
  ```typescript
  { iv: Array.from(iv), data: encryptedBuffer }
  ```

### Decryption & Multi-Format Compatibility (`decryptStringDB`)
`decryptStringDB` transparently handles multiple stored formats:
1. **IndexedDB Object Format**: Resolves `{ iv, data }`, normalizes `iv` and `data` buffers into `Uint8Array` / `ArrayBuffer`, and executes `crypto.subtle.decrypt({ name: 'AES-GCM', iv }, key, dataBuffer)`.
2. **String Format**: If the payload is a string (e.g. legacy fallback or stringified ciphertext), it automatically delegates to `decryptData(string)` (`AES-CBC`).

### Core Exported Functions

#### `readEncryptedDB<T>(key: string, fallback: T): Promise<T>`
Reads and decrypts data from IndexedDB `EncryptedStore`. If not found, it executes a multi-step migration fallback:
1. Queries IndexedDB `EncryptedStore`.
2. If absent, checks `localStorage` via `readEncrypted` (AES-CBC with random IV).
3. If absent, checks `localStorage` via `readLegacyEncrypted` (AES-CBC with 100-iteration key).
4. If found in `localStorage`, automatically migrates the decrypted data into IndexedDB via `writeEncryptedDB`, deletes the record from `localStorage`, and returns the parsed value.
5. If absent everywhere, returns `fallback`.

#### `writeEncryptedDB(key: string, value: unknown, options?: { immediate?: boolean }): Promise<void>`
Serializes `value` to JSON, encrypts it via `encryptStringDB`, and schedules a write to IndexedDB `EncryptedStore` through `IndexedDBWriteManager`. Critical keys are committed immediately, while high-frequency keys are automatically coalesced and debounced.

#### `writeEncryptedDBImmediate(key: string, value: unknown): Promise<void>`
Bypasses write debouncing to immediately commit critical security credentials (card public keys, registration state) to disk.

#### `deleteEncryptedDB(key: string): Promise<void>`
Cancels any pending write for `key` and removes it from IndexedDB `EncryptedStore`.

#### `flushEncryptedDB(): Promise<void>`
Forces all pending coalesced write batches to commit to IndexedDB immediately.

### Write Coalescing & Memory Caching (`IndexedDBWriteManager`)
To eliminate main-thread lag and prevent transaction locking during rapid state mutations (e.g. multi-chain balance updates or token additions), writes are managed by `IndexedDBWriteManager` (`src/utils/indexeddb-write-manager.ts`):
- **Debounced Batching**: Non-critical writes are queued and flushed in batches of up to 100 entries with a 25ms debounce delay (`debounceDelayMs: 25`).
- **Read-Your-Writes Consistency (`peekMemory`)**: Calls to `readEncryptedDB` inspect the in-memory write buffer before hitting disk, ensuring zero-latency read-after-write consistency.
- **Granular Storage Keys**: Instead of serializing massive monolithic objects, the store splits balances and selection states into granular per-network keys (`${STORAGE_KEYS.TOKEN_BALANCE}.${provider}`), minimizing I/O payload sizes.
- **Lifecycle Flush Handlers**: Automatically registers listeners for `beforeunload`, `pagehide`, and `visibilitychange (hidden)` via `initStorageShutdownHandlers()` to flush pending transactions before tab dismissal.

---

## 3. Ephemeral Split-Secret Vaults (PIN & Onboarding)

For high-security ephemeral secrets that must not be exposed to DOM extraction or persist across tab closures, the wallet employs a **Split-Secret** architecture combining IndexedDB and `sessionStorage`.

### 1. PIN Session Vault (`src/api/pin-session-vault.ts`)
Manages encrypted PIN sessions during transfer workflows:
- **Split-Secret Model**:
  1. A single-use non-extractable (`extractable: false`) `AES-GCM` 256-bit `CryptoKey` is generated on the fly and stored in IndexedDB `KeyStore` under `ephemeralPinKey`.
  2. A 256-bit cryptographically secure session token is generated and stored strictly in the current tab's `sessionStorage` (`UNITED_PIN_SESSION_KEY`), bound to the cipher via Authenticated Additional Data (AAD).
  3. **Security Invariant**: Neither `IndexedDB` alone (missing `sessionStorage` AAD) nor `sessionStorage` alone (missing non-extractable `CryptoKey`) can decrypt the PIN. Closing the tab immediately destroys the `sessionStorage` token, making PIN reconstruction mathematically impossible.
- **15-Minute TTL**: Rejects sessions older than 15 minutes (`DEFAULT_PIN_TTL_MS = 15 * 60 * 1000`).
- **Methods**: `savePinSession(pin, ttlMs)`, `getPinSession()`, `purgePinSession()`.

### 2. Onboarding Seed Vault (`src/api/onboarding-vault.ts`)
Guarantees zero persistent trace of generated 12-word recovery mnemonics:
- **Temporary Isolation**: Stores the mnemonic exclusively during card initialization using the Split-Secret model with tab instance verification.
- **Strict Expiration**: Enforces a strict 15-minute time-to-live (`ONBOARDING_TTL_MS`).
- **Crypto-Shredding (`purgeAllSeedTraces`)**:
  1. Shreds the ephemeral 256-bit AAD session token from `sessionStorage`.
  2. Deletes the non-extractable `CryptoKey` from IndexedDB `KeyStore`.
  3. Deletes the encrypted record from IndexedDB `EncryptedStore`.
  4. Purges the system clipboard (`navigator.clipboard.writeText('')`).

---

## 4. Tier 2: Asynchronous Web Worker Cryptography (`src/api/async-crypto.ts` & `src/workers/crypto-worker.ts`)

To avoid blocking the UI thread during computation-heavy key derivations and large payload encryptions, the application delegates cryptographic operations to a dedicated Web Worker.

### Web Worker Communication
Worker instance is lazily instantiated as an ES Module worker (`new Worker(new URL('../workers/crypto-worker.ts', import.meta.url), { type: 'module' })`). Each request is dispatched with a unique message ID (`msg_${counter}_${timestamp}`) and tracked via an in-memory callback map.

### Supported Worker Operations

#### 1. `PBKDF2_DERIVE` (`deriveBitsAsync`)
Derives key bits using `PBKDF2` with `SHA-256`:
- **Parameters**: `password: string`, `salt: string`, `iterations = 100000`, `length = 32`.
- **Output**: Hex string of derived key bits.
- **Main-Thread Fallback**: If Web Workers are unsupported, falls back to `globalThis.crypto.subtle.deriveBits` on the main thread.

#### 2. `SHA256_DIGEST`
Asynchronously computes a SHA-256 digest of the payload and returns the hex-encoded hash.

#### 3. `AES_GCM_ENCRYPT` (`encryptDataAsync`)
- Encrypts plaintext with the provided hex-derived key using `AES-GCM` and a 12-byte random IV.
- Produces a versioned colon-delimited payload:
  ```
  gcm:v2:${ivHex}:${cipherHex}
  ```

#### 4. `AES_GCM_DECRYPT` (`decryptDataAsync`)
- Validates the `gcm:v2:` prefix.
- Extracts `ivHex` and `cipherHex`, imports the key into Web Worker crypto context, and returns the decrypted UTF-8 plaintext.

---

## 5. Tier 3: Encrypted Session Storage (`src/api/session-storage.ts`)

Designed for short-lived credentials that must not persist across browser tabs or survive browser restarts (e.g. PIN hashes during an active session):

- **`getSessionEncrypted<T>(key: string, fallback: T): Promise<T>`**: Reads and decrypts data from `sessionStorage` using `decryptData`.
- **`setSessionEncrypted(key: string, value: unknown): Promise<void>`**: Encrypts serialized data with `encryptData` and commits it to `sessionStorage`.
- **`removeSessionEncrypted(key: string): void`**: Removes the item from `sessionStorage`.

---

## 6. Tier 4: Legacy LocalStorage & AES-CBC Layer (`src/api/encrypt-decrypt.ts`)

Maintained for backward compatibility and fallback during migration:

- **Algorithm**: `AES-CBC` (256-bit keys).
- **Key Derivation**: Build-time PBKDF2 (`crypto.pbkdf2Sync`) with **600,000 iterations** (`UNITED_CARDS_DERIVED_KEY`). A legacy key derived with 100 iterations (`UNITED_CARDS_LEGACY_DERIVED_KEY`) is retained for legacy decryption.
- **Payload Format**: `${hexIV}:${hexCiphertext}` (16-byte random IV).
- **Legacy Fallback Format**: Payloads without colons are decrypted using `UNITED_CARDS_IV_KEY` and the 100-iteration legacy key, and then transparently re-encrypted with a random IV upon write.

---

## 7. Zero-Downtime Data Migration Pipeline (`src/api/migration.ts`)

During application pre-flight checks (`runApplicationChecks` in `src/api/updatesChainResponsability.ts`), the migration runner `runDataMigration()` executes automatically before UI rendering.

```
runApplicationChecks()
          │
          ▼
   runDataMigration()
          │
          ├── 1. Iterate MIGRATABLE_KEYS (localStorage)
          │      ├── Check if exists in IndexedDB (readEncryptedDB)
          │      ├── If missing: Decrypt from localStorage (AES-CBC / Legacy)
          │      ├── Re-encrypt and save to IndexedDB (writeEncryptedDB / AES-GCM)
          │      └── Purge from localStorage (removeItem)
          │
          ├── 2. Iterate DYNAMIC_KEYS_SUFFIXES (custom tokens, pin length, etc.)
          │      ├── Re-encrypt to IndexedDB
          │      └── Purge from localStorage
          │
          └── 3. Migrate PIN_HASH
                 ├── Decrypt legacy PIN_HASH from localStorage
                 ├── Re-encrypt and commit to sessionStorage
                 └── Purge from localStorage
```

### Migrated Static Keys (`MIGRATABLE_KEYS`)
Defined in `src/api/storage-keys.ts`:
- `PUBLIC_KEY_CARD`: Stored card public keys (Ed25519 & Secp256k1).
- `ACCOUNT_ADDRESS`: Active account addresses across chains.
- `REGISTERED`: Wallet registration status.
- `TOKEN_BALANCE`: Cached token balances.
- `SELECTED_TOKEN`: User-selected active token.
- `TOKENS_DATA`: Token metadata cache.
- `PIN_PUBLIC_KEY`: Card PIN verification public key.
- `SEED_PHRASE`: Encrypted seed backup.
- `CARD_READER_PRIORITY`: NFC / FIDO reader priority setting.
- `RPC_PROVIDER`: Active network configuration.
- `CARD_VERSION`: Hardware card firmware and applet version.
- `LANG`: UI language preference.
- `SWAP_HISTORY`: Historical swap order records.
- `SWAP_BALANCES`: Cached multi-chain swap balances.
- `TOKEN_DETECTOR_ENABLED`: Automatic token discovery toggle.
- `SOUND_NOTIFIER_ENABLED`: Sound feedback toggle.

### Dynamic Keys (`DYNAMIC_KEYS_SUFFIXES`)
Custom per-network or per-token entries ending with:
- `.{CUSTOM_TOKEN}`: User-imported custom tokens.
- `.{PIN_LENGTH}`: Custom card PIN length configurations.
- `.{COTI_SECRET_KEY}`: Coti network privacy keys.
- `.{RPC_LIST_HISTORY}`: Custom RPC history.
- `.{TX_NOTIFICATIONS}`: Transaction notification states.

---

## 8. Practical Implementation Example

### Writing and Reading Encrypted Wallet State

```typescript
import { readEncryptedDB, writeEncryptedDB, deleteEncryptedDB } from '@/api/indexeddb-storage';
import { STORAGE_KEYS } from '@/api/storage-keys';

interface CardKeys {
  secp256k1?: string;
  ed25519?: string;
}

// 1. Persist sensitive card public keys securely into IndexedDB AES-GCM
export async function persistCardKeys(keys: CardKeys): Promise<void> {
  await writeEncryptedDB(STORAGE_KEYS.PUBLIC_KEY_CARD, keys);
}

// 2. Read card public keys with automatic fallback and migration
export async function retrieveCardKeys(): Promise<CardKeys | null> {
  const fallback = null;
  const keys = await readEncryptedDB<CardKeys | null>(
    STORAGE_KEYS.PUBLIC_KEY_CARD,
    fallback
  );
  return keys;
}

// 3. Purge credentials on card disconnect or wallet reset
export async function clearCardSession(): Promise<void> {
  await deleteEncryptedDB(STORAGE_KEYS.PUBLIC_KEY_CARD);
}
```
