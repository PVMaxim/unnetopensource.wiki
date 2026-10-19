[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmTransactionPredictor

# api/walletConnect/evm/evmTransactionPredictor

## Interfaces

### EvmTokenBalanceChange

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L13)

#### Properties

##### amount

> **amount**: [`EvmAmountRef`](evmAmount.md#evmamountref)

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L16)

##### isNative

> **isNative**: `boolean`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L14)

##### isPositive

> **isPositive**: `boolean`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L15)

##### tokenActor

> **tokenActor**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L17)

***

### EvmTransactionPrediction

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L20)

#### Properties

##### tokenBalanceChanges

> **tokenBalanceChanges**: `Ref`\<[`EvmTokenBalanceChange`](#evmtokenbalancechange)[]\>

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L21)

## Type Aliases

### EvmTransactionPredictionRef

> **EvmTransactionPredictionRef** = `ReturnType`\<*typeof* `evmTransactionPredictor.predict`\>

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L24)

## Variables

### evmTransactionPredictor

> `const` **evmTransactionPredictor**: `EvmTransactionPredictor`

Defined in: [src/api/walletConnect/evm/evmTransactionPredictor.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmTransactionPredictor.ts#L112)
