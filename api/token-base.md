[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/token-base

# api/token-base

## Classes

### `abstract` GenericTokenBase

Defined in: [src/api/token-base.ts:78](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L78)

#### Extended by

- [`EvmErc20Token`](evm/erc20-token.md#evmerc20token)
- [`SplToken`](solana/spl-token.md#spltoken)
- [`Jetton`](ton/jetton.md#jetton)
- [`Trc20Token`](tron/trc20-token.md#trc20token)
- [`Tip3Token`](venom/tokens/tip3.md#tip3token)

#### Type Parameters

##### MetadataType

`MetadataType` *extends* [`BasicTokenMetadata`](#basictokenmetadata) = [`BasicTokenMetadata`](#basictokenmetadata)

#### Constructors

##### Constructor

> `protected` **new GenericTokenBase**\<`MetadataType`\>(`args`): [`GenericTokenBase`](#generictokenbase)\<`MetadataType`\>

Defined in: [src/api/token-base.ts:92](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L92)

###### Parameters

###### args

###### decimals?

`number`

###### icon?

`string`

###### id

`string`

###### isMandatory?

`boolean`

###### name?

`string`

###### priceProvider

[`PriceProvider`](pricing.md#priceprovider)

###### symbol?

`string`

###### ticker

[`LazyValue`](utils.md#lazyvalue)\<`undefined` \| `string`\>

###### Returns

[`GenericTokenBase`](#generictokenbase)\<`MetadataType`\>

#### Properties

##### \_decimalsOverride?

> `protected` `readonly` `optional` **\_decimalsOverride**: `number`

Defined in: [src/api/token-base.ts:89](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L89)

##### \_iconOverride?

> `protected` `readonly` `optional` **\_iconOverride**: `string`

Defined in: [src/api/token-base.ts:90](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L90)

##### \_lazyMetadata

> `protected` `readonly` **\_lazyMetadata**: [`LazyValue`](utils.md#lazyvalue)\<`MetadataType`\>

Defined in: [src/api/token-base.ts:86](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L86)

##### \_lazyTicker

> `protected` `readonly` **\_lazyTicker**: [`LazyValue`](utils.md#lazyvalue)\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:85](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L85)

##### \_nameOverride?

> `protected` `readonly` `optional` **\_nameOverride**: `string`

Defined in: [src/api/token-base.ts:87](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L87)

##### \_priceProvider

> `protected` **\_priceProvider**: [`PriceProvider`](pricing.md#priceprovider)

Defined in: [src/api/token-base.ts:84](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L84)

##### \_symbolOverride?

> `protected` `readonly` `optional` **\_symbolOverride**: `string`

Defined in: [src/api/token-base.ts:88](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L88)

##### id

> `readonly` **id**: `string`

Defined in: [src/api/token-base.ts:80](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L80)

##### isMandatory

> `readonly` **isMandatory**: `boolean`

Defined in: [src/api/token-base.ts:82](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L82)

##### isNative

> `readonly` **isNative**: `false` = `false`

Defined in: [src/api/token-base.ts:81](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L81)

#### Methods

##### \_doGetMetadata()

> `abstract` `protected` **\_doGetMetadata**(): `Promise`\<`MetadataType`\>

Defined in: [src/api/token-base.ts:190](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L190)

###### Returns

`Promise`\<`MetadataType`\>

##### \_getMetadata()

> `protected` **\_getMetadata**(): `Promise`\<`MetadataType`\>

Defined in: [src/api/token-base.ts:184](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L184)

###### Returns

`Promise`\<`MetadataType`\>

##### getAndVerifyDecimals()

> **getAndVerifyDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:168](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L168)

###### Returns

`Promise`\<`number`\>

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:160](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L160)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getBalance()

> `abstract` **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:188](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L188)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:129](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L129)

###### Returns

`Promise`\<`number`\>

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:147](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L147)

###### Returns

`Promise`\<`undefined` \| `string`\>

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:113](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L113)

###### Returns

`Promise`\<`string`\>

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

Defined in: [src/api/token-base.ts:137](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L137)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:121](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L121)

###### Returns

`Promise`\<`string`\>

##### setPriceProvider()

> **setPriceProvider**(`priceProvider`): `void`

Defined in: [src/api/token-base.ts:164](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L164)

###### Parameters

###### priceProvider

[`PriceProvider`](pricing.md#priceprovider)

###### Returns

`void`

***

### `abstract` NativeTokenBase

Defined in: [src/api/token-base.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L16)

#### Extended by

- [`BitcoinNativeCoin`](bitcoin/native-coin.md#bitcoinnativecoin)
- [`EvmNativeCoin`](evm/native-coin.md#evmnativecoin)
- [`SolanaNativeCoin`](solana/native-coin.md#solananativecoin)
- [`TonNativeCoin`](ton/native-coin.md#tonnativecoin)
- [`TronNativeCoin`](tron/native-coin.md#tronnativecoin)
- [`NativeToken`](venom/tokens/native.md#nativetoken)
- [`XrplNativeCoin`](xrpl/native-coin.md#xrplnativecoin)

#### Constructors

##### Constructor

> `protected` **new NativeTokenBase**(`args`): [`NativeTokenBase`](#nativetokenbase)

Defined in: [src/api/token-base.ts:29](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L29)

###### Parameters

###### args

###### decimals

`number`

###### icon?

`string`

###### name

`string`

###### priceProvider

[`PriceProvider`](pricing.md#priceprovider)

###### symbol

`string`

###### ticker?

`string`

###### Returns

[`NativeTokenBase`](#nativetokenbase)

#### Properties

##### \_decimals

> `protected` `readonly` **\_decimals**: `number`

Defined in: [src/api/token-base.ts:24](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L24)

##### \_icon?

> `protected` `readonly` `optional` **\_icon**: `string`

Defined in: [src/api/token-base.ts:27](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L27)

##### \_name

> `protected` `readonly` **\_name**: `string`

Defined in: [src/api/token-base.ts:22](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L22)

##### \_priceProvider

> `protected` `readonly` **\_priceProvider**: [`PriceProvider`](pricing.md#priceprovider)

Defined in: [src/api/token-base.ts:25](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L25)

##### \_symbol

> `protected` `readonly` **\_symbol**: `string`

Defined in: [src/api/token-base.ts:23](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L23)

##### \_ticker?

> `protected` `readonly` `optional` **\_ticker**: `string`

Defined in: [src/api/token-base.ts:26](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L26)

##### id

> `readonly` **id**: `"_"` = `"_"`

Defined in: [src/api/token-base.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L18)

##### isMandatory

> `readonly` **isMandatory**: `true` = `true`

Defined in: [src/api/token-base.ts:20](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L20)

##### isNative

> `readonly` **isNative**: `true` = `true`

Defined in: [src/api/token-base.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L19)

#### Methods

##### getAvailableBalance()

> **getAvailableBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:69](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L69)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getBalance()

> `abstract` **getBalance**(`owner`): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:73](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L73)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<`string`\>

##### getDecimals()

> **getDecimals**(): `Promise`\<`number`\>

Defined in: [src/api/token-base.ts:53](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L53)

###### Returns

`Promise`\<`number`\>

##### getIconUrl()

> **getIconUrl**(): `Promise`\<`undefined` \| `string`\>

Defined in: [src/api/token-base.ts:65](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L65)

###### Returns

`Promise`\<`undefined` \| `string`\>

##### getName()

> **getName**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:45](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L45)

###### Returns

`Promise`\<`string`\>

##### getPrice()

> **getPrice**(): `Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

Defined in: [src/api/token-base.ts:57](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L57)

###### Returns

`Promise`\<`undefined` \| [`TokenPriceInfo`](common.md#tokenpriceinfo)\>

##### getSymbol()

> **getSymbol**(): `Promise`\<`string`\>

Defined in: [src/api/token-base.ts:49](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L49)

###### Returns

`Promise`\<`string`\>

## Interfaces

### BasicTokenMetadata

Defined in: [src/api/token-base.ts:8](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L8)

#### Properties

##### decimals

> **decimals**: `number`

Defined in: [src/api/token-base.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L11)

##### name

> **name**: `string`

Defined in: [src/api/token-base.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L9)

##### symbol

> **symbol**: `string`

Defined in: [src/api/token-base.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/token-base.ts#L10)
