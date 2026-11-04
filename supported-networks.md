# Supported Networks & Chain Management

The United Wallet architecture is modular and multi-chain by design. All blockchain interactions are handled by dedicated `BlockchainManager` instances instantiated by `createManager` (`src/api/factory.ts`).

---

## Supported Blockchains List

The wallet natively integrates 14 blockchain networks across EVM, UTXO, and custom VM architectures:

| Network | Manifest File | Network Type (`type`) | Architecture / Model | Default RPC / Node Endpoint |
| :--- | :--- | :--- | :--- | :--- |
| **Solana** | `src/api/manifests/solana.json` | `solana` | High-throughput Layer-1 (Ed25519) | `https://api.mainnet-beta.solana.com` |
| **Bitcoin** | `src/api/manifests/bitcoin.json` | `bitcoin` | UTXO / Secp256k1 | `https://mempool.space` |
| **Ethereum** | `src/api/manifests/ethereum.json` | `evm` | EVM Layer-1 (ERC-20, Multicall) | `https://ethereum-rpc.publicnode.com` |
| **BNB Chain** | `src/api/manifests/binance.json` | `evm` | EVM Layer-1 / BSC | `https://bsc-dataseed.binance.org` |
| **Tron** | `src/api/manifests/tron.json` | `tron` | TVM / TRC-20 | `https://api.trongrid.io` |
| **TON** | `src/api/manifests/ton.json` | `ton` | The Open Network / Jettons | `https://toncenter.com/` |
| **Arbitrum** | `src/api/manifests/arbitrum.json` | `evm` | Ethereum Layer-2 (Optimistic Rollup) | `https://arb1.arbitrum.io/rpc` |
| **Base** | `src/api/manifests/base.json` | `evm` | Ethereum Layer-2 (OP Stack) | `https://mainnet.base.org` |
| **Polygon** | `src/api/manifests/polygon.json` | `evm` | EVM Sidechain / POS | `https://polygon-bor-rpc.publicnode.com` |
| **Avalanche** | `src/api/manifests/avalanche.json` | `evm` | C-Chain EVM | `https://api.avax.network/ext/bc/C/rpc` |
| **XRP Ledger** | `src/api/manifests/xrpl.json` | `xrpl` | Rippled / Issued Currencies | `wss://xrplcluster.com/` |
| **Coti** | `src/api/manifests/coti.json` | `coti` | Privacy-focused EVM Layer-2 | `https://mainnet.coti.io/rpc` |
| **Katana** | `src/api/manifests/katana.json` | `evm` | EVM Network | `https://rpc.katana.network` |
| **Venom** | `src/api/manifests/venom.json` | `venom` | TVM Mesh Network | `https://jrpc.venom.foundation/rpc` |

---

## How to Enable, Disable, or Remove a Blockchain

You do **not** need to delete code or modify complex components to remove a blockchain. 

All active blockchains displayed in the UI, network selectors, balance fetchers, and swap routing are controlled from a single array: **`rpcList`** in **`src/api/constants-types.ts`**.

### Disabling a Blockchain

To hide or disable any blockchain, open `src/api/constants-types.ts` and simply **comment out its entry** in `rpcList`:

```typescript
// file: src/api/constants-types.ts

export const rpcList: RpcListItem[] = [
  { name: RPC_NAMES.SOLANA, type: 'solana', swapChain: SWAP_CHAINS.SOLANA, serialnumber: 1 },
  { name: RPC_NAMES.BTC, type: 'bitcoin', swapChain: SWAP_CHAINS.BTC, serialnumber: 2 },
  { name: RPC_NAMES.ETH, type: 'evm', swapChain: SWAP_CHAINS.ETH, serialnumber: 3 },
  { name: RPC_NAMES.BSC, type: 'evm', swapChain: SWAP_CHAINS.BSC, serialnumber: 4 },
  { name: RPC_NAMES.TRON, type: 'tron', swapChain: SWAP_CHAINS.TRON, serialnumber: 5 },
  { name: RPC_NAMES.TON, type: 'ton', swapChain: SWAP_CHAINS.TON, serialnumber: 6 },
  { name: RPC_NAMES.ARBITRUM, type: 'evm', swapChain: SWAP_CHAINS.ARBITRUM, serialnumber: 7 },
  { name: RPC_NAMES.BASE, type: 'evm', swapChain: SWAP_CHAINS.BASE, serialnumber: 8 },
  { name: RPC_NAMES.POLYGON, type: 'evm', swapChain: SWAP_CHAINS.POLYGON, serialnumber: 9 },
  { name: RPC_NAMES.AVALANCHE, type: 'evm', swapChain: SWAP_CHAINS.AVALANCHE, serialnumber: 10 },
  { name: RPC_NAMES.XRP, type: 'xrpl', swapChain: SWAP_CHAINS.XRP, serialnumber: 11 },

  // Example: Comment out COTI, Katana, or Venom to completely remove them from the wallet:
  // { name: RPC_NAMES.COTI, type: 'coti', swapChain: undefined, serialnumber: 12 },
  // { name: RPC_NAMES.KATANA, type: 'evm', swapChain: undefined, serialnumber: 13 },
  // { name: RPC_NAMES.VENOM, type: 'venom', swapChain: SWAP_CHAINS.VENOM, serialnumber: 14, displayName: "Venom (Old)" }
];
```

### Why this works immediately:
1. **Network Selector (`Header.vue`)**: Reads directly from `rpcList`. Commented chains disappear from the header dropdown.
2. **Swap Selector (`SelectNetwork.vue`)**: Filters `rpcList` by `swapChain`. Commented chains won't appear in swaps.
3. **Balance & History Loaders (`updatesChainResponsability.ts`, `swapHistory.js`)**: Iterate solely over `rpcList`. No RPC calls or balance queries will be made for disabled chains.
4. **Clean Builds**: Because TypeScript definitions and types are retained, commenting out an entry in `rpcList` causes **zero build or compile errors**.

---

## Customizing RPC Endpoints & Manifests

Each blockchain configuration is stored as a standalone JSON file in `src/api/manifests/<network>.json`. 

To use your own RPC nodes (e.g., Alchemy, Infura, QuickNode):
1. Open `src/api/manifests/<network>.json` (e.g. `ethereum.json`).
2. Replace `rpcUrl` with your private RPC endpoint.
3. Save the file; changes take effect immediately on next build or hot reload.
