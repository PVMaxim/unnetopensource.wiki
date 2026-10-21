# WalletConnect Integration

The United Network Wallet features native integration with the **WalletConnect v2** protocol via **@reown/walletkit** (formerly Web3Modal / WalletKit). This allows users to seamlessly connect their non-custodial wallet to decentralized applications (dApps) across multiple blockchains while maintaining the strict security guarantee that **private keys never leave the physical United Network NFC Smart Card**.

All dApp transaction proposals, message signatures, and typed data payloads are routed through a reactive modal queue and signed on-card via **FIDO** (WebAuthn) or **WebNFC**.

---

## Key Features

- **Multi-Chain dApp Connectivity**: Natively supports dApps across EVM (Ethereum, BNB Chain, Arbitrum, Base, Polygon, Avalanche, Katana, COTI), Solana, Tron, and TON.
- **Hardware-Isolated Signing**: Signing requests (`eth_sendTransaction`, `personal_sign`, `eth_signTypedData_v4`, `solana_signTransaction`, `tron_signTransaction`, `ton_sendMessage`) are securely signed by the hardware card's secure element.
- **Reactive Modal Queue (`wcModalQueue`)**: A centralized FIFO queue prevents modal collisions, sequentially presenting incoming dApp requests to the user.
- **Modern EIP Standards**: Supports next-generation Ethereum standards including EIP-5792 (Batch Calls / `wallet_sendCalls`) and EIP-7715 (Permission Grants / `wallet_grantPermissions`).
- **Session & Pairing Management**: Real-time tracking of active dApp pairings, session caching, and one-click session disconnection.
- **In-Memory PIN Caching (`wcPin`)**: Securely caches the user's PIN in memory during active signing sessions to prevent redundant PIN prompts during multi-chunk card operations.

---

## Architecture & Subsystem Layout

```
                  ┌──────────────────────────────────────────────┐
                  │                 dApp (Web3)                  │
                  └──────────────────────┬───────────────────────┘
                                         │  WalletConnect Relay (WSS)
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │             WalletConnectHelper              │
                  │        (src/api/wallet-connect/wcHelper.ts)  │
                  └──────────────────────┬───────────────────────┘
                                         │  Enqueues request
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │                 wcModalQueue                 │
                  │     (src/api/wallet-connect/wcModalQueue.ts) │
                  └──────────────────────┬───────────────────────┘
                                         │  Reactive queue front
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │      WalletConnectRequestModalSocket         │
                  │   (Teleported global modal rendering layer)  │
                  └──────────────────────┬───────────────────────┘
                                         │
        ┌────────────────────────────────┼────────────────────────────────┐
        ▼                                ▼                                ▼
┌──────────────────────┐      ┌──────────────────────┐      ┌──────────────────────┐
│EvmSendTransactionModal│      │ EvmSignTypedDataModal│      │SolanaSignTransaction │
│TronSignModal / TON   │      │ EvmPersonalSignModal │      │Modal                 │
└──────────┬───────────┘      └──────────┬───────────┘      └──────────┬───────────┘
           │                             │                             │
           └─────────────────────────────┼─────────────────────────────┘
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │              NFCHandlerWindow                │
                  │        (Card communication layer)            │
                  └──────────────────────┬───────────────────────┘
                                         │  APDU Commands (FIDO/WebNFC)
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │         United NFC Smart Card Hardware       │
                  │          (Cryptographic Secure Element)      │
                  └──────────────────────────────────────────────┘
```

### File Structure

```
src/api/wallet-connect/
├── wcHelper.ts            — Core WalletConnectHelper class managing WalletKit & Core instances
├── wcChains.ts            — Supported blockchain definitions, namespaces, and manager mappings
├── wcMethods.ts           — Supported RPC method constants (EIP-155, EIP-5792, EIP-7715, Solana, Tron, TON)
├── wcNamespaces.ts        — Namespace builder assembling accounts and RPC endpoints for session approvals
├── wcModalQueue.ts        — Centralized FIFO modal queue managing request lifecycles
├── wcPin.ts               — In-memory secure PIN cache for card operations
├── wcCardKeys.ts          — Hardware card public keys verification
├── wcJsonRpcUtils.ts      — Standard JSON-RPC error and rejection response formatters
├── wcTypes.ts             — Type definitions for session proposals, requests, and events
└── wcDebug.ts             — Debug mode toggles and diagnostic logger

src/components/wallet-connect/
├── ConnectedApps.vue      — Main WalletConnect dashboard page with QR scanner & paste input
├── ConnectedAppsPanel.vue — Panel displaying active dApp sessions with disconnect actions
├── ConnectedAppCard.vue   — Card component representing a single connected dApp
└── modals/
    ├── WalletConnectRequestModalSocket.vue — Global teleported dispatcher for WC modals
    ├── SessionProposalModal.vue           — DApp connection authorization modal
    ├── EvmSendTransactionModal.vue        — EVM transaction review and signing modal
    ├── EvmSignTypedDataModal.vue          — EIP-712 structured typed data signing modal
    ├── EvmPersonalSignModal.vue           — Plain text message signing modal
    ├── TronSignModal.vue                  — Tron transaction review and signing modal
    ├── SolanaSignTransactionModal.vue     — Solana transaction review and signing modal
    ├── TonSendTransactionModal.vue        — TON message review and signing modal
    └── WalletConnectResultModal.vue       — Post-execution status modal
```

---

## Supported Chains & Namespaces

WalletConnect v2 uses CAIP-2 blockchain identifiers. The United Wallet exposes the following chain mappings (`src/api/wallet-connect/wcChains.ts`):

### 1. EIP-155 (EVM Blockchains)

| CAIP-2 Identifier | Blockchain Name | Chain ID | Blockchain Manager |
|:---|:---|:---|:---|
| `eip155:1` | Ethereum Mainnet | `1` | `initialEvmManager` |
| `eip155:56` | BNB Smart Chain | `56` | `initialBnbManager` |
| `eip155:43114` | Avalanche C-Chain | `43114` | `initialAvalancheManager` |
| `eip155:8453` | Base | `8453` | `initialBaseManager` |
| `eip155:42161` | Arbitrum One | `42161` | `initialArbitrumManager` |
| `eip155:137` | Polygon PoS | `137` | `initialPolygonManager` |
| `eip155:747474` | Katana | `747474` | `initialKatanaManager` |
| `eip155:2632500` | COTI | `2632500` | `initialCotiManager` |

### 2. Non-EVM Blockchains

| Namespace | CAIP-2 Identifier | Blockchain Name | Manager Function |
|:---|:---|:---|:---|
| `solana` | `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` | Solana Mainnet | `initialSolanaManager` |
| `tron` | `tron:0x2b6653dc` | Tron Mainnet | `initialTronManager` |
| `ton` | `ton:-239` | TON Mainnet | `initialTonManager` |

---

## Supported JSON-RPC Methods

The wallet advertises and handles the following methods (`src/api/wallet-connect/wcMethods.ts`):

### EVM (`eip155`) Methods
- `eth_sendTransaction` — Reviews gas, value, and calldata; constructs chunked APDU payload for card signing; broadcasts to target chain.
- `eth_sendRawTransaction` — Relays a pre-signed raw transaction.
- `eth_signTransaction` — Signs transaction payload without broadcasting.
- `personal_sign` — Signs an arbitrary hex or UTF-8 string with the Secp256k1 key.
- `eth_signTypedData` / `eth_signTypedData_v3` / `eth_signTypedData_v4` — Signs structured EIP-712 data payloads.
- **EIP-5792**: `wallet_getCapabilities`, `wallet_sendCalls`, `wallet_showCallsStatus`, `wallet_getCallsStatus`.
- **EIP-7715**: `wallet_grantPermissions`.

### Solana (`solana`) Methods
- `solana_signTransaction` — Signs a serialized Solana transaction via Ed25519 card key.

### Tron (`tron`) Methods
- `tron_signTransaction` — Signs a Tron protobuf/JSON transaction via Secp256k1 card key.

### TON (`ton`) Methods
- `ton_sendMessage` — Signs and submits a TON BOC (Bag of Cells) message to the network.
- `ton_signData` — Signs arbitrary data cells with the user's TON wallet credentials.

---

## Connection & Signing Lifecycle

```
[User scans QR code or pastes "wc:..." URI in ConnectedApps.vue]
                             │
                             ▼
              [WalletConnectHelper.connect(uri)]
                             │
                             ▼
             [Relay emits "session_proposal" event]
                             │
                             ▼
     [Push SessionProposal to wcModalQueue -> Show Modal]
                             │
            ┌────────────────┴────────────────┐
            ▼                                 ▼
   [User Approves Proposal]          [User Rejects Proposal]
            │                                 │
            ▼                                 ▼
[approveSession() with namespaces]  [rejectSession() with USER_REJECTED]
            │
            ▼
[Session Active: dApp sends RPC Request (e.g. eth_sendTransaction)]
                             │
                             ▼
      [onSessionRequest() intercepts & identifies method]
                             │
                             ▼
     [Push specific modal to wcModalQueue (e.g. EvmSendTransaction)]
                             │
                             ▼
        [User reviews params & confirms in modal]
                             │
                             ▼
   [NFCHandlerWindow triggers physical card tap (FIDO/WebNFC)]
                             │
                             ▼
         [Card signs hash using on-chip private key]
                             │
                             ▼
   [Transaction broadcasted or signature response constructed]
                             │
                             ▼
 [respondSessionRequest() sends JSON-RPC result back to dApp via Relay]
```

---

## Core Classes & Functions

### 1. `initWalletConnectHelper(relayUrl?: string)`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Initializes the singleton `WalletKit` instance and configures event listeners.
- **Parameters**: Optional custom relay URL (defaults to `wss://relay.walletconnect.com`).
- **Behavior**: Called during application boot in `src/main.js`. Automatically reads `UNITED_CONNECT_PROJECT_ID` from environment configuration.

### 2. `WalletConnectHelper.connect(uri: string): Promise<PairingTypes.Struct>`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Establishes a new pairing with a dApp using a standard WalletConnect URI string (`wc:...`).
- **Parameters**: `uri` — Pairing URI containing topic, version, relay protocol, and symmetric key.
- **Returns**: A Promise resolving when the initial pairing exchange completes.

### 3. `WalletConnectHelper.approveSession(proposal, namespaces): Promise<void>`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Confirms an incoming session proposal, sending approved namespaces and user wallet accounts back to the dApp.
- **Parameters**:
  - `proposal`: The `SessionProposalEventArgs` object.
  - `namespaces`: Record of approved namespaces generated by `getNamespaces(cardKeys)`.

### 4. `WalletConnectHelper.rejectSession(proposal): Promise<void>`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Rejects an incoming session proposal with `USER_REJECTED_METHODS` error.

### 5. `WalletConnectHelper.respondSessionRequest(requestEvent, response): Promise<void>`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Sends a JSON-RPC response (either successful result or error) back to the requesting dApp over the active session topic.

### 6. `WalletConnectHelper.disconnectSession(topic: string): Promise<void>`
*Location: `src/api/wallet-connect/wcHelper.ts`*  
Terminates an active session and notifies the dApp with `USER_DISCONNECTED`.

### 7. `wcModalQueue`
*Location: `src/api/wallet-connect/wcModalQueue.ts`*  
Reactive queue exported for UI components:
- `wcModalQueue.push(modalInfo)`: Enqueues a modal request.
- `wcModalQueue.pop()`: Removes the current modal from queue upon completion or cancellation.
- `wcModalQueue.front`: Reactive property returning the currently active modal object.

---

## Usage Example

### Initializing a dApp Connection

```typescript
import { walletConnectHelper, initWalletConnectHelper } from '@/api/wallet-connect/wcHelper';

// 1. Ensure WalletConnect is initialized
await initWalletConnectHelper();

// 2. Connect using a URI obtained from a dApp (via QR scan or input)
async function pairWithDApp(wcUri: string) {
  try {
    const helper = walletConnectHelper.value;
    if (!helper) {
      throw new Error('WalletConnect helper not ready');
    }

    // This triggers the pairing handshake
    // The resulting 'session_proposal' will automatically enqueue SessionProposalModal
    await helper.connect(wcUri);
    console.log('Pairing initiated successfully');
  } catch (error) {
    console.error('Failed to pair with dApp:', error);
  }
}
```

### Reviewing and Signing an EVM Transaction

```typescript
import { formatJsonRpcResult } from '@json-rpc-tools/utils';
import { walletConnectHelper } from '@/api/wallet-connect/wcHelper';
import { wcModalQueue } from '@/api/wallet-connect/wcModalQueue';

async function handleConfirmEvmTransaction(requestEvent, nfcHandlerWindow, userPin) {
  const helper = walletConnectHelper.value;

  try {
    // 1. Build and sign transaction chunks via the physical card
    // nfcHandlerWindow executes the FIDO / WebNFC interaction
    const signedTxHash = await nfcHandlerWindow.signAndSendTransaction(
      requestEvent.params.request.params[0],
      userPin
    );

    // 2. Format successful JSON-RPC response
    const response = formatJsonRpcResult(requestEvent.id, signedTxHash);

    // 3. Send response back to dApp
    await helper.respondSessionRequest(requestEvent, response);
  } finally {
    // 4. Pop request from modal queue
    wcModalQueue.pop();
  }
}
```

### Disconnecting an Active Application

```typescript
import { walletConnectHelper, invalidateConnectedAppsCache } from '@/api/wallet-connect/wcHelper';

async function disconnectDApp(sessions) {
  const helper = walletConnectHelper.value;
  if (!helper) return;

  try {
    await Promise.allSettled(
      sessions.map((session) => helper.disconnectSession(session.topic))
    );
  } finally {
    // Refresh the connected apps list in the UI
    invalidateConnectedAppsCache();
  }
}
```
