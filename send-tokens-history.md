# Transaction History

The transaction history functionality allows users to view past incoming and outgoing transactions for a specific token. It is implemented using a specialized component that interacts with the blockchain abstraction layer to fetch transaction data.

## Implementation Details

### 1. Token Interface

The core logic for fetching transactions resides in the `Token` interface (defined in `src/api/common.ts`). All supported blockchain tokens (EVM, TON, Solana, etc.) implement the `getTransactions` method.

```typescript
export interface TransactionInfo {
    id: string;
    success: boolean;
    confirmed: boolean;
    direction: "in" | "out";
    timestamp: number; // Unix timestamp
    amount: string;
    scannerUrl: string; // Link to block explorer
}

export interface Token {
    getTransactions(args: {
        owner: string;
        limit: number;
        offset?: number;
    }): Promise<{
        total: number;
        items: TransactionInfo[];
    }>;
}
```

### 2. Frontend Components: `TokenTransactionList.vue` & `ProviderTransactionList.vue`

The `TokenTransactionList` component (`src/components/TokenTransactionList.vue`) renders transactions for the active selected token, while `ProviderTransactionList.vue` renders network-wide transaction history on the Dashboard.

#### Key Functions and Reactive Behaviors:
- **`fetchTransactions(isRefresh)`**: Requests a page of transactions based on `pagination.limit` and offset.
- **Dynamic Limit Watcher**: Watches `props.historyPageLimit` to adjust pagination limit dynamically when container viewport height changes:
  ```typescript
  watch(() => props.historyPageLimit, async (newLimit) => {
    if (newLimit && newLimit > 0 && newLimit !== pagination.limit) {
      pagination.limit = newLimit;
      pagination.page = 1;
      await fetchTransactions();
    }
  });
  ```
- **Flex Layout and Height**: Container defaults to `min-height: 200px` with flex layout, preventing scroll jumping.
- **Pull-to-Refresh**: Uses `<PullToRefresh :isLoading="loadingRefresh" @refresh="refreshHandler">`.

---

### 3. Blockchain Query Optimizations

- **EVM Networks**: Native transactions and ERC-20 token events are fetched concurrently via `Promise.allSettled([this._history.getNativeTransactions(), this._history.getAllTokenTransactions()])` in `EvmManager.getTransactions()`.
- **XRP Ledger (XRPL)**: Both `getTransactions` and `getAllTransactions` pass `ledger_index_min: -1` and `ledger_index_max: -1` to query the entire indexed ledger without missing historical transfers.
- **Solana**: Catches HTTP 502/504 gateway timeout errors gracefully and returns an empty list rather than breaking component lifecycle.

### 3. Data Fetching Logic in Components

In `src/components/TokenTransactionList.vue`, transaction fetching is tied directly to the reactive store state:

```typescript
import { ref, computed } from 'vue';
import { useStore } from 'vuex';
import { getToken } from '@/api/ApiHandler';
import type { TransactionInfo } from '@/api/common';

const store = useStore();
const transactionsList = ref<TransactionInfo[]>([]);
const pagination = ref({ page: 1, limit: 10, total: 0 });
const isLoading = ref(false);

const currentOffset = computed(() => (pagination.value.page - 1) * pagination.value.limit);

async function loadTransactions(isRefresh = false) {
  if (isRefresh) {
    pagination.value.page = 1;
  }
  isLoading.value = true;

  try {
    const selectedToken = store.state.user.selectedToken?.[store.state.settings.rpcProvider?.name];
    if (!selectedToken?.root || !store.state.user.accountAddress) {
      transactionsList.value = [];
      return;
    }

    const tokenInstance = await getToken(selectedToken.root);
    const response = await tokenInstance.getTransactions({
      owner: store.state.user.accountAddress,
      limit: pagination.value.limit,
      offset: currentOffset.value,
    });

    transactionsList.value = response?.items || [];
    pagination.value.total = response?.total || 0;
  } catch (err) {
    transactionsList.value = [];
    pagination.value.total = 0;
  } finally {
    isLoading.value = false;
  }
}
```

## User Interface Features

- **Direction Indicators**: Distinct indicators for incoming (`"in"`) and outgoing (`"out"`) transfers.
- **Status Badges**: Shows "Success", "Failed", or "Pending" based on on-chain confirmation.
- **Pagination**: Allows users to navigate through transaction pages with dynamic offset calculation.
- **Explorer Link**: Direct links to view transactions in the native block explorer (e.g., Etherscan, Solscan, Tonscan).
