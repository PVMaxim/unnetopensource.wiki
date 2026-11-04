# Dashboard Page & Token Balances

The Dashboard page (`src/pages/Dashboard.vue`) is the central hub of the application, providing a unified view of multi-chain assets. It displays aggregated network valuations in USD, individual token holdings, and access to Send, Receive, and Swap operations.

---

## Key Features

- **Total Balance Display**: Aggregated USD value across all tokens for the active blockchain network.
- **Stale-While-Revalidate Token List**: Instantly renders known token metadata and cached balances, updating them progressively in the background.
- **Streaming Worker Pool**: Asynchronous concurrency pool (limit 6) preventing UI thread stalls.
- **Decoupled Price & Balance Resolution**: On-chain balance renders immediately without waiting for CoinGecko tariff responses.
- **Automatic Numeric Sorting**: Balances are automatically sorted in descending numerical order.
- **Pull-to-Refresh**: Triggers an on-demand cache invalidation and forced on-chain query via `setTokensBalances(true)`.

---

## Token Lifecycle and Architecture

### 1. Synchronous Token Seeding (`seedProviderTokenList`)

To eliminate UI flickering and blank states when switching networks or mounting the dashboard, `seedProviderTokenList(rpcProvider, isForced)` (`src/api/ApiHandler.ts`) runs before network requests:

1. Retrieves registered tokens synchronously from the active `BlockchainManager` (`mgr.getTokens()`).
2. Compares against `store.state.user.tokenBalance[rpcProvider]`.
3. Seeds missing token metadata (`root`, `symbol`, `name`, `iconUrl`, `isMandatory`, `additionalData`) while preserving any existing balance values.
4. Commits the updated list to `user/setTokenBalance`.

### 2. Streaming Balance Fetching (`setTokensBalances`)

Full network refreshes use an asynchronous worker pool:

- **Function**: `setTokensBalances(isForced = false, targetProvider?: string)`
- **Concurrency**: 6 concurrent workers process the tokens queue in parallel.
- **Deduplication**: `pendingProviderBalances` map prevents duplicate simultaneous executions for the same provider.
- **Cache Invalidation**: When `isForced = true`, address cache and cooldown timestamps are cleared, and `_balanceReader.clearCache()` is invoked on managers that support it.

```typescript
// src/api/ApiHandler.ts
const concurrencyLimit = 6;
let cursor = 0;
const workers = Array.from({ length: Math.min(concurrencyLimit, tokens.length) }, async () => {
  while (cursor < tokens.length) {
    const currentIndex = cursor++;
    const tokenItem = tokens[currentIndex];
    if (tokenItem) {
      await setTokenBalance(tokenItem.id, rpcProvider, isForced);
    }
  }
});
await Promise.allSettled(workers);
setProviderUSDBalance(rpcProvider);
```

### 3. Progressive Token Updates (`setTokenBalance`)

Individual token balances are updated with decoupled commitments:

1. **Anti-Spam Filter**: Calls within `GLOBAL_TOKEN_FETCH_COOLDOWN_MS` (5000ms) return early unless `isForced = true`.
2. **On-Chain Balance**: Resolves `token.getAvailableBalance(walletAddress)` directly from the blockchain node.
3. **Immediate Commit**: The balance and token identity are committed to `user/setTokenBalanceItem` immediately.
4. **Decoupled Price & Icon Resolution**: Concurrently runs `token.getPrice()` and `token.getIconUrl()` in the background (`priceAndIconPromise`). When settled, commits a second snapshot with updated pricing and recalculates total USD balance (`setProviderUSDBalance`).

---

## Store Sorting Mechanism

Mutations in `src/store/modules/user.js` (`SET_TOKEN_BALANCE` and `SET_TOKEN_BALANCE_ITEM`) enforce descending numeric sort order on all list modifications:

```javascript
state.tokenBalance[provider] = [...list].sort(
  (a, b) => (Number(b?.balance) || 0) - (Number(a?.balance) || 0)
);
```

This prevents `NaN` evaluation issues when balances are zero, null, or string formatted.

---

## Price Tracking via CoinGecko

Token USD values and 24-hour variations are fetched via the `PriceProvider` class (`src/api/pricing.ts`):

- **Batching**: Multiple token contract addresses are coalesced into a single CoinGecko query.
- **Contract Memoization**: `_tickerByAddressCache` maps contract addresses to CoinGecko platform IDs to avoid repeated manifest scans.
- **Memory Caching**: Resolved prices are merged into `_cachedPrices` to minimize external network requests.

---

## Component Integration

### `Dashboard.vue`
- Binds `<PullToRefresh :isLoading="loadingRefresh" @refresh="refreshHandler">`.
- In `refreshHandler`: executes `await setTokensBalances(true)` in a `try / finally` block resetting `loadingRefresh.value = false`.
- In `onMounted`: dispatches `setTokensBalances(false)` in the background while displaying cached store balances.

### `DashboardList.vue`
- Calls `seedProviderTokenList(providerName, false)` and `setTokensBalances(false, providerName)` on initial load and on `rpcProviderChange`.
- Uses flex layout with `min-height: 200px` for smooth layout transitions.

### `DashboardListItem.vue`
- Renders `<Loading :size="18" :borderWidth="3" />` while `balance` is `null` or `undefined`.
- Only triggers `setTokenBalance` if balance is unpopulated in the store.
