# Environment Setup & Configuration

This guide explains the environment configuration required to run and deploy the United Wallet frontend.

---

## Environment Variables (.env)

The application uses Vite environment variables defined in a `.env` file in the project root. To create your environment file, copy the provided `.env.example`:

```bash
cp .env.example .env
```

### Configuration Parameters

| Variable | Required | Description |
| :--- | :--- | :--- |
| `UNITED_CARDS_KEY` | Yes | Master secret key used for client-side PBKDF2 key derivation to encrypt/decrypt sensitive card session data in browser local storage via WebCrypto (AES-CBC). |
| `UNITED_CARDS_IV_KEY` | Yes | Fallback Initialization Vector string used for legacy decryption fallback. |
| `UNITED_CONNECT_PROJECT_ID` | Yes | WalletConnect v2 Cloud Project ID (get one free at [cloud.reown.com](https://cloud.reown.com) or [cloud.walletconnect.com](https://cloud.walletconnect.com)). |
| `VITE_WALLET_CONNECT_URL` | Optional | Custom WalletConnect pairing origin (defaults to `window.location.origin`). |

---

## Local Storage Encryption Architecture

The application is strictly non-custodial:
1. Private keys and session tokens never leave the user's device unencrypted.
2. Sensitive card metadata stored in `localStorage` is encrypted client-side using `WebCrypto` (AES-CBC with PBKDF2 salt derivation derived from `UNITED_CARDS_KEY`).
3. In production, ensure `UNITED_CARDS_KEY` is set to a strong, random 32+ character passphrase.

---

## Vite Server Configuration (`vite.config.js`)

* **Default Port**: `8080` (or `8081` if busy).
* **Host**: `0.0.0.0` (accessible across local network devices, essential for testing with mobile phones).
* **Manifests Proxy**: Development server proxies manifest requests to avoid CORS issues when testing remote blockchain endpoints.
