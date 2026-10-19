[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/bridgersApi

# api/swap/api/bridgersApi

## Functions

### default()

> **default**(): `object`

Defined in: [src/api/swap/api/bridgersApi.ts:91](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/bridgersApi.ts#L91)

#### Returns

`object`

##### getHistoryByAddress()

> **getHistoryByAddress**: (`params`) => `Promise`\<`GetHistoryByAddressResponse`\>

###### Parameters

###### params

`GetHistoryByAddressParams`

###### Returns

`Promise`\<`GetHistoryByAddressResponse`\>

##### getQuote()

> **getQuote**: (`params`, `signal`) => `Promise`\<`any`\>

###### Parameters

###### params

`GetExchangeRateParams`

###### signal

`AbortSignal`

###### Returns

`Promise`\<`any`\>

##### getSwapData()

> **getSwapData**: (`params`) => `Promise`\<`FetchSwapDataResponse`\>

###### Parameters

###### params

`FetchSwapDataParams`

###### Returns

`Promise`\<`FetchSwapDataResponse`\>

##### getTokens()

> **getTokens**: () => `Promise`\<`Token`[]\>

###### Returns

`Promise`\<`Token`[]\>

##### updateDataAndStatus()

> **updateDataAndStatus**: (`params`) => `Promise`\<`any`\>

###### Parameters

###### params

`UpdateDataAndStatusParams`

###### Returns

`Promise`\<`any`\>
