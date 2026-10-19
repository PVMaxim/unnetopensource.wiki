[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/evm/manager

# api/evm/manager

## Classes

### EvmManager

Defined in: [src/api/evm/manager.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L15)

#### Extends

- [`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase)

#### Implements

- [`BlockchainManager`](../common.md#blockchainmanager)

#### Constructors

##### Constructor

> **new EvmManager**(`args`): [`EvmManager`](#evmmanager)

Defined in: [src/api/evm/manager.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L24)

###### Parameters

###### args

###### chainId

`number`

###### multicallAddress?

`string`

###### nativeToken

\{ `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}

###### nativeToken.name

`string`

###### nativeToken.symbol

`string`

###### nativeToken.ticker?

`string`

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### rpcUrl

`string`

###### scannerApiUrl

`string` \| \{ `baseUrl`: `string`; `chain`: `string`; `type`: `"tatum"`; \}

###### tokenManifest?

`string` \| [`TokenMetadataInput`](../common.md#tokenmetadatainput)[]

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`EvmManager`](#evmmanager)

###### Overrides

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`constructor`](../manager-base.md#constructor)

#### Properties

##### \_lazyTokenManifest?

> `protected` `readonly` `optional` **\_lazyTokenManifest**: [`LazyValue`](../utils.md#lazyvalue)\<`ParsedTokenManifest`\>

Defined in: [src/api/manager-base.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L20)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_lazyTokenManifest`](../manager-base.md#_lazytokenmanifest)

##### \_priceProvider

> `protected` `readonly` **\_priceProvider**: [`PriceProvider`](../pricing.md#priceprovider)

Defined in: [src/api/manager-base.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L19)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_priceProvider`](../manager-base.md#_priceprovider)

##### \_tokens

> `protected` `readonly` **\_tokens**: `Map`\<`string`, [`Token`](../common.md#token)\>

Defined in: [src/api/manager-base.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L18)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_tokens`](../manager-base.md#_tokens)

##### nativeCoin

> `readonly` **nativeCoin**: [`Token`](../common.md#token)

Defined in: [src/api/evm/manager.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L19)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`nativeCoin`](../common.md#nativecoin)

##### provider

> `readonly` **provider**: `Provider`

Defined in: [src/api/evm/manager.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L18)

##### type

> `readonly` **type**: `"evm"` = `"evm"`

Defined in: [src/api/evm/manager.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L17)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`type`](../common.md#type)

#### Methods

##### \_checkTokenOnChain()

> `protected` **\_checkTokenOnChain**(`address`): `Promise`\<`boolean`\>

Defined in: [src/api/evm/manager.ts:99](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L99)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`boolean`\>

###### Overrides

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_checkTokenOnChain`](../manager-base.md#_checktokenonchain)

##### \_createToken()

> `protected` **\_createToken**(`metadata`): [`Token`](../common.md#token)

Defined in: [src/api/evm/manager.ts:88](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L88)

###### Parameters

###### metadata

[`TokenMetadataInput`](../common.md#tokenmetadatainput)

###### Returns

[`Token`](../common.md#token)

###### Overrides

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_createToken`](../manager-base.md#_createtoken)

##### \_getLazyTicker()

> `protected` **\_getLazyTicker**(`metadata`): [`LazyValue`](../utils.md#lazyvalue)\<`undefined` \| `string`\>

Defined in: [src/api/manager-base.ts:143](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L143)

###### Parameters

###### metadata

[`TokenMetadataInput`](../common.md#tokenmetadatainput)

###### Returns

[`LazyValue`](../utils.md#lazyvalue)\<`undefined` \| `string`\>

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_getLazyTicker`](../manager-base.md#_getlazyticker)

##### \_normalizeAddress()

> `protected` **\_normalizeAddress**(`address`): `string`

Defined in: [src/api/evm/manager.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L84)

###### Parameters

###### address

`string`

###### Returns

`string`

###### Overrides

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`_normalizeAddress`](../manager-base.md#_normalizeaddress)

##### addToken()

> **addToken**(`token`): `void`

Defined in: [src/api/manager-base.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L41)

###### Parameters

###### token

[`Token`](../common.md#token)

###### Returns

`void`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`addToken`](../common.md#addtoken)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`addToken`](../manager-base.md#addtoken)

##### addTokenByMetadata()

> **addTokenByMetadata**(`metadata`): `void`

Defined in: [src/api/manager-base.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L49)

###### Parameters

###### metadata

[`TokenMetadataInput`](../common.md#tokenmetadatainput)

###### Returns

`void`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`addTokenByMetadata`](../common.md#addtokenbymetadata)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`addTokenByMetadata`](../manager-base.md#addtokenbymetadata)

##### findTokens()

> **findTokens**(`text`): `Promise`\<[`Token`](../common.md#token)[]\>

Defined in: [src/api/manager-base.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L67)

###### Parameters

###### text

`string`

###### Returns

`Promise`\<[`Token`](../common.md#token)[]\>

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`findTokens`](../common.md#findtokens)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`findTokens`](../manager-base.md#findtokens)

##### getEstimatedCost()

> **getEstimatedCost**(`transaction`): `Promise`\<`any`\>

Defined in: [src/api/evm/manager.ts:111](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L111)

###### Parameters

###### transaction

`Transaction`

###### Returns

`Promise`\<`any`\>

##### getToken()

> **getToken**(`id`): `undefined` \| [`Token`](../common.md#token)

Defined in: [src/api/manager-base.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L59)

###### Parameters

###### id

`string`

###### Returns

`undefined` \| [`Token`](../common.md#token)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getToken`](../common.md#gettoken)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`getToken`](../manager-base.md#gettoken)

##### getTokens()

> **getTokens**(): [`Token`](../common.md#token)[]

Defined in: [src/api/manager-base.ts:63](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/manager-base.ts#L63)

###### Returns

[`Token`](../common.md#token)[]

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getTokens`](../common.md#gettokens)

###### Inherited from

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`getTokens`](../manager-base.md#gettokens)

##### getTransactionStatus()

> **getTransactionStatus**(`txHash`): `Promise`\<`number`\>

Defined in: [src/api/evm/manager.ts:106](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L106)

###### Parameters

###### txHash

`string`

###### Returns

`Promise`\<`number`\>

##### getWalletAddress()

> **getWalletAddress**(`keys`): `Promise`\<`string`\>

Defined in: [src/api/evm/manager.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L75)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getWalletAddress`](../common.md#getwalletaddress)

##### isValidAddress()

> **isValidAddress**(`address`): `boolean`

Defined in: [src/api/evm/manager.ts:80](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/manager.ts#L80)

###### Parameters

###### address

`string`

###### Returns

`boolean`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`isValidAddress`](../common.md#isvalidaddress)

###### Overrides

[`BlockchainManagerBase`](../manager-base.md#blockchainmanagerbase).[`isValidAddress`](../manager-base.md#isvalidaddress)
