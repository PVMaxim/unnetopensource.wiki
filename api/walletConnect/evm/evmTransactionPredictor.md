[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmTransactionPredictor

# api/walletConnect/evm/evmTransactionPredictor

## Interfaces

### EvmTokenBalanceChange

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L13)

#### Properties

##### amount

> **amount**: [`EvmAmountRef`](evmAmount.md#evmamountref)

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L16)

##### isNative

> **isNative**: `boolean`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L14)

##### isPositive

> **isPositive**: `boolean`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L15)

##### tokenActor

> **tokenActor**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:17](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L17)

***

### EvmTransactionPrediction

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:20](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L20)

#### Properties

##### tokenBalanceChanges

> **tokenBalanceChanges**: `Ref`\<[`EvmTokenBalanceChange`](#evmtokenbalancechange)[]\>

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:21](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L21)

## Type Aliases

### EvmTransactionPredictionRef

> **EvmTransactionPredictionRef** = `ReturnType`\<*typeof* `evmTransactionPredictor.predict`\>

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:24](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L24)

## Variables

### evmTransactionPredictor

> `const` **evmTransactionPredictor**: `EvmTransactionPredictor`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:112](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionPredictor.ts#L112)
