# Swap Overview

The Swap module in United Network is a high-performance, multi-provider token exchange and cross-chain bridging subsystem. It aggregates liquidity across decentralized exchanges (DEXs) and bridging protocols in parallel, automatically selecting the most cost-effective and optimal route for the user.

In line with the wallet's non-custodial architecture, private keys never leave the secure element of the physical **United Network NFC Smart Card**. The swap service layer only constructs **unsigned** transaction payloads, while signing is performed strictly on-card via **FIDO** (WebAuthn) or **WebNFC**.

---

## Key Features

- **Multi-Provider Liquidity Aggregation**: Simultaneously queries multiple decentralized exchanges and cross-chain bridges in parallel using `Promise.allSettled`.
- **Automated Route Optimization**: Employs a three-tier quote ranking algorithm (`chooseQuote`) prioritizing specialized routes (such as Omniston for TON), lowest minimum deposit requirements, and highest net output return (`toTokenAmount`).
- **Hardware-Enforced Security**: The swap engine constructs raw unsigned transaction payloads; cryptographic signing is isolated inside the physical NFC Smart Card.
- **Broad Multi-Chain Coverage**: Supports 12+ blockchains across EVM, UTXO, TVM, and custom architectures, with automatic handling of ERC-20 approval workflows.
- **Unified Transaction History**: Aggregates and normalizes historical swap orders from all 9 providers into a single unified data model with background auto-polling.

---

## Architecture & Core Components

At the center of the subsystem is `CoreSwapService` (`src/api/swap/services/core.ts`), a singleton orchestrator that manages provider instances, routes quotes, delegates transaction construction, and aggregates historical data.

```
CoreSwapService (src/api/swap/services/core.ts)
├── getManifestTokens()        — Returns bundled manifest tokens synchronously for 0ms initial render
├── getTokens()                — Fetches dynamic token definitions with SET_SWAP_IS_TOKENS_LOADING state
├── getQuote()                 — Queries all eligible providers in parallel and selects the best route
├── createPrepareTransaction() — Constructs fee-estimation transaction payload (no real order)
├── createTransaction()        — Delegates unsigned transaction payload construction to winning provider
└── getSwapHistory()           — Aggregates and normalizes swap history across all 9 providers
```

### Two-Tier Token Loading Pipeline

The swap subsystem decouples token rendering from remote network requests:
1. **Synchronous Manifest Seeding (0ms Render):** `CoreSwapService.getManifestTokens()` reads bundled `swap-tokens.json` synchronously. Tokens are committed to `store.state.swap.tokens` immediately upon component mount, avoiding UI empty states or blocking spinners.
2. **Background Reconciliation:** `store.dispatch('swap/getTokens')` sets `store.state.swap.isTokensLoading = true` and executes `CoreSwapService.getTokens()`. Upon resolution, updated token definitions are committed, and `isTokensLoading` is reset to `false` in a `finally` block.
3. **Reactive UI State:** `useSwapFormState()` provides `isTokensLoading` as a computed property, allowing the swap interface to display a subtle background sync indicator while remaining completely interactive.

### Module File Layout

```
src/api/swap/
├── configs.ts               — Route priorities, default tokens, approval exceptions, slippage
├── constants-types.ts       — SWAP_SERVICES, SWAP_CHAINS enums
├── types.ts                 — ISwapService, SwapToken, QuoteResponse, HistoryTransaction
├── manifests/
│   └── swap-tokens.json     — Static list of supported tokens and contract addresses
├── services/
│   ├── core.ts              — CoreSwapService orchestrator
│   ├── bridgers.ts          — Bridgers cross-chain aggregator
│   ├── omnibridge.ts        — OmniBridge specialized ETH USDT exit provider
│   ├── changelly.ts         — Changelly exchange service
│   ├── web3world.ts         — Web3World Venom native DEX
│   ├── oneInch.ts           — 1inch Classic EVM aggregator
│   ├── oneInchFusionV1.ts   — 1inch Fusion V1 (Solana)
│   ├── oneInchFusionV2.ts   — 1inch Fusion V2 (EVM Limit Orders)
│   ├── oneInchFusionPlus.ts — 1inch Fusion Plus (Cross-Chain Atomic Swaps)
│   └── omniston.ts          — Omniston TON aggregator (STON.fi & DeDust)
└── utils/
    ├── quote.ts             — chooseQuote selection algorithm
    ├── serviceStatuses.ts   — Unified status normalizer (getHistoryStatus)
    └── address.ts           — EVM, Solana, Venom, TON address validators
```

---

## Supported Networks & Approval Rules

Supported swap networks are defined in `SWAP_CHAINS` (`src/api/constants-types.ts`):

| Key | Blockchain | Architecture / Model | Approval Required |
|:---|:---|:---|:---|
| `ETH` | Ethereum | EVM Layer-1 | Yes (ERC-20) |
| `BSC` | BNB Smart Chain | EVM Layer-1 | Yes (BEP-20) |
| `TRON` | Tron | TVM | Yes (TRC-20) |
| `TON` | TON (The Open Network) | TON Actor Model | **No** |
| `SOLANA` | Solana | High-throughput Layer-1 | **No** |
| `BTC` | Bitcoin | UTXO | **No** |
| `AVALANCHE` | Avalanche C-Chain | EVM | Yes (ERC-20) |
| `BASE` | Base | EVM Layer-2 (OP Stack) | Yes (ERC-20) |
| `ARBITRUM` | Arbitrum One | EVM Layer-2 (Optimistic) | Yes (ERC-20) |
| `POLYGON` | Polygon PoS | EVM Sidechain | Yes (ERC-20) |
| `VENOM` | Venom | TVM Mesh Network | **No** |
| `XRP` | XRP Ledger | Rippled Ledger | **No** |

### Networks Exempt from Approval

Certain non-EVM blockchains do not follow the standard ERC-20 approve pattern:

```typescript
// src/api/swap/configs.ts
export const SWAP_CHAINS_NOT_NEEDING_APPROVAL = [
  SWAP_CHAINS.TON,
  SWAP_CHAINS.SOLANA,
  SWAP_CHAINS.VENOM,
  SWAP_CHAINS.XRP,
];
```

For all other chains, if `fromToken.address !== SWAP_NATIVE_ADDRESS`, an ERC-20 `approve` transaction must be executed if the current allowance is less than the swap input amount.

---

## End-to-End Swap Lifecycle

```
[User Selects Pair & Amount]
           │
           ▼
[Filter Providers via checkDirection()]
           │
           ▼
[Fetch Quotes in Parallel via Promise.allSettled()]
           │
           ▼
[Select Best Quote via chooseQuote()]
           │
           ▼
[Check ERC-20 Approval Allowance (if EVM)] ──(If Needed)──> [Execute Approve via NFC Card]
           │
           ▼
[Construct Unsigned Tx via createTransaction()]
           │
           ▼
[Sign Raw Chunks via Physical NFC Card (FIDO/WebNFC)]
           │
           ▼
[Broadcast Transaction to Target Blockchain]
           │
           ▼
[Upload Tx Hash (Bridgers/OmniBridge) & Track History]
```

---

## Documentation Subsections

Detailed specifications are organized into the following guides:

- [Swap Token List](swap-tokens) — Supported tokens manifest, `SwapToken` schema, default addresses, and network filtering.
- [Swap Services & Providers](swap-services) — Specification for all 9 integrated providers, `ISwapService` interface, and routing priorities.
- [Quotes & Transaction Execution](swap-quote-transaction) — Parallel quote aggregation, selection logic, approval checks, and hardware card signing.
- [Swap Transaction History](swap-history) — Multi-provider history retrieval, smart address routing, on-chain TON trace parsing, and status normalization.

---

## Usage Example

### Basic End-to-End Swap Execution

```typescript
import coreSwapService from '@/api/swap/services/core';
import { INITIAL_SLIPPAGE, SWAP_CHAINS_NOT_NEEDING_APPROVAL } from '@/api/swap/configs';

async function executeSwapFlow(fromToken, toToken, amount, userAddress, cardKeys) {
  const abortController = new AbortController();

  // 1. Fetch competing quotes across all supporting providers
  const quote = await coreSwapService.getQuote(
    {
      fromToken,
      toToken,
      amount,
      accountAddress: userAddress,
      slippage: INITIAL_SLIPPAGE,
    },
    abortController.signal
  );

  // Winning route and expected return extracted from quote
  const winningDex = quote.txData.dex;
  const expectedOutput = quote.txData.toTokenAmount;

  // 2. Handle ERC-20 approval for EVM chains if required
  if (
    !SWAP_CHAINS_NOT_NEEDING_APPROVAL.includes(fromToken.chain) &&
    quote.txData.contractAddress
  ) {
    // Check and trigger token.approve() if current allowance is insufficient
  }

  // 3. Build the unsigned transaction payload
  const { tx, orderId } = await coreSwapService.createTransaction({
    fromToken,
    toToken,
    fromAmount: amount,
    amountOutMin: quote.txData.amountOutMin,
    fromProvider: fromToken.chain,
    toProvider: toToken.chain,
    slippage: String(INITIAL_SLIPPAGE),
    publicKeyCard: cardKeys,
    quote: quote.txData.quote, // Omniston-specific quote payload
  });

  // 4. Sign via physical United Card and broadcast
  // tx.send() invokes the NFC / FIDO signing workflow
  const txHash = await tx.send();

  // Commit order record to encrypted swap history store
  await store.dispatch("swapHistory/addOrder", {
    orderId,
    txHash,
    fromToken,
    toToken,
    fromAmount: amount,
    toAmount: expectedOutput,
    provider: winningDex,
    status: "PENDING",
    createTime: new Date().toISOString(),
  });

  return { txHash, orderId };
}
```
