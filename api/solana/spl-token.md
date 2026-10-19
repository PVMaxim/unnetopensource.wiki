[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/spl-token

# api/solana/spl-token

## Classes

### SplToken

Defined in: [src/api/solana/spl-token.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L41)

#### Extends

- [`GenericTokenBase`](../token-base.md#generictokenbase)\<`SplTokenMetadata`\>

#### Implements

- [`Token`](../common.md#token)

#### Constructors

##### Constructor

> **new SplToken**(`args`): [`SplToken`](#spltoken)

Defined in: [src/api/solana/spl-token.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L48)

###### Parameters

###### args

###### address

`string`

###### core

[`SolanaCore`](core.md#solanacore)

###### decimals?

`number`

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

[`SplToken`](#spltoken)

###### Overrides

[`GenericTokenBase`](../token-base.md#generictokenbase).[`constructor`](../token-base.md#constructor)

#### Properties

##### \_decimalsOverride?

> `protected` `readonly` `optional` **\_decimalsOverride**: `number`

Defined in: [src/api/token-base.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L89)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_decimalsOverride`](../token-base.md#_decimalsoverride)

##### \_iconOverride?

> `protected` `readonly` `optional` **\_iconOverride**: `string`

Defined in: [src/api/token-base.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L90)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_iconOverride`](../token-base.md#_iconoverride)

##### \_lazyMetadata

> `protected` `readonly` **\_lazyMetadata**: [`LazyValue`](../utils.md#lazyvalue)\<`SplTokenMetadata`\>

Defined in: [src/api/token-base.ts:86](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L86)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_lazyMetadata`](../token-base.md#_lazymetadata)

##### \_lazyTicker

> `protected` `readonly` **\_lazyTicker**: [`LazyValue`](../utils.md#lazyvalue)\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:85](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L85)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_lazyTicker`](../token-base.md#_lazyticker)

##### \_nameOverride?

> `protected` `readonly` `optional` **\_nameOverride**: `string`

Defined in: [src/api/token-base.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L87)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_nameOverride`](../token-base.md#_nameoverride)

##### \_priceProvider

> `protected` **\_priceProvider**: [`PriceProvider`](../pricing.md#priceprovider)

Defined in: [src/api/token-base.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L84)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_priceProvider`](../token-base.md#_priceprovider)

##### \_symbolOverride?

> `protected` `readonly` `optional` **\_symbolOverride**: `string`

Defined in: [src/api/token-base.ts:88](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L88)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_symbolOverride`](../token-base.md#_symboloverride)

##### id

> `readonly` **id**: `string`

Defined in: [src/api/token-base.ts:80](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L80)

###### Implementation of

[`Token`](../common.md#token).[`id`](../common.md#id)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`id`](../token-base.md#id)

##### isMandatory

> `readonly` **isMandatory**: `boolean`

Defined in: [src/api/token-base.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L82)

###### Implementation of

[`Token`](../common.md#token).[`isMandatory`](../common.md#ismandatory)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`isMandatory`](../token-base.md#ismandatory)

##### isNative

> `readonly` **isNative**: `false` = `false`

Defined in: [src/api/token-base.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L81)

###### Implementation of

[`Token`](../common.md#token).[`isNative`](../common.md#isnative)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`isNative`](../token-base.md#isnative)

#### Methods

##### \_doGetMetadata()

> `protected` **\_doGetMetadata**(): `Promise`\<`SplTokenMetadata`\>

Defined in: [src/api/solana/spl-token.ts:254](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L254)

###### Returns

`Promise`\<`SplTokenMetadata`\>

###### Overrides

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_doGetMetadata`](../token-base.md#_dogetmetadata)

##### \_getMetadata()

> `protected` **\_getMetadata**(): `Promise`\<`SplTokenMetadata`\>

Defined in: [src/api/token-base.ts:184](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L184)

###### Returns

`Promise`\<`SplTokenMetadata`\>

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`_getMetadata`](../token-base.md#_getmetadata)

##### associatedAccountExists()

> **associatedAccountExists**(`args`): `Promise`\<`boolean`\>

Defined in: [src/api/solana/spl-token.ts:224](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L224)

###### Parameters

###### args

###### associatedAccount

`PublicKey`

###### owner

`PublicKey`

###### Returns

`Promise`\<`boolean`\>

##### getAddress()

> **getAddress**(): `string`

Defined in: [src/api/solana/spl-token.ts:263](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L263)

###### Returns

`string`

###### Implementation of

[`Token`](../common.md#token).[`getAddress`](../common.md#getaddress)

##### getAndVerifyDecimals()

> **getAndVerifyDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:168](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L168)

###### Returns

`Promise`\<`number`\>

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getAndVerifyDecimals`](../token-base.md#getandverifydecimals)

##### getAssociatedAccount()

> **getAssociatedAccount**(`owner`): `Promise`\<`PublicKey`\>

Defined in: [src/api/solana/spl-token.ts:203](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L203)

###### Parameters

###### owner

`PublicKey`

###### Returns

`Promise`\<`PublicKey`\>

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:160](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L160)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getAvailableBalance`](../common.md#getavailablebalance)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getAvailableBalance`](../token-base.md#getavailablebalance)

##### getBalance()

> **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/solana/spl-token.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L83)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getBalance`](../common.md#getbalance)

###### Overrides

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getBalance`](../token-base.md#getbalance)

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:129](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L129)

###### Returns

`Promise`\<`number`\>

###### Implementation of

[`Token`](../common.md#token).[`getDecimals`](../common.md#getdecimals)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getDecimals`](../token-base.md#getdecimals)

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:147](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L147)

###### Returns

`Promise`\<`undefined` \| `string`\>

###### Implementation of

[`Token`](../common.md#token).[`getIconUrl`](../common.md#geticonurl)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getIconUrl`](../token-base.md#geticonurl)

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:113](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L113)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getName`](../common.md#getname)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getName`](../token-base.md#getname)

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

Defined in: [src/api/token-base.ts:137](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L137)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](../common.md#tokenpriceinfo)\>

###### Implementation of

[`Token`](../common.md#token).[`getPrice`](../common.md#getprice)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getPrice`](../token-base.md#getprice)

##### getProgramId()

> **getProgramId**(): `Promise`\<`PublicKey`\>

Defined in: [src/api/solana/spl-token.ts:199](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L199)

###### Returns

`Promise`\<`PublicKey`\>

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:121](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L121)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Token`](../common.md#token).[`getSymbol`](../common.md#getsymbol)

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`getSymbol`](../token-base.md#getsymbol)

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/solana/spl-token.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L94)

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

##### setPriceProvider()

> **setPriceProvider**(`priceProvider`): `void`

Defined in: [src/api/token-base.ts:164](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/token-base.ts#L164)

###### Parameters

###### priceProvider

[`PriceProvider`](../pricing.md#priceprovider)

###### Returns

`void`

###### Inherited from

[`GenericTokenBase`](../token-base.md#generictokenbase).[`setPriceProvider`](../token-base.md#setpriceprovider)

##### swap()

> **swap**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/solana/spl-token.ts:176](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L176)

###### Parameters

###### args

###### keys

[`CardKeys`](../common.md#cardkeys)

###### to

`string`

###### tx

`TransactionInstruction`[]

###### value

`string`

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

###### Implementation of

[`Token`](../common.md#token).[`swap`](../common.md#swap)

##### transfer()

> **transfer**(`args`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/solana/spl-token.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L112)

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

Defined in: [src/api/solana/spl-token.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/spl-token.ts#L69)

###### Parameters

###### args

###### address

`string`

###### core

[`SolanaCore`](core.md#solanacore)

###### Returns

`Promise`\<`boolean`\>
