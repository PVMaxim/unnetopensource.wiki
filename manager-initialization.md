# Manager Initialization & Chain Registry

Interaction with different blockchains is standardized through the `BlockchainManager` interface (`src/api/common.ts`). Managers are instantiated, configured, and cached via the centralized **Chain Registry** architecture in `src/api/ApiHandler.ts`.

---

## The `BlockchainManager` Interface

Every blockchain manager implements the common `BlockchainManager` interface:

- **Token Management**: `getToken(id)`, `getTokens()`, `addToken(token)`.
- **Address Derivation**: `getWalletAddress(keys: PublicKeyCardType): Promise<string>`.
- **Address Validation**: `isValidAddress(address: string): boolean`.
- **Native Coin Access**: `nativeCoin` (`NativeCoinBase`).
- **Transaction History**: `getTransactions(args)`.

---

## Chain Registry Architecture (`chainRegistry`)

In `src/api/ApiHandler.ts`, all supported blockchains are declared in `chainRegistry`:

```typescript
const chainRegistry: Record<string, ChainConfig> = {
  [RPC_NAMES.VENOM]: { manifest: venomManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.ETH]: { manifest: ethereumManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.BSC]: { manifest: binanceManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.TRON]: { manifest: tronManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.TON]: { manifest: tonManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.BTC]: { manifest: bitcoinManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.SOLANA]: { manifest: solanaManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.ARBITRUM]: { manifest: arbitrumManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.BASE]: { manifest: baseManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.POLYGON]: { manifest: polygonManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.AVALANCHE]: { manifest: avalancheManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.XRP]: { manifest: xrplManifest, ref: shallowRef(undefined), hasExtraTokens: true },
  [RPC_NAMES.COTI]: { manifest: cotiManifest, ref: shallowRef(undefined), hasExtraTokens: true, storage: new CotiApproveKey() },
  [RPC_NAMES.KATANA]: { manifest: katanaManifest, ref: shallowRef(undefined), hasExtraTokens: true },
};
```

Each network configuration specifies:
- `manifest`: Parsed JSON network manifest from `src/api/manifests/`.
- `ref`: `shallowRef<BlockchainManager | undefined>` holding the singleton instance.
- `hasExtraTokens`: Flag indicating whether user-added custom tokens should be synchronized.
- `storage`: Optional chain-specific persistent storage (e.g. `CotiApproveKey`).

---

## Manager Retrieval (`getOrCreateManager` & `getManager`)

```typescript
export function getOrCreateManager(rpcName: string, isForced = false): BlockchainManager {
  let resolvedName = rpcName;
  let config = chainRegistry[resolvedName];

  // Resolve case-insensitive names, display names, and swapChain aliases
  if (!config && rpcName) {
    const rawKey = rpcName.toLowerCase().trim();
    const matchedRpc = rpcList.find(
      (rpc) =>
        rpc.name.toLowerCase() === rawKey ||
        (rpc.swapChain && rpc.swapChain.toLowerCase() === rawKey) ||
        (rpc.displayName && rpc.displayName.toLowerCase() === rawKey)
    );
    if (matchedRpc && chainRegistry[matchedRpc.name]) {
      resolvedName = matchedRpc.name;
      config = chainRegistry[resolvedName];
    }
  }

  if (!config) {
    throw new Error(`Unsupported network: ${rpcName}`);
  }

  if (config.ref.value === undefined || isForced) {
    config.ref.value = createManager({
      manifest: config.manifest,
      extraTokens,
      storage: config.storage,
    });
  }

  return config.ref.value;
}

export function getManager(rpcName: string, isForced = false): BlockchainManager | undefined {
  try {
    return getOrCreateManager(rpcName, isForced);
  } catch {
    return undefined;
  }
}
```

---

## Pre-Flight Application Checks (`runApplicationChecks`)

To guarantee data consistency and detect chain manifest updates on startup, `runApplicationChecks()` (`src/api/updatesChainResponsability.ts`) runs a Chain of Responsibility:

1. **Initialization Guard**: Calls `await ensureInitialized()` (`src/api/init.ts`) to ensure data migration and store modules (`lang`, `settings`, `user`, `swapHistory`) finish loading in isolated `try/catch` blocks.
2. **`ProviderCountCheckHandler`**: Verifies that the configured providers in Vuex match `rpcList`. If a network mismatch is detected, resets session and routes to authorization.
3. **`TokenCountCheckHandler`**: Checks if the stored token balances for each network contain all manifest tokens. If new tokens were added to a manifest, merges them into the user's list without re-ordering existing balances or overwriting cached values.
4. **`SanityCheckHandler`**: Final pre-flight verification before rendering the dashboard.
