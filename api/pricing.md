[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/pricing

# api/pricing

## Classes

### PriceProvider

Defined in: [src/api/pricing.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L41)

#### Constructors

##### Constructor

> **new PriceProvider**(`args`): [`PriceProvider`](#priceprovider)

Defined in: [src/api/pricing.ts:55](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L55)

###### Parameters

###### args

###### host

`string`

###### platform

`string`

###### Returns

[`PriceProvider`](#priceprovider)

#### Methods

##### \_getCoinList()

> **\_getCoinList**(): `Promise`\<`CoinSearchItem`[]\>

Defined in: [src/api/pricing.ts:152](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L152)

###### Returns

`Promise`\<`CoinSearchItem`[]\>

##### clone()

> **clone**(): [`PriceProvider`](#priceprovider)

Defined in: [src/api/pricing.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L68)

###### Returns

[`PriceProvider`](#priceprovider)

##### findTokens()

> **findTokens**(`text`): `Promise`\<`CoinSearchItem`[]\>

Defined in: [src/api/pricing.ts:137](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L137)

###### Parameters

###### text

`string`

###### Returns

`Promise`\<`CoinSearchItem`[]\>

##### getIconUrl()

> **getIconUrl**(`ticker`): `string`

Defined in: [src/api/pricing.ts:148](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L148)

###### Parameters

###### ticker

`string`

###### Returns

`string`

##### getPrice()

> **getPrice**(`ticker`): `Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

Defined in: [src/api/pricing.ts:108](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L108)

###### Parameters

###### ticker

`string`

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

##### getTickerByAddress()

> **getTickerByAddress**(`address`): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/pricing.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L82)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`undefined` \| `string`\>

##### getTokenPriceByAddress()

> **getTokenPriceByAddress**(`id`, `tokenAddress`): `Promise`\<`number`\>

Defined in: [src/api/pricing.ts:179](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L179)

###### Parameters

###### id

`string`

###### tokenAddress

`string`

###### Returns

`Promise`\<`number`\>

##### getTokenPriceByIds()

> **getTokenPriceByIds**(`id`): `Promise`\<`number`\>

Defined in: [src/api/pricing.ts:189](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L189)

###### Parameters

###### id

`string`

###### Returns

`Promise`\<`number`\>

##### registerToken()

> **registerToken**(`ticker`): `void`

Defined in: [src/api/pricing.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/pricing.ts#L75)

###### Parameters

###### ticker

`string`

###### Returns

`void`
