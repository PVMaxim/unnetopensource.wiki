[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcPin

# api/walletConnect/wcPin

## Functions

### getSuccessfulSignPinByAddress()

> **getSuccessfulSignPinByAddress**(`address`, `blockchainManager`): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/walletConnect/wcPin.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcPin.ts#L17)

#### Parameters

##### address

`string`

##### blockchainManager

[`BlockchainManager`](../common.md#blockchainmanager)

#### Returns

`Promise`\<`undefined` \| `string`\>

***

### storeSuccessfulSignPin()

> **storeSuccessfulSignPin**(`pin`, `cardKeys`): `void`

Defined in: [src/api/walletConnect/wcPin.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/walletConnect/wcPin.ts#L10)

#### Parameters

##### pin

`string`

##### cardKeys

[`CardKeys`](../common.md#cardkeys)

#### Returns

`void`
