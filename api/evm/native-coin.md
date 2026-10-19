[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/evm/native-coin

# api/evm/native-coin

## Classes

### EvmNativeCoin

Defined in: [src/api/evm/native-coin.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L17)

#### Extends

- [`NativeTokenBase`](../token-base.md#nativetokenbase)

#### Implements

- [`Token`](../common.md#token)

#### Constructors

##### Constructor

> **new EvmNativeCoin**(`args`): [`EvmNativeCoin`](#evmnativecoin)

Defined in: [src/api/evm/native-coin.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L23)

###### Parameters

###### args

###### balanceReader

[`BalanceReader`](balance-reader.md#balancereader)

###### history

[`HistoryProvider`](../common.md#historyprovider)

###### name

`string`

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### provider

`Provider`

###### symbol

`string`

###### ticker?

`string`

###### Returns

[`EvmNativeCoin`](#evmnativecoin)

###### Overrides

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`constructor`](../token-base.md#constructor-1)

#### Properties

##### \_decimals

> `protected` `readonly` **\_decimals**: `number`

Defined in: [src/api/token-base.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L24)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_decimals`](../token-base.md#_decimals)

##### \_icon?

> `protected` `readonly` `optional` **\_icon**: `string`

Defined in: [src/api/token-base.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L27)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_icon`](../token-base.md#_icon)

##### \_name

> `protected` `readonly` **\_name**: `string`

Defined in: [src/api/token-base.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L22)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_name`](../token-base.md#_name)

##### \_priceProvider

> `protected` `readonly` **\_priceProvider**: [`PriceProvider`](../pricing.md#priceprovider)

Defined in: [src/api/token-base.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L25)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_priceProvider`](../token-base.md#_priceprovider-1)

##### \_symbol

> `protected` `readonly` **\_symbol**: `string`

Defined in: [src/api/token-base.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L23)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_symbol`](../token-base.md#_symbol)

##### \_ticker?

> `protected` `readonly` `optional` **\_ticker**: `string`

Defined in: [src/api/token-base.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L26)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`_ticker`](../token-base.md#_ticker)

##### id

> `readonly` **id**: `"_"` = `"_"`

Defined in: [src/api/token-base.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L18)

###### Implementation of

[`Token`](../common.md#token).[`id`](../common.md#id)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`id`](../token-base.md#id-1)

##### isMandatory

> `readonly` **isMandatory**: `true` = `true`

Defined in: [src/api/token-base.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L20)

###### Implementation of

[`Token`](../common.md#token).[`isMandatory`](../common.md#ismandatory)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`isMandatory`](../token-base.md#ismandatory-1)

##### isNative

> `readonly` **isNative**: `true` = `true`

Defined in: [src/api/token-base.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L19)

###### Implementation of

[`Token`](../common.md#token).[`isNative`](../common.md#isnative)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`isNative`](../token-base.md#isnative-1)

#### Methods

##### getAddress()

> **getAddress**(): `string`

Defined in: [src/api/evm/native-coin.ts:117](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L117)

###### Returns

`string`

###### Implementation of

[`Token`](../common.md#token).[`getAddress`](../common.md#getaddress)

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L69)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getAvailableBalance`](../common.md#getavailablebalance)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getAvailableBalance`](../token-base.md#getavailablebalance-2)

##### getBalance()

> **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/evm/native-coin.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L44)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getBalance`](../common.md#getbalance)

###### Overrides

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getBalance`](../token-base.md#getbalance-2)

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:53](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L53)

###### Returns

`Promise`\<`number`\>

###### Implementation of

[`Token`](../common.md#token).[`getDecimals`](../common.md#getdecimals)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getDecimals`](../token-base.md#getdecimals-2)

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L65)

###### Returns

`Promise`\<`undefined` \| `string`\>

###### Implementation of

[`Token`](../common.md#token).[`getIconUrl`](../common.md#geticonurl)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getIconUrl`](../token-base.md#geticonurl-2)

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L45)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getName`](../common.md#getname)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getName`](../token-base.md#getname-2)

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

Defined in: [src/api/token-base.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L57)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

###### Implementation of

[`Token`](../common.md#token).[`getPrice`](../common.md#getprice)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getPrice`](../token-base.md#getprice-2)

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L49)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getSymbol`](../common.md#getsymbol)

###### Inherited from

[`NativeTokenBase`](../token-base.md#nativetokenbase).[`getSymbol`](../token-base.md#getsymbol-2)

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/evm/native-coin.ts:53](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L53)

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

##### swap()

> **swap**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/evm/native-coin.ts:96](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L96)

###### Parameters

###### args

###### data

`string`

###### keys

[`CardKeys`](../common.md#cardkeys)

###### to

`string`

###### value

`string`

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

###### Implementation of

[`Token`](../common.md#token).[`swap`](../common.md#swap)

##### transfer()

> **transfer**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/evm/native-coin.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/native-coin.ts#L74)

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
