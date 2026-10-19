[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmSignUtils

# api/walletConnect/evm/evmSignUtils

## Functions

### getTypedDataHashToSign()

> **getTypedDataHashToSign**\<`V`, `T`\>(`__namedParameters`): `string`

Defined in: [src/api/walletConnect/evm/evmSignUtils.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/evm/evmSignUtils.ts#L11)

#### Type Parameters

##### V

`V` *extends* `SignTypedDataVersion`

##### T

`T` *extends* `MessageTypes`

#### Parameters

##### \_\_namedParameters

###### data

`V` *extends* `"V1"` ? `TypedDataV1` : `TypedMessage`\<`T`\>

###### version

`V`

#### Returns

`string`
