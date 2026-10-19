[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmTransactionExplainer

# api/walletConnect/evm/evmTransactionExplainer

## Enumerations

### EvmTransactionExplanationType

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:17](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L17)

#### Enumeration Members

##### EvmTokenApprove

> **EvmTokenApprove**: `"EVM_TOKEN_APPROVE"`

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L19)

##### EvmTokenApproveNone

> **EvmTokenApproveNone**: `"EVM_TOKEN_APPROVE_NONE"`

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L18)

## Interfaces

### EvmTokenApproveExplanation

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:28](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L28)

#### Properties

##### limit

> **limit**: [`EvmAmount`](evmAmount.md#evmamount)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:32](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L32)

##### spender

> **spender**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:31](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L31)

##### token

> **token**: [`EvmTokenRecognized`](evmTokenRecognizer.md#evmtokenrecognized)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:30](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L30)

##### type

> **type**: [`EvmTokenApprove`](#evmtokenapprove)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:29](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L29)

***

### EvmTokenApproveNoneExplanation

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:22](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L22)

#### Properties

##### spender

> **spender**: [`EvmActorRecognizedRef`](evmActorRecognizer.md#evmactorrecognizedref)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:25](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L25)

##### token

> **token**: [`EvmTokenRecognized`](evmTokenRecognizer.md#evmtokenrecognized)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:24](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L24)

##### type

> **type**: [`EvmTokenApproveNone`](#evmtokenapprovenone)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:23](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L23)

## Type Aliases

### EvmMethodRecognizedRef

> **EvmMethodRecognizedRef** = `ReturnType`\<*typeof* `evmTransactionExplaner.explain`\>

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:39](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L39)

***

### EvmTransactionExplanation

> **EvmTransactionExplanation** = [`EvmTokenApproveNoneExplanation`](#evmtokenapprovenoneexplanation) \| [`EvmTokenApproveExplanation`](#evmtokenapproveexplanation)

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:35](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L35)

## Variables

### EVM\_TOKEN\_APPROVE

> `const` **EVM\_TOKEN\_APPROVE**: `"EVM_TOKEN_APPROVE"` = `'EVM_TOKEN_APPROVE'`

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L15)

***

### EVM\_TOKEN\_APPROVE\_NONE

> `const` **EVM\_TOKEN\_APPROVE\_NONE**: `"EVM_TOKEN_APPROVE_NONE"` = `'EVM_TOKEN_APPROVE_NONE'`

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L14)

***

### evmTransactionExplaner

> `const` **evmTransactionExplaner**: `EvmTransactionExplainer`

Defined in: [src/api/walletConnect/evm/evmTransactionExplainer.ts:122](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTransactionExplainer.ts#L122)
