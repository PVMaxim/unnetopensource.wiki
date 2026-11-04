# Environment Setup & Configuration

This guide explains the environment configuration, environment variables, centralized endpoints architecture, and internal session storage keys used in the United Wallet open-source frontend.

---

## 1. Environment Variables (`.env`)

The application loads environment variables via Vite from `.env` in the repository root. Create your environment file from the template:

```bash
cp .env.example .env
```

### Minimum Settings Required to Run Locally Without Errors

1. **`UNITED_CONNECT_PROJECT_ID`**: Required for WalletConnect v2 functionality (pairing, dApp connections). Register a free account at [cloud.reown.com](https://cloud.reown.com) and set this variable.
2. **`VITE_RPC_SOLANA`**: The default Solana public RPC (`https://api.mainnet-beta.solana.com`) blocks browser origin requests with HTTP `403 Forbidden`. Set this variable to an open RPC endpoint (e.g. `https://solana-rpc.publicnode.com`) or your personal key from Helius / QuickNode / Alchemy to prevent 403 errors in console.
3. **`VITE_1INCH_API_URL`**: 1inch developer API requires an API key from [portal.1inch.dev](https://portal.1inch.dev) and blocks unauthorized browser requests with `401 Unauthorized`. If not configured, non-1inch swap providers (Bridgers, Changelly, SWFT) and all core wallet features function normally.

### Configuration Parameters

| Variable | Required | Default Value | Purpose |
| :--- | :---: | :--- | :--- |
| `UNITED_CONNECT_PROJECT_ID` | **Yes** | `""` | WalletConnect / Reown Cloud Project ID (obtain free from [cloud.reown.com](https://cloud.reown.com)). Required for dApp connectivity. |
| `VITE_WALLET_CONNECT_URL` | Optional | `window.location.origin` | Custom metadata origin URL passed during WalletConnect pairing sessions. |
| `VITE_COINGECKO_API_URL` | Optional | `https://api.coingecko.com` | Base URL for token prices and market data. |
| `VITE_1INCH_API_URL` | Optional | `https://api.1inch.dev` | Base URL for 1inch Classic and Fusion quote and swap APIs. |
| `VITE_CHANGELLY_API_URL` | Optional | `https://api.changelly.com/v2` | Base URL for Changelly cross-currency exchange JSON-RPC. |
| `VITE_BRIDGERS_API_URL` | Optional | `https://api.bridgers.xyz/api` | Base URL for Bridgers cross-chain swap protocol. |
| `VITE_TON_API_URL` | Optional | `https://tonapi.io/v2` | Base URL for TonApi indexing and account traces. |
| `VITE_OMNIBRIDGE_API_URL` | Optional | `https://www.swftc.info/api` | Base URL for SWFT AllChain Swap API. |
| `VITE_THIRD_PARTY_PROXY_URL` | Optional | `""` | Optional CORS proxy for third-party media / dApp metadata. |
| `VITE_TOKEN_ICONS_CDN_URL` | Optional | `""` | Optional CDN URL prefix for remote token logos. |
| `VITE_WEBVIEW_UA` | Optional | `""` | Optional User-Agent keyword filter for embedded Flutter WebView container detection. |
| `VITE_RPC_*` | Optional | Defined in manifests | Optional custom JSON-RPC URLs for any network (e.g. `VITE_RPC_ETHEREUM`, `VITE_RPC_SOLANA`). |
| `VITE_SCANNER_*` | Optional | Defined in manifests | Optional custom block explorer scanner API endpoints (e.g. `VITE_SCANNER_ETHEREUM`). |

### Blockchain RPC & Scanner Overrides

Any network endpoint can be overridden in `.env` without modifying manifest files:

```bash
# RPC Endpoints
VITE_RPC_ETHEREUM=https://ethereum-rpc.publicnode.com
VITE_RPC_BINANCE=https://bsc-dataseed.binance.org
VITE_RPC_SOLANA=https://api.mainnet-beta.solana.com
VITE_RPC_SOLANA_WS=wss://api.mainnet-beta.solana.com
VITE_RPC_POLYGON=https://polygon-bor-rpc.publicnode.com
VITE_RPC_ARBITRUM=https://arb1.arbitrum.io/rpc
VITE_RPC_BASE=https://mainnet.base.org
VITE_RPC_AVALANCHE=https://api.avax.network/ext/bc/C/rpc
VITE_RPC_TRON=https://api.trongrid.io
VITE_RPC_TON=https://toncenter.com/
VITE_RPC_BITCOIN=https://mempool.space
VITE_RPC_KATANA=https://rpc.katana.network
VITE_RPC_COTI=https://mainnet.coti.io/rpc
VITE_RPC_VENOM=https://jrpc.venom.foundation/rpc
VITE_RPC_XRPL=wss://xrplcluster.com/

# Block Explorer / Scanner APIs
VITE_SCANNER_ETHEREUM=https://api.etherscan.io/v2/api?chainid=1
VITE_SCANNER_BINANCE=https://api.etherscan.io/v2/api?chainid=56
VITE_SCANNER_POLYGON=https://api.etherscan.io/v2/api?chainid=137
VITE_SCANNER_ARBITRUM=https://api.etherscan.io/v2/api?chainid=42161
VITE_SCANNER_BASE=https://api.etherscan.io/v2/api?chainid=8453
VITE_SCANNER_AVALANCHE=https://api.etherscan.io/v2/api?chainid=43114
VITE_SCANNER_KATANA=https://api.etherscan.io/v2/api?chainid=747474
VITE_SCANNER_COTI=https://mainnet.cotiscan.io/api
VITE_SCANNER_SOLANA=https://public-api.solscan.io/
VITE_SCANNER_TRON=https://apilist.tronscanapi.com
```

---

## 2. Ephemeral Storage Keys (Internal Session Keys)

The wallet does not store unencrypted keys or seeds in `.env` or persistent disk. For sensitive operations (PIN caching and mnemonic creation), the application generates dynamic split-secret tokens in tab-isolated `sessionStorage`.

These storage identifiers are obfuscated 12-character base62 tokens:

| Key Constant | Obfuscated Identifier | Defined In | Purpose & Security Scope |
| :--- | :--- | :--- | :--- |
| `PIN_SESSION_STORE_KEY` | `'k9XqT2mW8bVn'` | `src/api/pin-session-vault.ts` | Temporary encrypted envelope storage key in `sessionStorage`. |
| `PIN_SESSION_KEY_NAME` | `'qL7mP4vZ9rKd'` | `src/api/pin-session-vault.ts` | 256-bit ephemeral random AAD token stored in `sessionStorage` for PIN caching. Closing the browser tab destroys this token, rendering the cached PIN mathematically unrecoverable. |
| `PIN_SESSION_INSTANCE_ID` | `'vB3wN8tX1jQm'` | `src/api/pin-session-vault.ts` | Unique tab instance UUID ensuring duplicate tabs cannot hijack the active PIN session. |
| `PIN_SESSION_IDB_KEY_ID` | `'mK5rY9tP2nLw'` | `src/api/pin-session-vault.ts` | Ephemeral IndexedDB CryptoKey record identifier. |
| `ONBOARDING_STORE_KEY` | `'zP4nL8wQ2tVb'` | `src/api/onboarding-vault.ts` | Temporary encrypted onboarding envelope storage key in `sessionStorage`. |
| `SESSION_KEY_NAME` | `'wX9rM3kP7tNb'` | `src/api/onboarding-vault.ts` | 256-bit ephemeral random AAD token stored in `sessionStorage` protecting the 12-word seed phrase during card onboarding (15-minute TTL). |
| `SESSION_INSTANCE_ID` | `'jR2tN5vW8kLm'` | `src/api/onboarding-vault.ts` | Unique tab instance UUID isolating the onboarding session to the initial registration window. |
| `ONBOARDING_IDB_KEY_ID` | `'bL6mP9vX1tQz'` | `src/api/onboarding-vault.ts` | Ephemeral IndexedDB CryptoKey record identifier for mnemonic generation. |

---

## 3. Vite Server Configuration (`vite.config.js`)

* **Port**: `8080`.
* **Host**: `true` (listens on `0.0.0.0`, enabling local network testing with physical mobile devices).
* **Static Assets**: Token manifests and assets are served directly from the local `public/` directory without requiring external proxying.
