# Swap Services & Providers

All liquidity providers, decentralized exchanges (DEXs), and cross-chain bridging protocols in United Network implement a standardized provider interface: **`ISwapService`** (`src/api/swap/types.ts`).

This abstraction allows `CoreSwapService` to query quotes, estimate fees, build transactions, and retrieve historical orders in a unified, provider-agnostic manner.

---

## Key Features

- **Standardized Interface**: All providers implement identical contract methods (`checkDirection`, `getQuote`, `createTransaction`, `createPrepareTransaction`, `getSwapHistory`).
- **Hybrid Execution Routes**: Combines cross-chain bridges (Bridgers, OmniBridge, Changelly, 1inch Fusion Plus) with native same-chain DEX aggregators (1inch Classic, Omniston, Web3World, 1inch Fusion V1/V2).
- **Atomic Cross-Chain Swaps**: Integrates 1inch Fusion Plus with local hashlock/timelock secret generation (`genSecretsAndHashes`) for trustless settlement.
- **Route-Specific Priorities**: Prioritizes specialized providers on specific chains (e.g., Omniston on TON) before falling back to general bridges.

---

## `ISwapService` Interface Specification

Every provider class in `src/api/swap/services/` implements the following contract:

```typescript
interface ISwapService {
  name: string;
  checkDirection(fromToken: SwapToken, toToken: SwapToken): boolean;
  getQuote(params: GetQuoteParams, signal: AbortSignal): Promise<QuoteResponse>;
  createTransaction(params: GetTransactionParams): Promise<{ tx: Request; orderId: string }>;
  createPrepareTransaction(params: GetTransactionParams): Promise<Request>;
  getSwapHistory(addresses: string[]): Promise<HistoryTransaction[]>;
}
```

### Method Breakdown

#### 1. `checkDirection(fromToken: SwapToken, toToken: SwapToken): boolean`
Evaluates whether the provider supports the requested token pair.
- **Parameters**: `fromToken`, `toToken`.
- **Returns**: `true` if supported; `false` otherwise.
- **Behavior**: Called during Step 1 of quote discovery to filter out non-viable providers before making network calls.

#### 2. `getQuote(params: GetQuoteParams, signal: AbortSignal): Promise<QuoteResponse>`
Requests a live quote from the provider's backend or on-chain protocol.
- **Parameters**: `GetQuoteParams` (`fromToken`, `toToken`, `amount`, `accountAddress`, `slippage`) and an `AbortSignal`.
- **Returns**: A normalized `QuoteResponse` containing estimated output, minimum output, fees, and provider-specific payload.

#### 3. `createTransaction(params: GetTransactionParams): Promise<{ tx: Request; orderId: string }>`
Constructs the actual unsigned transaction for execution.
- **Parameters**: `GetTransactionParams` including tokens, amounts, card keys (`publicKeyCard`), slippage, and optional quote data.
- **Returns**: An executable `Request` object ready for hardware card signing via `tx.send()`, along with an `orderId`.

#### 4. `createPrepareTransaction(params: GetTransactionParams): Promise<Request>`
Constructs an identical unsigned transaction payload for network fee estimation without committing an order.
- **Parameters**: Same as `createTransaction`.
- **Returns**: A `Request` object to call `tx.estimateFee()`.

#### 5. `getSwapHistory(addresses: string[]): Promise<HistoryTransaction[]>`
Fetches historical orders associated with the user's addresses.
- **Parameters**: Array of wallet addresses.
- **Returns**: An array of `HistoryTransaction` objects normalized to `SWAP_HISTORY_STATUSES`.

---

## Detailed Provider Breakdown

### 1. Bridgers

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.Bridgers` (`"Bridgers"`) |
| **Supported Chains** | `ETH`, `BSC`, `TRON`, `TON`, `SOLANA`, `BTC`, `AVALANCHE`, `BASE`, `ARBITRUM`, `POLYGON`, `XRP` |
| **Swap Types** | Cross-chain and Same-chain |
| **Default Priority** | **Yes** (Universal fallback provider) |
| **Support Contact** | `support@bridgers.xyz` |

Bridgers is the primary cross-chain bridge in United Network. It supports the widest selection of token pairs and routes.
- **Exception**: Bridgers explicitly rejects pairs where `fromToken` is Ethereum USDT (`0xdac17f...`). In that case, OmniBridge handles the route.
- **Post-Broadcast Requirement**: After signing and broadcasting the transaction, the client must call `bridgersService.updateOrderAnaUploadHash` to submit the transaction hash to the Bridgers backend. The service polls every 5 seconds (up to 30 attempts) until the deposit is confirmed.

---

### 2. OmniBridge

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.OmniBridgs` (`"OmniBridgs"`) |
| **Supported Chains** | `ETH` → Any supported chain |
| **Trigger Rule** | Only active when `fromToken.chain === ETH` and `fromToken.address === ETH_USDT_ADDRESS` |
| **Swap Types** | Cross-chain |
| **Support Contact** | `support@bridgers.xyz` |

OmniBridge is a dedicated route specifically tuned for exits from Ethereum USDT. Its `checkDirection` strictly returns `true` only for ETH USDT, keeping it inactive for all other pairs. Like Bridgers, it requires post-broadcast registration via `updateOrderAnaUploadHash`.

---

### 3. Changelly

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.Changelly` (`"Changelly"`) |
| **Supported Chains** | All chains in `SWAP_CHAINS` |
| **Swap Types** | Cross-chain and Same-chain |
| **Prerequisite** | Both `fromToken.changellyTicker` and `toToken.changellyTicker` must be populated |
| **Support Contact** | `compliance@changelly.com` |

Changelly provides centralized exchange liquidity. When `createTransaction` is called, Changelly creates an exchange order and returns a temporary `payinAddress`. The wallet then generates a `token.transfer` transaction sending user funds to that `payinAddress`.
- In `createPrepareTransaction`, Changelly uses mock addresses so no order is opened during fee calculation.
- Orders in `HOLD` status indicate compliance / KYC review; users are advised to contact support.

---

### 4. Web3World

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.Web3World` (`"Web3World"`) |
| **Supported Chains** | `VENOM` only |
| **Swap Types** | Same-chain (`VENOM` ↔ `VENOM`) |
| **Token Whitelist** | Restricted to `web3WorldWhiteListCurrencies` in `src/api/swap/configs.ts` |
| **Support Contact** | `info@web3.world` |

Web3World is the native DEX on the Venom blockchain. It handles two transaction flows:
1. **Wrap / Unwrap**: Wrapping native VENOM to WVENOM (and vice versa) through the `WVenomVault` smart contract.
2. **DEX Swaps**: Token-to-token swaps through Web3World liquidity pools via `getSwapPayload`.

---

### 5. 1inch Classic

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.OneInch` (`"1Inch"`) |
| **Supported Chains** | `ETH`, `BSC`, `AVALANCHE`, `BASE`, `ARBITRUM`, `POLYGON` |
| **Swap Types** | **Same-chain only** (`fromToken.chain === toToken.chain`) |
| **Documentation** | [1inch Aggregation Protocol](https://portal.1inch.dev/documentation/swap/introduction) |

1inch Classic aggregates liquidity across all major EVM DEXs to find the best single-chain execution path.
- **Approval**: Non-native ERC-20 tokens require approving `quote.txData.contractAddress` as a spender before swapping.
- **Execution**: Invokes `token.swap({ to, data, value })` using calldata returned by the 1inch API.

---

### 6. Omniston

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.Omniston` (`"Omniston"`) |
| **Supported Chains** | `TON` only |
| **Swap Types** | Same-chain (`TON` ↔ `TON`) |
| **Priority** | **Highest for `TON|TON`**: Always selected over Bridgers when its quote is valid |

Omniston is the premier liquidity aggregator on TON, routing orders through [STON.fi](https://ston.fi) and [DeDust](https://dedust.io).
- **Quote via WebSocket**: Quotes are fetched via real-time WebSocket connection (`omnistonApi.getQuote`). The response returns a `SwapQuoteResponse` object that must be passed directly into `createTransaction` as `params.quote`.
- **On-Chain History**: Omniston does not use a server-side history database. Instead, history is decoded on-chain using TON API transaction traces (`StonfiSwap`, `DedustSwap`, `PtonTonTransfer`).

---

### 7. 1inch Fusion V1

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.OneInchFusionV1` (`"1InchFusionV1"`) |
| **Supported Chains** | `SOLANA` only |
| **Swap Types** | Same-chain Solana swaps |
| **SDK** | `@1inch/solana-fusion-sdk` |

Handles intent-based Solana swaps. Constructs Solana program instructions via `FusionSwapContract`, signed with the user's Ed25519 card key. History is retrieved by maker address from the 1inch Solana Fusion API.

---

### 8. 1inch Fusion V2

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.OneInchFusionV2` (`"1InchFusionV2"`) |
| **Supported Chains** | `ETH`, `BSC`, `AVALANCHE`, `BASE`, `ARBITRUM`, `POLYGON` |
| **Swap Types** | Same-chain EVM limit orders |
| **SDK** | `@1inch/fusion-sdk` |

Constructs `LimitOrderV4Struct` orders executed gaslessly by professional resolvers. Orders are authorized via EIP-712 structured typed data signatures (`EvmTypedDataRequestSecp`) on the hardware card.

---

### 9. 1inch Fusion Plus

| Attribute | Details |
|:---|:---|
| **Constant** | `SWAP_SERVICES.OneInchFusionPlus` (`"1InchFusionPlus"`) |
| **Supported Chains** | `ETH`, `BSC`, `AVALANCHE`, `BASE`, `ARBITRUM`, `POLYGON`, `SOLANA` |
| **Swap Types** | **Cross-chain atomic swaps** (`fromToken.chain !== toToken.chain`) |
| **SDK** | `@1inch/cross-chain-sdk` |

The most advanced cross-chain provider in the stack, facilitating atomic swaps via Hash Time-Locked Contracts (HTLCs):
1. **Secret Generation**: Cryptographic secrets and hashes are generated client-side via `genSecretsAndHashes`.
2. **Deposit Escrow**: User escrows funds on the source blockchain.
3. **Resolver Fill & Secret Reveal**: Resolvers fill the order on the destination chain, after which secrets are revealed to unlock funds.
4. **Modal Component**: Managed by `OneInchCrossChainModal.vue` for multi-step progress tracking.

---

## Provider Comparison Matrix

| Provider | Constant Value | Supported Chains | Cross-Chain | Same-Chain | History Source |
|:---|:---|:---|:---:|:---:|:---|
| **Bridgers** | `"Bridgers"` | 11 Chains (All except ETH USDT) | ✅ | ✅ | Centralized API |
| **OmniBridge** | `"OmniBridgs"` | `ETH` → All Chains | ✅ | ❌ | Centralized API |
| **Changelly** | `"Changelly"` | All Chains | ✅ | ✅ | Centralized API |
| **Web3World** | `"Web3World"` | `VENOM` | ❌ | ✅ | Venom Indexer |
| **1inch Classic** | `"1Inch"` | 6 EVM Chains | ❌ | ✅ | 1inch API |
| **Omniston** | `"Omniston"` | `TON` | ❌ | ✅ | **On-Chain TON Traces** |
| **1inch Fusion V1** | `"1InchFusionV1"` | `SOLANA` | ❌ | ✅ | 1inch Fusion API |
| **1inch Fusion V2** | `"1InchFusionV2"` | 6 EVM Chains | ❌ | ✅ | 1inch Fusion API |
| **1inch Fusion Plus**| `"1InchFusionPlus"`| 6 EVM Chains + `SOLANA` | ✅ | ❌ | Cross-Chain SDK API |

---

## Route Priorities & Fallback Mechanics

Route selection priorities are configured in `serviceDexPriorityByRoute` (`src/api/swap/configs.ts`):

```typescript
export const serviceDexPriorityByRoute: RoutePriorityMap = new Map([
  ["TON|TON", SWAP_SERVICES.Omniston],
]);
```

- When swapping from **TON to TON**, if Omniston returns a valid quote (`toTokenAmount > 0`), it is **guaranteed** to be selected.
- For all other routes without an explicit entry in `serviceDexPriorityByRoute`, **Bridgers is the default fallback**.
