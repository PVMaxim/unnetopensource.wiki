# Swap Transaction History

The Swap module aggregates transaction history across **all 9 integrated swap providers** into a unified, chronological activity log through a single orchestrator method: `CoreSwapService.getSwapHistory(addresses)`.

---

## Key Features

- **Multi-Provider Aggregation**: Concurrently queries all 9 swap providers in parallel using `Promise.all` and merges results.
- **Smart Address Demultiplexing**: Parses the input list of wallet addresses and routes relevant address formats (EVM, Venom, Solana, TON) to matching providers.
- **On-Chain TON History Resolution**: Omniston transactions are resolved directly from the TON blockchain via TON API transaction trace walking, requiring no centralized database.
- **Unified Status Normalization**: Translates dozens of provider-specific raw status strings into four canonical statuses (`PENDING`, `SUCCESS`, `FAILED`, `HOLD`).
- **Reactive Background Auto-Reload**: A dedicated Vuex store module (`swap/autoReload`) periodically polls and updates history in the background.

---

## `HistoryTransaction` Data Schema

Every provider's historical transactions are normalized into the `HistoryTransaction` interface (`src/api/swap/types.ts`):

```typescript
type HistoryTransaction = {
  fromChain: string;            // Source chain identifier (value from SWAP_CHAINS)
  toChain: string;              // Destination chain identifier (value from SWAP_CHAINS)
  id: number | string;          // Unique identifier for the transaction record
  fromTokenAmount: string;      // Human-readable source amount
  toTokenAmount: string;        // Human-readable destination amount
  status: "PENDING" | "SUCCESS" | "FAILED" | "HOLD"; // Unified lifecycle status
  createTime: string;           // Formatted datetime string (e.g. "YYYY-MM-DD HH:mm:ss")
  depositHashExplore: string;   // Full block explorer URL for the source transaction
  orderId: string;              // Provider order ID or hash
  fromTokenSymbol: string;      // Ticker symbol of sent token (e.g. "USDT")
  toTokenSymbol: string;        // Ticker symbol of received token (e.g. "TON")
  provider: string;             // Winning provider identifier (from SWAP_SERVICES)
};
```

---

## Smart Address Routing Architecture

When the user opens the swap history screen, the application passes an array of all active user wallet addresses across all chains to `coreSwapService.getSwapHistory(addresses)`.

The service deduplicates the list and partitions it into type-safe subsets based on address encoding:

```typescript
const uniqueAddresses = [...new Set(addresses)];

const evmAddresses    = uniqueAddresses.filter(isEVMAddress);        // Matches 0x[a-fA-F0-9]{40}
const venomAddresses  = uniqueAddresses.filter(isValidVenomAddress);  // Matches 0:[a-fA-F0-9]{64}
const solanaAddresses = uniqueAddresses.filter(isValidSolanaAddress); // Matches Base58 string
// TON addresses are identified internally inside Omniston service
```

### Provider Address Dispatch Table

| Provider | Address Subset Dispatched |
|:---|:---|
| **Bridgers** | All unique addresses (EVM, Solana, Tron, TON, BTC, etc.) |
| **OmniBridge** | EVM addresses only (`0x...`) |
| **Changelly** | All unique addresses |
| **Web3World** | Venom addresses only (`0:...`) |
| **1inch Classic** | EVM addresses only (`0x...`) |
| **1inch Fusion V1** | Solana addresses only (Base58) |
| **1inch Fusion V2** | EVM addresses only (`0x...`) |
| **1inch Fusion Plus**| EVM addresses + Solana addresses |
| **Omniston** | All unique addresses (internally filtered to valid TON addresses) |

All 9 provider queries run concurrently via `Promise.all`. The resulting arrays are concatenated and returned as a unified list.

---

## Omniston On-Chain History Resolution (TON)

Unlike centralized bridge APIs, Omniston has no custodial database of orders. Historical swaps on TON are resolved entirely from on-chain transactions via the **TON API**:

1. **Transaction Retrieval**: Queries all account transactions for each user TON address via `tonApi().getAccountTransactions(address)`.
2. **DEX Operation Detection**:
   - **STON.fi**: Detects transactions containing `StonfiSwap` or `StonfiSwapV2` op-codes in outgoing messages, `PtonTonTransfer` in incoming messages (for native TON routes), or the TONCO router contract address.
   - **DeDust**: Detects transactions containing `DedustSwap` in outgoing messages.
3. **Trace Inspection**: For each matching transaction hash, calls `tonApi().getTransactionTrace(hash)` to walk the complete internal message tree.
4. **Amount & Token Extraction**: Resolves exact `fromAmount`, `toAmount`, and token root addresses from the execution trace. Token roots are mapped against `swap-tokens.json` to extract `fromTokenSymbol` and `toTokenSymbol`.
5. **Status Assignment**: Swaps where `toAmount === "0"` or where the message trace encountered an unhandled bounce are classified as `FAILED`. All successfully terminated traces are marked as `SUCCESS`.

---

## Status Normalization Matrix

All provider-specific raw status codes are normalized to standard `SWAP_HISTORY_STATUSES` (`src/api/swap/utils/serviceStatuses.ts`):

```typescript
export const SWAP_HISTORY_STATUSES = {
  PENDING: "PENDING", // Transaction broadcasted, waiting for deposit or fulfillment
  SUCCESS: "SUCCESS", // Order successfully finalized and tokens received
  FAILED:  "FAILED",  // Order aborted, expired, or refunded
  HOLD:    "HOLD",    // Order temporarily halted (e.g. KYC / compliance review)
};
```

### Mapping Rules by Provider

#### Bridgers & OmniBridge
| Raw Status | Normalized Status |
|:---|:---|
| `wait_deposit_send`, `wait_exchange_push`, `wait_exchange_return`, `wait_exchange_return_success`, `wait_receive_confirm`, `wait_receive_send`, `wait_enough_send` | `PENDING` |
| `receive_complete` | `SUCCESS` |
| `timeout`, `wait_deposit_send_fail`, `refund_complete` | `FAILED` |

#### Changelly
| Raw Status | Normalized Status | Notes |
|:---|:---|:---|
| `waiting`, `exchanging`, `sending` | `PENDING` | In progress |
| `finished`, `confirmed` | `SUCCESS` | Completed |
| `failed` | `FAILED` | Transaction failed |
| `hold` | `HOLD` | Flagged for KYC/AML; user must contact `compliance@changelly.com` |

#### 1inch Classic, Fusion V1, Fusion V2
- **API Endpoint**: `GET /history/v2.0/history/${address}/events?limit=100` via `oneInchApi.ts`.
- **Fault Tolerance**: Returns `{ cacheCounter: 0, items: [] }` on network failure. In `oneInchClassic.ts`, history parsing safely checks token existence and actions without throwing runtime errors for tokens outside the local catalog.

| Raw Status | Normalized Status |
|:---|:---|
| `pending`, `0` | `PENDING` |
| `completed`, `filled`, `200` | `SUCCESS` |
| `failed`, `expired`, `301` | `FAILED` |

#### Web3World (Venom)
- Fetches swap orders via GraphQL / indexer client. Catches connection errors and falls back to an empty array without interrupting other provider history checks.

#### 1inch Fusion Plus (Cross-Chain)
| Raw Status | Normalized Status |
|:---|:---|
| `pending` | `PENDING` |
| `executed` | `SUCCESS` |
| `failed` | `FAILED` |

#### Omniston
- Resolved on-chain from TON trace: `toAmount === "0"` → `FAILED`, otherwise → `SUCCESS`.

---

## Background Auto-Reload Module

Swap history is automatically synchronized in the background without requiring user page reloads.

- **Module Location**: `src/store/modules/swap/modules/autoReload/`
- **Mechanism**: A background timer dispatches `fetchHistory` calls at regular intervals.
- **Reactivity**: Fetched transactions are merged into the Vuex store, updating active indicators, notification badges, and the history table in real time.

---

## Usage Example

### Fetching, Sorting, and Filtering History

```typescript
import coreSwapService from '@/api/swap/services/core';

async function loadUserSwapHistory(userAddresses: string[]) {
  // 1. Fetch aggregated history across all 9 providers
  const history = await coreSwapService.getSwapHistory(userAddresses);

  // 2. Sort chronologically (newest first)
  const sortedHistory = [...history].sort(
    (a, b) => new Date(b.createTime).getTime() - new Date(a.createTime).getTime()
  );

  // 3. Filter pending or compliance-hold transactions
  const activeOrders = sortedHistory.filter(
    (tx) => tx.status === 'PENDING' || tx.status === 'HOLD'
  );

  return {
    all: sortedHistory,
    active: activeOrders,
  };
}
```
