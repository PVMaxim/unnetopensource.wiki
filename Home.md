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

Review and adjust variables in `.env`:
* `UNITED_CARDS_KEY` — Secret key used for PBKDF2 local storage encryption.
* `UNITED_CARDS_IV_KEY` — Fallback initialization vector string.
* `UNITED_CONNECT_PROJECT_ID` — WalletConnect Project ID (obtain free from [cloud.reown.com](https://cloud.reown.com)).

### 4. Run Development Server

```bash
npm run dev
```

The application will start on `http://localhost:8080`.

### 5. Build for Production

```bash
npm run build
```

Compiled production assets will be generated in `dist/` (or `public/`).

---

## Managing Blockchains

You can easily enable, disable, or remove any blockchain from the application UI and balance loaders by simply commenting out its line in `src/api/constants-types.ts` inside the `rpcList` array. For detailed instructions, see [Supported Networks](supported-networks).
