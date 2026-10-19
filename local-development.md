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

Ensure `UNITED_CARDS_KEY`, `UNITED_CARDS_IV_KEY`, and `UNITED_CONNECT_PROJECT_ID` are configured in `.env`.

### 4. Start Development Server

```bash
npm run dev
```

Access the application in your browser at `http://localhost:8080`.

---

## Hardware Smart Card Testing

To test card authorization, PIN code setup, or signing:
1. The hardware smart card relies on the WebAuthn/FIDO API or WebNFC.
2. WebAuthn requires a secure origin (`localhost` or HTTPS).
3. Contact **[info@unitednetwork.cards](mailto:info@unitednetwork.cards)** to receive developer sample cards with your domain pre-configured.
