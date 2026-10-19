[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/venom/tokens/WVenomVault

# api/venom/tokens/WVenomVault

## Classes

### WVenomVault

Defined in: [src/api/venom/tokens/WVenomVault.ts:143](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/tokens/WVenomVault.ts#L143)

#### Constructors

##### Constructor

> **new WVenomVault**(`args`): [`WVenomVault`](#wvenomvault)

Defined in: [src/api/venom/tokens/WVenomVault.ts:150](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/tokens/WVenomVault.ts#L150)

###### Parameters

###### args

###### chunkFactory

[`VenomRequestChunkFactory`](../request.md#venomrequestchunkfactory)

###### deployer

[`Deployer`](../deployer.md#deployer)

###### root

`Address`

###### rpc

`ProviderRpcClient`

###### Returns

[`WVenomVault`](#wvenomvault)

#### Methods

##### acceptNative()

> **acceptNative**(`args`): `Promise`\<[`Request`](../../common.md#request)\>

Defined in: [src/api/venom/tokens/WVenomVault.ts:162](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/tokens/WVenomVault.ts#L162)

###### Parameters

###### args

###### crossSwapPayload

`any`

###### keys?

[`CardKeys`](../../common.md#cardkeys)

###### value

`string`

###### Returns

`Promise`\<[`Request`](../../common.md#request)\>

##### swap()

> **swap**(`args`): `Promise`\<[`Request`](../../common.md#request)\>

Defined in: [src/api/venom/tokens/WVenomVault.ts:269](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/tokens/WVenomVault.ts#L269)

###### Parameters

###### args

###### crossSwapPayload

`any`

###### keys?

[`CardKeys`](../../common.md#cardkeys)

###### Returns

`Promise`\<[`Request`](../../common.md#request)\>

##### transfer()

> **transfer**(`args`): `Promise`\<[`Request`](../../common.md#request)\>

Defined in: [src/api/venom/tokens/WVenomVault.ts:217](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/venom/tokens/WVenomVault.ts#L217)

###### Parameters

###### args

###### amount

`string` \| `number`

###### keys?

[`CardKeys`](../../common.md#cardkeys)

###### payload?

`string`

###### recipient

`string`

###### Returns

`Promise`\<[`Request`](../../common.md#request)\>
