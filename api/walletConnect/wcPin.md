[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/walletConnect/wcPin

# api/walletConnect/wcPin

## Functions

### getSuccessfulSignPinByAddress()

> **getSuccessfulSignPinByAddress**(`address`, `blockchainManager`): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/walletConnect/wcPin.ts:17](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/wcPin.ts#L17)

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

Defined in: [src/api/walletConnect/wcPin.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/walletConnect/wcPin.ts#L10)

#### Parameters

##### pin

`string`

##### cardKeys

[`CardKeys`](../common.md#cardkeys)

#### Returns

`void`
