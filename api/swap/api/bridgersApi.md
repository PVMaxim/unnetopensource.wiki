[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/bridgersApi

# api/swap/api/bridgersApi

## Functions

### default()

> **default**(): `object`

Defined in: [src/api/swap/api/bridgersApi.ts:91](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/api/bridgersApi.ts#L91)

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
