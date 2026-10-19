[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/utils/priceProvider

# api/swap/utils/priceProvider

## Classes

### SwapPriceProvider

Defined in: [src/api/swap/utils/priceProvider.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L33)

#### Constructors

##### Constructor

> **new SwapPriceProvider**(): [`SwapPriceProvider`](#swappriceprovider)

Defined in: [src/api/swap/utils/priceProvider.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L43)

###### Returns

[`SwapPriceProvider`](#swappriceprovider)

#### Methods

##### getPrice()

> **getPrice**(`token`): `Promise`\<`string`\>

Defined in: [src/api/swap/utils/priceProvider.ts:50](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L50)

###### Parameters

###### token

[`SwapToken`](../types.md#swaptoken)

###### Returns

`Promise`\<`string`\>

##### getTokenPriceByAddress()

> **getTokenPriceByAddress**(`id`, `tokenAddress`): `Promise`\<`number`\>

Defined in: [src/api/swap/utils/priceProvider.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L81)

###### Parameters

###### id

`string`

###### tokenAddress

`string`

###### Returns

`Promise`\<`number`\>

##### getTokenPriceByIds()

> **getTokenPriceByIds**(`id`): `Promise`\<`number`\>

Defined in: [src/api/swap/utils/priceProvider.ts:91](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L91)

###### Parameters

###### id

`string`

###### Returns

`Promise`\<`number`\>

##### getVenomTokenPrice()

> **getVenomTokenPrice**(`tokenAddress`): `Promise`\<`number`\>

Defined in: [src/api/swap/utils/priceProvider.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/utils/priceProvider.ts#L102)

###### Parameters

###### tokenAddress

`string`

###### Returns

`Promise`\<`number`\>
