# Environment Setup & Configuration

This guide explains the environment configuration, environment variables, and internal session storage keys used in the United Wallet open-source frontend.

---

## 1. Environment Variables (`.env`)

The application loads environment variables via Vite from `.env` in the repository root. Create your environment file from the template:

```bash
cp .env.example .env
```

### Configuration Parameters

| Variable | Required | Default / Example | Purpose |
| :--- | :---: | :--- | :--- |
| `UNITED_CONNECT_PROJECT_ID` | **Yes** | `<reown_project_id>` | WalletConnect v2 Cloud Project ID (obtain free from [cloud.reown.com](https://cloud.reown.com)). Required for dApp connectivity. |
| `UNITED_CARDS_KEY` | Optional | `example-dev-card-encryption-key-change-in-production` | Master secret key used for client-side PBKDF2 key derivation for **legacy `localStorage` decryption & migration**. |
| `UNITED_CARDS_IV_KEY` | Optional | `example-iv-fallback-32-chars-long!` | Initialization Vector string used for legacy decryption fallback. |
| `VITE_WALLET_CONNECT_URL` | Optional | `window.location.origin` | Custom WalletConnect pairing origin / relay proxy URL. |

> [!NOTE]
> In the new cryptographic architecture, **`UNITED_CARDS_KEY` and `UNITED_CARDS_IV_KEY` are only used as fallback decryption keys during migration**. All active wallet credentials, balances, and settings are encrypted directly inside **IndexedDB** using browser-generated, non-extractable **AES-GCM (256-bit)** keys (`masterKey`). Active data no longer depends on static build-time secrets.

---

## 2. Ephemeral Storage Keys (Internal Session Keys)

The wallet does not store unencrypted keys or seeds in `.env` or persistent disk. For sensitive operations (PIN caching and mnemonic creation), the application generates dynamic split-secret tokens in tab-isolated `sessionStorage`.

These are internal constants defined in code and are **not** configured in `.env`:

| Key Constant | Storage Key Identifier | Defined In | Purpose & Security Scope |
| :--- | :--- | :--- | :--- |
| `PIN_SESSION_KEY_NAME` | `'UNITED_PIN_SESSION_KEY'` | `src/api/pin-session-vault.ts` | 256-bit ephemeral random AAD token stored in `sessionStorage` for PIN caching. Closing the browser tab destroys this token, rendering the cached PIN mathematically unrecoverable. |
| `PIN_SESSION_INSTANCE_ID` | `'UNITED_PIN_INSTANCE_ID'` | `src/api/pin-session-vault.ts` | Unique tab instance UUID ensuring duplicate tabs cannot hijack the active PIN session. |
| `SESSION_KEY_NAME` | `'UNITED_ONBOARDING_KEY'` | `src/api/onboarding-vault.ts` | 256-bit ephemeral random AAD token stored in `sessionStorage` protecting the 12-word seed phrase during card onboarding (15-minute TTL). |
| `SESSION_INSTANCE_ID` | `'UNITED_ONBOARDING_INSTANCE_ID'` | `src/api/onboarding-vault.ts` | Unique tab instance UUID isolating the onboarding session to the initial registration window. |

---

## 3. Vite Server Configuration (`vite.config.js`)

* **Port**: `8080`.
* **Host**: `true` (listens on `0.0.0.0`, enabling local network testing with physical mobile devices).
* **Manifests Proxy**: Proxies `/manifests` to `https://united.network` to resolve relative token list URLs (e.g. `"/manifests/ethereum-tokens.json"`) during local development without hosting token JSON files locally:
  ```javascript
  server: {
    port: 8080,
    host: true,
    proxy: {
      '/manifests': {
        target: "https://united.network",
        changeOrigin: true,
        secure: false,
      },
    },
  }
  ```
