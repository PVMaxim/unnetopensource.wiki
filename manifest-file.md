# Blockchain Manifest Files

Manifest files are declarative JSON configurations located in `src/api/manifests/` that define RPC endpoints, chain IDs, native token specifications, price providers, and token lists for each supported network.

---

## Manifest Directory Structure

```text
src/api/manifests/
├── arbitrum.json
├── avalanche.json
├── base.json
├── binance.json
├── bitcoin.json
├── coti.json
├── ethereum.json
├── katana.json
├── polygon.json
├── solana.json
├── ton.json
├── tron.json
├── venom.json
├── xrpl.json
└── swap-tokens.json
```

---

## Schema and Key Fields

Manifests are parsed and validated using Zod schemas defined in `src/api/manifests.ts` (`ManifestSchema`):

```json
{
  "version": 1,
  "name": "Ethereum",
  "type": "evm",
  "chainId": 1,
  "rpcUrl": "https://evm.worker.united.network",
  "scannerApiUrl": "https://etherscan.worker.united.network",
  "multicallAddress": "0xcA11bde05977b3631167028862bE2a173976CA11",
  "priceProvider": {
    "type": "coingecko",
    "blockchain": "ethereum",
    "url": "https://coingecko.worker.united.network"
  },
  "nativeToken": {
    "name": "ETH",
    "symbol": "ETH",
    "ticker": "ethereum"
  },
  "tokens": {
    "mandatory": [
      {
        "address": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
        "name": "USD Coin",
        "symbol": "USDC",
        "decimals": 6,
        "ticker": "usd-coin"
      }
    ],
    "all": "/manifests/ethereum-tokens.json"
  },
  "blockExplorer": {
    "transaction": "https://etherscan.io/tx/{id}"
  }
}
```

### Field Descriptions

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | Network name matching an entry in `RPC_NAMES` (e.g., `Ethereum`, `Solana`, `Tron`, `Xrp`). |
| `type` | `string` | Determines which `BlockchainManager` handles this network: `evm`, `bitcoin`, `solana`, `ton`, `tron`, `xrpl`, `venom`, `coti`, `katana`. |
| `chainId` | `number` (optional) | Numeric network chain ID for EVM chains (e.g., 1 for Ethereum, 56 for BSC, 137 for Polygon). |
| `rpcUrl` | `string` | Primary JSON-RPC endpoint for sending transactions and reading on-chain state. |
| `scannerApiUrl` | `string` (optional) | Block explorer API for transaction history and logs. |
| `multicallAddress` | `string` (optional) | Multicall contract address for batching EVM RPC requests. |
| `priceProvider` | `object` | Specifies the tariff/price backend configuration (`coingecko`). |
| `nativeToken` | `object` | Defines name, symbol, and price ticker for the native coin. |
| `tokens.mandatory` | `array` | Fixed list of default tokens loaded synchronously into the manager. |
| `tokens.all` | `string` (optional) | Full token catalog endpoint. Supports relative paths starting with `/` (e.g., `/manifests/ethereum-tokens.json`) or valid absolute HTTP(S) URLs. |
| `blockExplorer` | `object` | URL templates for transaction inspection in external explorers. |

---

## Token Catalog (`tokens.all`) Validation

The `tokens.all` field is validated by `src/api/manifests.ts` using:

```typescript
z.union([
  z.string().url(),
  z.string().regex(/^\//),
])
```

Using relative paths (e.g., `"/manifests/ethereum-tokens.json"`) allows token metadata to be served directly by the static web host without cross-origin dependencies.

---

## Changing RPC Endpoints

To point any blockchain to a custom RPC node:
1. Open the corresponding file in `src/api/manifests/` (e.g. `solana.json` or `ethereum.json`).
2. Update the `rpcUrl` field to your node URL.
3. If using a dedicated scanner endpoint, update `scannerApiUrl`.
4. Rebuild the application (`npm run build`).
