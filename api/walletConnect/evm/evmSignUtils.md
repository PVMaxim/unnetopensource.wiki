[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/walletConnect/evm/evmSignUtils

# api/walletConnect/evm/evmSignUtils

## Functions

### getTypedDataHashToSign()

> **getTypedDataHashToSign**\<`V`, `T`\>(`__namedParameters`): `string`

Defined in: [src/api/walletConnect/evm/evmSignUtils.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/evm/evmSignUtils.ts#L11)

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
