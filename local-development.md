# Local Development Guide

Step-by-step guide to setting up and running United Wallet locally.

---

## Prerequisites

* **Node.js**: `v18.x` or `v20.x` (LTS recommended)
* **npm**: `v9+` or `yarn`
* **Git**
* **NFC-enabled smartphone or USB card reader**: For physical card testing (iOS Safari supports FIDO/WebAuthn; Android Chrome supports WebNFC and FIDO).

---

## Setup Steps

### 1. Clone the Repository

```bash
git clone https://github.com/unitednetwork-wallet/United-Network-Wallet.git
cd United-Network-Wallet
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Setup Environment File

```bash
cp .env.example .env
```

#### Minimum Settings Required to Run Locally Without Errors:
1. **`UNITED_CONNECT_PROJECT_ID`**: Required for WalletConnect v2 functionality. Obtain a free Project ID at [cloud.reown.com](https://cloud.reown.com).
2. **`VITE_RPC_SOLANA`**: Default public Solana endpoint (`https://api.mainnet-beta.solana.com`) blocks browser origin requests with HTTP `403 Forbidden`. Set this to an open RPC endpoint such as `https://solana-rpc.publicnode.com` or your personal key from Helius / QuickNode / Alchemy.
3. **`VITE_1INCH_API_URL`**: 1inch requires an API key from [portal.1inch.dev](https://portal.1inch.dev) and rejects direct browser requests with `401 Unauthorized`. If 1inch is not configured, other swap aggregators (Bridgers, Changelly, SWFT) and all core wallet features function without issues.

### 4. Start Development Server

```bash
npm run dev
```

By default, Vite launches the development server at `http://localhost:8080`. If port `8080` is in use by another process, Vite automatically selects the next available port (e.g. `http://localhost:8081`).

---

## Hardware Smart Card Testing

To test card authorization, PIN code setup, or signing:
1. The hardware smart card relies on the WebAuthn/FIDO API or WebNFC.
2. WebAuthn requires a secure origin (`localhost` or HTTPS).
3. Contact **[info@unitednetwork.cards](mailto:info@unitednetwork.cards)** to receive developer sample cards with your domain pre-configured.
