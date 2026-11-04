# Token Search, Discovery & Selection

The token search system allows users to discover, select, and add tokens across all supported blockchains. It powers both the Dashboard token discovery flow and the Send/Swap token selection modals.

---

## Discovery Modes

1. **Search by Text**: Matches token symbol or descriptive name (e.g., "USDT", "Wrapped Bitcoin") against local manifest tokens and price provider repositories.
2. **Search by Address**: Direct contract lookup on the target blockchain.
   - **Validation**: Address must pass the chain's `isValidAddress(address)`.
   - **Manifest Fast-Path**: Checked immediately via `findTokenInManifest(address)` (`src/api/manager-base.ts`) to resolve cached metadata in O(1) time without network latency.
   - **On-Chain Verification**: If absent from manifests, queries token contract directly (`_checkTokenOnChain`) to resolve symbol, name, and decimals.

---

## Implementation Architecture

### 1. Debounced Search Input (`SearchTokens.vue`)
- Listens for input changes with a 1000ms debounce.
- Executes `mgr.findTokens(searchQuery)`.
- Renders results through `SearchTokenList.vue` with flexible column sizing (`min-height: 200px`).

### 2. Multi-Source Search Strategy (`BlockchainManagerBase.findTokens`)
Search follows a priority hierarchy:
1. **Active Session Tokens**: Returns tokens already loaded in the manager.
2. **Manifest Fast-Path**: Scans `manifest.tokens.mandatory` and `manifest.tokens.all`.
3. **Price Provider (CoinGecko)**: Queries matching asset IDs for the active blockchain platform.
4. **On-Chain Inspection**: Calls token contracts on-chain for unindexed contract addresses.

### 3. Adding Custom Tokens (`SearchTokenListItem.vue`)
1. User confirms addition via `AlertConfirmModal.vue`.
2. `mgr.addToken(token)` registers the token into the active `BlockchainManager`.
3. The token contract address is persisted to encrypted storage via `customtoken/setCustomToken`.
4. Dispatches `user/setTokenBalanceItem` with `action: 'newToken'` to immediately initialize balance and price tracking.

---

## Token Selection Modals (`SelectToken.vue` & `SelectTokenItem.vue`)

Used in Send and Swap workflows for picking source and destination assets:

### `SelectToken.vue`
- **Dismissal Controls**: Closes on background backdrop click or by pressing the `Escape` key.
- **Search Optimization**: Debounces filter inputs and preserves focus.
- **Scroll Pagination Sentinel**: Uses `v-intersect.once` from `src/plugins/intersect/index.js` to dynamically load batches of tokens as the user scrolls, avoiding DOM overload on long lists.

### `SelectTokenItem.vue`
- **Store-First Balance Check**: Checks `checkExistingBalance` against `store.state.user.tokenBalance` before initiating network balance requests.
- **Debounced RPC Calls**: Debounces on-chain queries to protect RPC endpoints from rate limits when scrolling.

---

## Token Icon Preloading & Zero-Flicker Rendering (`TokenIcon.vue`)

Token icons are rendered via `TokenIcon.vue` and `SwapTokenIcon.vue` using caching and local SVG fallbacks:

```typescript
// src/api/token-icons.ts
const tokenIcons = import.meta.glob('../components/svg/tokens/*/*.vue', { eager: true });
const tokenSymbolIcons = import.meta.glob('../components/svg/tokens/*.vue', { eager: true });
```

- **Eager Glob Import**: Local SVGs are bundled and immediately available synchronously.
- **Synchronous Cache Lookup**: `getCachedTokenIconUrlSync(address, symbol)` returns pre-verified image URLs immediately.
- **Image Preloading**: `preloadTokenIconUrl(url)` fetches image assets into browser cache ahead of render, eliminating blank-icon flickering during modal transitions.
    });

  } catch (error) {
    throw new Error("Failed to register custom token", { cause: error });
  }
};
```

---

## Data Persistence
Custom tokens are stored in a network-specific and account-specific store module (`dynamicCustomToken.js`). This ensures that:
- Tokens added on Ethereum don't appear on Solana.
- Tokens are associated with the specific public key of the connected card/wallet.
- The list is automatically reloaded when the `BlockchainManager` is initialized from the store's `extraTokens` state.
