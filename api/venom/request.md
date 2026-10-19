[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/venom/request

# api/venom/request

## Classes

### VenomRequestChunkFactory

Defined in: [src/api/venom/request.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/request.ts#L5)

#### Constructors

##### Constructor

> **new VenomRequestChunkFactory**(`sidReader`): [`VenomRequestChunkFactory`](#venomrequestchunkfactory)

Defined in: [src/api/venom/request.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/request.ts#L7)

###### Parameters

###### sidReader

() => `Promise`\<`undefined` \| `number`\>

###### Returns

[`VenomRequestChunkFactory`](#venomrequestchunkfactory)

#### Properties

##### sidReader()

> `readonly` **sidReader**: () => `Promise`\<`undefined` \| `number`\>

Defined in: [src/api/venom/request.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/request.ts#L7)

###### Returns

`Promise`\<`undefined` \| `number`\>

#### Methods

##### create()

> **create**(`args`): `Promise`\<[`Ed25519RequestChunk`](../request-chunks.md#ed25519requestchunk)\>

Defined in: [src/api/venom/request.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/request.ts#L10)

###### Parameters

###### args

###### expectedPublicKey?

`string`

###### hash

`string`

###### Returns

`Promise`\<[`Ed25519RequestChunk`](../request-chunks.md#ed25519requestchunk)\>
