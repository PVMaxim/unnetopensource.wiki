[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/xrpl/token

# api/xrpl/token

## Classes

### XrplToken

Defined in: [src/api/xrpl/token.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L12)

#### Implements

- [`Token`](../common.md#token)

#### Constructors

##### Constructor

> **new XrplToken**(`args`): [`XrplToken`](#xrpltoken)

Defined in: [src/api/xrpl/token.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L26)

###### Parameters

###### args

###### address

`string`

###### core

[`XrplCore`](core.md#xrplcore)

###### isMandatory?

`boolean`

###### name?

`string`

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### symbol?

`string`

###### ticker

[`LazyValue`](../utils.md#lazyvalue)\<`undefined` \| `string`\>

###### Returns

[`XrplToken`](#xrpltoken)

#### Properties

##### id

> `readonly` **id**: `string`

Defined in: [src/api/xrpl/token.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L14)

###### Implementation of

[`Token`](../common.md#token).[`id`](../common.md#id)

##### isMandatory

> `readonly` **isMandatory**: `boolean`

Defined in: [src/api/xrpl/token.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L16)

###### Implementation of

[`Token`](../common.md#token).[`isMandatory`](../common.md#ismandatory)

##### isNative

> `readonly` **isNative**: `false` = `false`

Defined in: [src/api/xrpl/token.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L15)

###### Implementation of

[`Token`](../common.md#token).[`isNative`](../common.md#isnative)

#### Methods

##### getAddress()

> **getAddress**(): `string`

Defined in: [src/api/xrpl/token.ts:190](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L190)

###### Returns

`string`

###### Implementation of

[`Token`](../common.md#token).[`getAddress`](../common.md#getaddress)

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/xrpl/token.ts:98](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L98)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getAvailableBalance`](../common.md#getavailablebalance)

##### getBalance()

> **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/xrpl/token.ts:93](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L93)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getBalance`](../common.md#getbalance)

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/xrpl/token.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L89)

###### Returns

`Promise`\<`number`\>

###### Implementation of

[`Token`](../common.md#token).[`getDecimals`](../common.md#getdecimals)

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/xrpl/token.ts:116](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L116)

###### Returns

`Promise`\<`undefined` \| `string`\>

###### Implementation of

[`Token`](../common.md#token).[`getIconUrl`](../common.md#geticonurl)

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/xrpl/token.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L81)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getName`](../common.md#getname)

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

Defined in: [src/api/xrpl/token.ts:106](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L106)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

###### Implementation of

[`Token`](../common.md#token).[`getPrice`](../common.md#getprice)

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/xrpl/token.ts:85](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L85)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getSymbol`](../common.md#getsymbol)

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/xrpl/token.ts:152](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L152)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

###### Implementation of

[`Token`](../common.md#token).[`getTransactions`](../common.md#gettransactions)

##### getTrustLimit()

> **getTrustLimit**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/xrpl/token.ts:125](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L125)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### setPriceProvider()

> **setPriceProvider**(`priceProvider`): `void`

Defined in: [src/api/xrpl/token.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L102)

###### Parameters

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### Returns

`void`

##### setTrustLimit()

> **setTrustLimit**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/xrpl/token.ts:130](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L130)

###### Parameters

###### args

###### keys

[`CardKeys`](../common.md#cardkeys)

###### limit

`string` \| `number`

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

##### transfer()

> **transfer**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/xrpl/token.ts:166](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L166)

###### Parameters

###### args

###### amount

`string` \| `number`

###### keys?

[`CardKeys`](../common.md#cardkeys)

###### recipient

`string`

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

###### Implementation of

[`Token`](../common.md#token).[`transfer`](../common.md#transfer)

##### checkTokenOnChain()

> `static` **checkTokenOnChain**(`args`): `Promise`\<`boolean`\>

Defined in: [src/api/xrpl/token.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/token.ts#L48)

###### Parameters

###### args

###### address

`string`

###### core

[`XrplCore`](core.md#xrplcore)

###### Returns

`Promise`\<`boolean`\>
