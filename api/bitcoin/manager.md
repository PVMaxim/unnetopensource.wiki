[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/bitcoin/manager

# api/bitcoin/manager

## Classes

### BitcoinManager

Defined in: [src/api/bitcoin/manager.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L14)

#### Implements

- [`BlockchainManager`](../common.md#blockchainmanager)

#### Constructors

##### Constructor

> **new BitcoinManager**(`args`): [`BitcoinManager`](#bitcoinmanager)

Defined in: [src/api/bitcoin/manager.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L19)

###### Parameters

###### args

###### apiBaseUrl

`string`

###### nativeToken

\{ `name`: `string`; `symbol`: `string`; `ticker?`: `string`; \}

###### nativeToken.name

`string`

###### nativeToken.symbol

`string`

###### nativeToken.ticker?

`string`

###### network

`string`

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`BitcoinManager`](#bitcoinmanager)

#### Properties

##### nativeCoin

> `readonly` **nativeCoin**: [`Token`](../common.md#token)

Defined in: [src/api/bitcoin/manager.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L17)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`nativeCoin`](../common.md#nativecoin)

##### type

> `readonly` **type**: `"bitcoin"` = `"bitcoin"`

Defined in: [src/api/bitcoin/manager.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L16)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`type`](../common.md#type)

#### Methods

##### addToken()

> **addToken**(`_token`): `void`

Defined in: [src/api/bitcoin/manager.ts:63](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L63)

###### Parameters

###### \_token

[`Token`](../common.md#token)

###### Returns

`void`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`addToken`](../common.md#addtoken)

##### addTokenByMetadata()

> **addTokenByMetadata**(`_metadata`): `void`

Defined in: [src/api/bitcoin/manager.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L67)

###### Parameters

###### \_metadata

[`TokenMetadataInput`](../common.md#tokenmetadatainput)

###### Returns

`void`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`addTokenByMetadata`](../common.md#addtokenbymetadata)

##### findTokens()

> **findTokens**(`_text`): `Promise`\<[`Token`](../common.md#token)[]\>

Defined in: [src/api/bitcoin/manager.ts:79](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L79)

###### Parameters

###### \_text

`string`

###### Returns

`Promise`\<[`Token`](../common.md#token)[]\>

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`findTokens`](../common.md#findtokens)

##### getToken()

> **getToken**(`id`): `undefined` \| [`Token`](../common.md#token)

Defined in: [src/api/bitcoin/manager.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L71)

###### Parameters

###### id

`string`

###### Returns

`undefined` \| [`Token`](../common.md#token)

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getToken`](../common.md#gettoken)

##### getTokens()

> **getTokens**(): [`Token`](../common.md#token)[]

Defined in: [src/api/bitcoin/manager.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L75)

###### Returns

[`Token`](../common.md#token)[]

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getTokens`](../common.md#gettokens)

##### getTransactionStatus()

> **getTransactionStatus**(`_txHash`): `Promise`\<`number`\>

Defined in: [src/api/bitcoin/manager.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L83)

###### Parameters

###### \_txHash

`string`

###### Returns

`Promise`\<`number`\>

##### getWalletAddress()

> **getWalletAddress**(`keys`): `Promise`\<`string`\>

Defined in: [src/api/bitcoin/manager.ts:55](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L55)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`getWalletAddress`](../common.md#getwalletaddress)

##### isValidAddress()

> **isValidAddress**(`address`): `boolean`

Defined in: [src/api/bitcoin/manager.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/manager.ts#L59)

###### Parameters

###### address

`string`

###### Returns

`boolean`

###### Implementation of

[`BlockchainManager`](../common.md#blockchainmanager).[`isValidAddress`](../common.md#isvalidaddress)
