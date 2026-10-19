[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/manager-base

# api/manager-base

## Classes

### `abstract` BlockchainManagerBase

Defined in: [src/api/manager-base.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L16)

#### Extended by

- [`EvmManager`](evm/manager.md#evmmanager)
- [`SolanaManager`](solana/manager.md#solanamanager)
- [`TonManager`](ton/manager.md#tonmanager)
- [`TronManager`](tron/manager.md#tronmanager)
- [`VenomWalletManager`](venom/manager.md#venomwalletmanager)
- [`XrplManager`](xrpl/manager.md#xrplmanager)

#### Constructors

##### Constructor

> `protected` **new BlockchainManagerBase**(`args`): [`BlockchainManagerBase`](#blockchainmanagerbase)

Defined in: [src/api/manager-base.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L22)

###### Parameters

###### args

###### priceProvider

[`PriceProvider`](pricing.md#priceprovider)

###### tokenManifest?

`string` \| [`TokenMetadataInput`](common.md#tokenmetadatainput)[]

###### Returns

[`BlockchainManagerBase`](#blockchainmanagerbase)

#### Properties

##### \_lazyTokenManifest?

> `protected` `readonly` `optional` **\_lazyTokenManifest**: [`LazyValue`](utils.md#lazyvalue)\<`ParsedTokenManifest`\>

Defined in: [src/api/manager-base.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L20)

##### \_priceProvider

> `protected` `readonly` **\_priceProvider**: [`PriceProvider`](pricing.md#priceprovider)

Defined in: [src/api/manager-base.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L19)

##### \_tokens

> `protected` `readonly` **\_tokens**: `Map`\<`string`, [`Token`](common.md#token)\>

Defined in: [src/api/manager-base.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L18)

#### Methods

##### \_checkTokenOnChain()

> `abstract` `protected` **\_checkTokenOnChain**(`address`): `Promise`\<`boolean`\>

Defined in: [src/api/manager-base.ts:197](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L197)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`boolean`\>

##### \_createToken()

> `abstract` `protected` **\_createToken**(`metadata`): [`Token`](common.md#token)

Defined in: [src/api/manager-base.ts:196](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L196)

###### Parameters

###### metadata

[`TokenMetadataInput`](common.md#tokenmetadatainput)

###### Returns

[`Token`](common.md#token)

##### \_getLazyTicker()

> `protected` **\_getLazyTicker**(`metadata`): [`LazyValue`](utils.md#lazyvalue)\<`undefined` \| `string`\>

Defined in: [src/api/manager-base.ts:143](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L143)

###### Parameters

###### metadata

[`TokenMetadataInput`](common.md#tokenmetadatainput)

###### Returns

[`LazyValue`](utils.md#lazyvalue)\<`undefined` \| `string`\>

##### \_normalizeAddress()

> `abstract` `protected` **\_normalizeAddress**(`address`): `string`

Defined in: [src/api/manager-base.ts:195](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L195)

###### Parameters

###### address

`string`

###### Returns

`string`

##### addToken()

> **addToken**(`token`): `void`

Defined in: [src/api/manager-base.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L41)

###### Parameters

###### token

[`Token`](common.md#token)

###### Returns

`void`

##### addTokenByMetadata()

> **addTokenByMetadata**(`metadata`): `void`

Defined in: [src/api/manager-base.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L49)

###### Parameters

###### metadata

[`TokenMetadataInput`](common.md#tokenmetadatainput)

###### Returns

`void`

##### findTokens()

> **findTokens**(`text`): `Promise`\<[`Token`](common.md#token)[]\>

Defined in: [src/api/manager-base.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L67)

###### Parameters

###### text

`string`

###### Returns

`Promise`\<[`Token`](common.md#token)[]\>

##### getToken()

> **getToken**(`id`): `undefined` \| [`Token`](common.md#token)

Defined in: [src/api/manager-base.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L59)

###### Parameters

###### id

`string`

###### Returns

`undefined` \| [`Token`](common.md#token)

##### getTokens()

> **getTokens**(): [`Token`](common.md#token)[]

Defined in: [src/api/manager-base.ts:63](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L63)

###### Returns

[`Token`](common.md#token)[]

##### isValidAddress()

> `abstract` **isValidAddress**(`address`): `boolean`

Defined in: [src/api/manager-base.ts:194](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L194)

###### Parameters

###### address

`string`

###### Returns

`boolean`
