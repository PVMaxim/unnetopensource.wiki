[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmTypedDataParser

# api/walletConnect/evm/evmTypedDataParser

## Enumerations

### EvmTypedDataSignMethodVersion

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:4](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L4)

#### Enumeration Members

##### V1

> **V1**: `0`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L5)

##### V3

> **V3**: `1`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:6](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L6)

##### V4

> **V4**: `2`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L7)

## Interfaces

### EvmTypedDataParsed

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L10)

#### Properties

##### domainName

> **domainName**: `string`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L11)

##### message

> **message**: `Record`\<`string`, `any`\>

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L13)

##### primaryType

> **primaryType**: `string`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L12)

##### signMethodVersion

> **signMethodVersion**: [`EvmTypedDataSignMethodVersion`](#evmtypeddatasignmethodversion)

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L14)

## Type Aliases

### EvmTypedDataParsedDerefed

> **EvmTypedDataParsedDerefed** = `GetDerefed`\<[`EvmTypedDataParsedRef`](#evmtypeddataparsedref)\>

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:20](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L20)

***

### EvmTypedDataParsedRef

> **EvmTypedDataParsedRef** = `ReturnType`\<*typeof* `evmTypedDataParser.parse`\>

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L19)

## Variables

### evmTypedDataParser

> `const` **evmTypedDataParser**: `EvmTypedDataParser`

Defined in: [src/api/walletConnect/evm/evmTypedDataParser.ts:49](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmTypedDataParser.ts#L49)
