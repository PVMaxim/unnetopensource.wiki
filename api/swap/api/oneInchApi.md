[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/oneInchApi

# api/swap/api/oneInchApi

## Functions

### default()

> **default**(): `object`

Defined in: [src/api/swap/api/oneInchApi.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/oneInchApi.ts#L20)

#### Returns

`object`

##### getHistory()

> **getHistory**: (`chainIds`, `address`) => `Promise`\<`any`\>

###### Parameters

###### chainIds

`string`[]

###### address

`string`

###### Returns

`Promise`\<`any`\>

##### getQuote()

> **getQuote**: (`params`, `signal`) => `Promise`\<`any`\>

###### Parameters

###### params

`GeQuoteParams`

###### signal

`AbortSignal`

###### Returns

`Promise`\<`any`\>

##### getRouteAddress()

> **getRouteAddress**: (`chainId`, `signal`) => `Promise`\<`any`\>

###### Parameters

###### chainId

`number`

###### signal

`AbortSignal`

###### Returns

`Promise`\<`any`\>

##### getTxData()

> **getTxData**: (`params`) => `Promise`\<`any`\>

###### Parameters

###### params

`GetTxDataParams`

###### Returns

`Promise`\<`any`\>
