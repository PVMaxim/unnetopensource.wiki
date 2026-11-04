# Swap Token List & Manifest

The full list of tokens available for trading and bridging within the United Network Swap engine is maintained in a centralized, static JSON manifest:

```
src/api/manifests/swap-tokens.json
```

This manifest is loaded and exposed by `CoreSwapService` (`src/api/swap/services/core.ts`):

```typescript
import coreSwapService from '@/api/swap/services/core';

// Returns synchronously loaded static manifest tokens (0ms latency)
const manifestTokens: SwapToken[] = coreSwapService.getManifestTokens();

// Returns all tokens with dynamic/asynchronous provider augmentations
const tokens: SwapToken[] = await coreSwapService.getTokens();
```

---

## Key Features

- **Static JSON Manifest**: Verified token configurations stored directly in `src/api/manifests/swap-tokens.json`, eliminating runtime network latency for token discovery.
- **Instantaneous Swap Form Rendering**: `CoreSwapService.getManifestTokens()` immediately populates the store (`SET_SWAP_TOKENS`) and clears `isTokensLoading = false`, delivering instant form interaction while asynchronous provider sync runs in the background.
- **Universal Native Coin Sentinel**: Standardized sentinel address `0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee` (`SWAP_NATIVE_ADDRESS`) represents native gas coins across all blockchains (ETH, BNB, SOL, TON, BTC, etc.).
- **Default Token Mapping**: Out-of-the-box native coin and default stablecoin configurations for each chain to streamline form initialization.
- **Multi-DEX Whitelisting**: Granular parameters supporting cross-chain enablement (`isCrossEnable`), Venom native DEX whitelisting, and provider-specific tickers (e.g., Changelly).
- **Graceful Balance Fallbacks**: `updateAndGetTokenBalance` caches balances in IndexedDB and gracefully returns cached values if an on-chain query fails.

---

## `SwapToken` Data Schema

Each entry in `swap-tokens.json` complies with the `SwapToken` type definition (`src/api/swap/types.ts`):

```typescript
type SwapToken = {
  symbol: string;             // Display symbol (e.g., "USDT", "ETH", "SOL")
  name: string;               // Full token name (e.g., "Tether USD")
  address: string;            // Smart contract address, or SWAP_NATIVE_ADDRESS
  decimals: number;           // Token decimal places (e.g., 18, 6, 9)
  logoURI: string | null;     // URL or asset path to the token icon
  chain: string;              // Blockchain identifier matching SWAP_CHAINS
  ticker?: string;            // Secondary ticker symbol
  isCrossEnable?: number;     // 1 if token is eligible for cross-chain swaps, 0 otherwise
  withdrawGas?: number;       // Estimated gas overhead for withdrawals
  chainId?: string;           // Optional chain numeric identifier (e.g., "1", "56")
  changellyTicker?: string;   // Provider ticker required to request Changelly quotes
  currencyCode?: string;      // Currency code utilized for XRP Ledger issued assets
};
```

### Property Reference

| Property | Type | Description |
|:---|:---|:---|
| `symbol` | `string` | Ticker symbol shown in selectors and quote displays. |
| `name` | `string` | Full descriptive name of the asset. |
| `address` | `string` | Contract address on the host chain, or `SWAP_NATIVE_ADDRESS` for native coins. |
| `decimals` | `number` | Decimals used to convert between human-readable amounts and atomic units. |
| `logoURI` | `string \| null` | URL for the token icon rendered in the UI. |
| `chain` | `string` | Must match one of the keys in `SWAP_CHAINS` (e.g. `ETH`, `BSC`, `TON`). |
| `isCrossEnable` | `number` (optional) | When set to `1`, the token is available for cross-chain bridging routes. |
| `changellyTicker`| `string` (optional) | Identifier required for Changelly. If missing, Changelly ignores this token. |
| `currencyCode` | `string` (optional) | Currency specification for XRP Ledger issued currencies. |

---

## Universal Native Coin Address

All native blockchain coins (Ethereum `ETH`, BNB Chain `BNB`, Solana `SOL`, TON `TON`, Bitcoin `BTC`, Avalanche `AVAX`, etc.) use a universal sentinel address:

```typescript
// src/api/swap/configs.ts
export const SWAP_NATIVE_ADDRESS = "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee";
```

When building transactions:
- If `token.address === SWAP_NATIVE_ADDRESS`: The transaction transfers native coins (no ERC-20 `transfer` or `approve` calls).
- If `token.address !== SWAP_NATIVE_ADDRESS`: The transaction executes token contract calls (e.g. `transfer(to, amount)` or `approve(spender, amount)`).

---

## Default Token Addresses per Blockchain

When a user selects a blockchain in the swap interface, the application pre-selects the native gas coin and a default stablecoin from `src/api/swap/configs.ts`:

| Blockchain | Native Asset (`SWAP_NATIVE_ADDRESS`) | Default Stablecoin / Secondary Token | Contract Address |
|:---|:---|:---|:---|
| **Ethereum (`ETH`)** | ETH (`0xeee…`) | USDT | `0xdAC17F958D2ee523a2206206994597C13D831ec7` |
| **BNB Chain (`BSC`)** | BNB (`0xeee…`) | BSC-USDT | `0x55d398326f99059fF775485246999027B3197955` |
| **Solana (`SOLANA`)**| SOL (`0xeee…`) | USDT | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` |
| **Tron (`TRON`)** | TRX (`0xeee…`) | TRC-20 USDT | `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` |
| **TON (`TON`)** | TON (`0xeee…`) | jUSDT | `EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs` |
| **Arbitrum (`ARBITRUM`)**| ETH (`0xeee…`) | USDT | `0xfd086bc7cd5c481dcc9c85ebe478a1c0b69fcbb9` |
| **Base (`BASE`)** | ETH (`0xeee…`) | USDC | `0x833589fcd6edb6e08f4c7c32d4f71b54bda02913` |
| **Polygon (`POLYGON`)**| MATIC / POL (`0xeee…`) | USDT | `0xc2132D05D31c914a87C6611C10748AEb04B58e8F` |
| **Avalanche (`AVALANCHE`)**| AVAX (`0xeee…`) | USDT | `0x9702230A8Ea53601f5cD2dc00fDBc13d4dF4A8c7` |
| **XRP Ledger (`XRP`)**| XRP (`0xeee…`) | GateHub USD | `rMxCKbEDwqr76QuheSUMdEGf4B9xJ8m5De` |
| **Venom (`VENOM`)** | VENOM (`0xeee…`) | WVENOM | `0:8a4ed4483500caf2d4bb4b56c84df41009cc3d0ed6a9de05d853e26a30faeced` |

---

## Token Filtering & Whitelisting Logic

### 1. Filtering Tokens by Network
To populate the token picker for a specific blockchain:

```typescript
import coreSwapService from '@/api/swap/services/core';
import { SWAP_CHAINS } from '@/api/constants-types';

const getTokensForChain = (chain: string): SwapToken[] => {
  return coreSwapService.getTokens().filter((t) => t.chain === chain);
};

// Example: Get all tokens available on TON
const tonTokens = getTokensForChain(SWAP_CHAINS.TON);
```

### 2. Web3World Whitelist (Venom DEX)
The Web3World service only supports a curated subset of Venom tokens. This whitelist is defined in `src/api/swap/configs.ts` as `web3WorldWhiteListCurrencies`:

```typescript
export const web3WorldWhiteListCurrencies: string[] = [
  "0:8a4ed4483500caf2d4bb4b56c84df41009cc3d0ed6a9de05d853e26a30faeced", // WVENOM
  // Additional approved TIP-3 token root addresses
];
```

Any Venom token whose contract address is not in this array will be bypassed by Web3World during `checkDirection`.

### 3. Changelly Ticker Requirement
Changelly matches assets using internal tickers rather than smart contract addresses. 
- A token pair is eligible for Changelly **only if** both `fromToken.changellyTicker` and `toToken.changellyTicker` are non-empty strings.
- Tokens missing `changellyTicker` are excluded from Changelly quote queries.

---

## Usage Example

### Working with Manifest Tokens

```typescript
import coreSwapService from '@/api/swap/services/core';
import { SWAP_NATIVE_ADDRESS } from '@/api/swap/configs';
import { SWAP_CHAINS } from '@/api/constants-types';

// 1. Retrieve all tokens
const allTokens = coreSwapService.getTokens();

// 2. Find native coin for Ethereum
const nativeEth = allTokens.find(
  (t) => t.chain === SWAP_CHAINS.ETH && t.address === SWAP_NATIVE_ADDRESS
);

// 3. Find USDT on Arbitrum
const arbUsdt = allTokens.find(
  (t) => t.chain === SWAP_CHAINS.ARBITRUM && t.symbol === 'USDT'
);

// 4. Verify cross-chain eligibility and commit selection to store
const isCrossEligible = arbUsdt?.isCrossEnable === 1;
if (isCrossEligible) {
  store.dispatch("swap/setToToken", arbUsdt);
}
```
