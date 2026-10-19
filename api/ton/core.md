[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/ton/core

# api/ton/core

## Classes

### UniTonCore

Defined in: [src/api/ton/core.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L16)

#### Constructors

##### Constructor

> **new UniTonCore**(`args`): [`UniTonCore`](#unitoncore)

Defined in: [src/api/ton/core.ts:23](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L23)

###### Parameters

###### args

###### client

`TonClient`

###### indexerApi

[`HttpClient`](../http-client.md#httpclient)

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`UniTonCore`](#unitoncore)

#### Properties

##### client

> `readonly` **client**: `TonClient`

Defined in: [src/api/ton/core.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L18)

##### indexerApi

> `readonly` **indexerApi**: [`HttpClient`](../http-client.md#httpclient)

Defined in: [src/api/ton/core.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L19)

#### Methods

##### createRequest()

> **createRequest**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/ton/core.ts:52](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L52)

###### Parameters

###### args

###### keys?

[`CardKeys`](../common.md#cardkeys)

###### messages

`MessageRelaxed`[]

###### sendMode?

`null` \| `SendMode`

###### timeout?

`null` \| `number`

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

##### formatTxUrl()

> **formatTxUrl**(`hash`): `string`

Defined in: [src/api/ton/core.ts:41](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L41)

###### Parameters

###### hash

`string`

###### Returns

`string`

##### getWalletAddress()

> **getWalletAddress**(`keys`): `Address`

Defined in: [src/api/ton/core.ts:46](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L46)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`Address`

##### formatTxHash()

> `static` **formatTxHash**(`hash`): `string`

Defined in: [src/api/ton/core.ts:33](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L33)

###### Parameters

###### hash

`Buffer`

###### Returns

`string`

##### getPublicKey()

> `static` **getPublicKey**(`keys`): `string`

Defined in: [src/api/ton/core.ts:37](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L37)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`string`

## Functions

### base64ToSafe()

> **base64ToSafe**(`src`): `string`

Defined in: [src/api/ton/core.ts:262](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/ton/core.ts#L262)

#### Parameters

##### src

`string`

#### Returns

`string`
