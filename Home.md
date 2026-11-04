# United Non-Custodial Wallet

A modern, high-performance open-source non-custodial Web3 cryptocurrency wallet supporting multiple blockchains (Bitcoin, Ethereum, Solana, TON, TRON, XRP Ledger, EVM Layer-2s) with NFC hardware smart card security and aggregated DEX swaps.

---

### Hardware Smart Card Required for Full Functionality

To utilize the full capabilities of the wallet (hardware-level key isolation, NFC card interaction, FIDO/WebAuthn transaction signing, and PIN code management), a physical **United Network NFC Smart Card** is required.

**How to Request Developer Card Samples:**
To obtain test cards pre-configured with your domain name, please reach out to our team at **[info@unitednetwork.cards](mailto:info@unitednetwork.cards)**. We will ship card samples with your designated domain programmed into the secure element.

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/unitednetwork-wallet/United-Network-Wallet.git
cd United-Network-Wallet
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy the example configuration file:

```bash
cp .env.example .env
```

#### Minimum Settings Required to Run Locally Without Errors:
1. `UNITED_CONNECT_PROJECT_ID` — WalletConnect / Reown Cloud Project ID (obtain free at [cloud.reown.com](https://cloud.reown.com)). Required for dApp connectivity.
2. `VITE_RPC_SOLANA` — The default public Solana endpoint (`https://api.mainnet-beta.solana.com`) blocks direct browser origin requests with HTTP `403 Forbidden`. Set this variable to an open RPC endpoint (e.g. `https://solana-rpc.publicnode.com`) or a free key from Helius / QuickNode / Alchemy.
3. `VITE_1INCH_API_URL` — 1inch developer API requires an API key from [portal.1inch.dev](https://portal.1inch.dev) and blocks unauthorized browser calls with `401 Unauthorized`. If you do not configure 1inch, all other swap providers (Bridgers, Changelly, SWFT) and all core wallet features operate normally.

### 4. Run Development Server

```bash
npm run dev
```

By default, Vite starts the local development server at `http://localhost:8080`. If port `8080` is in use by another process, Vite automatically selects the next available port (e.g. `http://localhost:8081`).

### 5. Build for Production

```bash
npm run build
```

Compiled production assets are generated in the `public/` directory (configured via `outDir: '../public'` in `vite.config.js`).

---

## Managing Blockchains

You can easily enable, disable, or remove any blockchain from the application UI and balance loaders by simply commenting out its line in `src/api/constants-types.ts` inside the `rpcList` array. For detailed instructions, see [Supported Networks](supported-networks).
