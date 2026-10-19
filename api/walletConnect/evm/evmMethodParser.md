[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmMethodParser

# api/walletConnect/evm/evmMethodParser

## Interfaces

### EvmMethodParsed

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L12)

#### Properties

##### name

> **name**: `string`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L14)

##### params?

> `optional` **params**: [`EvmMethodParam`](#evmmethodparam)[]

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L15)

##### signature

> **signature**: `string`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L13)

## Type Aliases

### EvmMethodParam

> **EvmMethodParam** = `object`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L5)

#### Properties

##### children?

> `optional` **children**: [`EvmMethodParam`](#evmmethodparam)[]

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L9)

##### name?

> `optional` **name**: `string`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:6](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L6)

##### type

> **type**: `string`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L7)

##### value

> **value**: `any`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:8](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L8)

***

### EvmMethodParsedRef

> **EvmMethodParsedRef** = `ReturnType`\<*typeof* `evmMethodParser.parse`\> \| `ReturnType`\<*typeof* `evmMethodParser.notParsed`\>

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L18)

## Variables

### evmMethodParser

> `const` **evmMethodParser**: `EvmMethodParser`

Defined in: [src/api/walletConnect/evm/evmMethodParser.ts:221](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmMethodParser.ts#L221)
