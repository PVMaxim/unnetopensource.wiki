# Blockchain Manifest Files

Manifest files are declarative JSON configurations located in `src/api/manifests/` that define RPC endpoints, chain IDs, native token specifications, and token lists for each supported network.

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
└── xrpl.json
```

---

## Schema and Key Fields

```json
{
  "name": "Ethereum",
  "chain": "eth_mainnet",
  "type": "evm",
  "version": 1,
  "chainId": 1,
  "rpcUrl": "https://your-eth-rpc.com",
  "scannerApiUrl": "https://api.etherscan.io",
  "multicallAddress": "0x5BA1e12693Dc8F9c48aAD8770482f4739bEeD696",
  "nativeToken": {
    "name": "Ethereum",
    "symbol": "ETH",
    "decimals": 18
  },
  "tokens": [
    {
      "name": "Tether USD",
      "symbol": "USDT",
      "decimals": 6,
      "address": "0xdac17f958d2ee523a2206206994597c13d831ec7"
    }
  ]
}
```

### Field Descriptions

| Field | Description |
| :--- | :--- |
| `name` | Human-readable network name shown in the wallet. |
| `type` | Determines which `BlockchainManager` handles this chain: `evm`, `bitcoin`, `solana`, `ton`, `tron`, `xrpl`, `venom`. |
| `chainId` | Network ID for EVM chains (e.g., 1 for Ethereum, 56 for BSC, 137 for Polygon). |
| `rpcUrl` | Primary JSON-RPC endpoint for sending transactions and reading state. |
| `scannerApiUrl` | Block explorer API for transaction history. |
| `multicallAddress` | Address of Multicall contract on EVM chains to batch balance requests. |
| `nativeToken` | Defines symbol, name, and decimal places of the native coin. |
| `tokens` | Pre-configured list of popular tokens to show in the balance list. |

---

## Changing RPC Endpoints

To point any blockchain to your own RPC provider (such as Alchemy, Infura, or a self-hosted node):
1. Open the corresponding file in `src/api/manifests/` (e.g. `solana.json` or `ethereum.json`).
2. Update the `rpcUrl` field to your node URL.
3. If using an explorer API key (Etherscan, Solscan), update `scannerApiUrl`.
