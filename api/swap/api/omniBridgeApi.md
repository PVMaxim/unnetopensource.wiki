[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/omniBridgeApi

# api/swap/api/omniBridgeApi

## Functions

### omniBridgeApi()

> **omniBridgeApi**(): `object`

Defined in: [src/api/swap/api/omniBridgeApi.ts:151](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/api/omniBridgeApi.ts#L151)

#### Returns

`object`

##### batchQueryOrderState()

> **batchQueryOrderState**: (`params`) => `Promise`\<`BatchQueryOrderStatRespnse`\>

###### Parameters

###### params

###### orderIds

`string`[]

###### Returns

`Promise`\<`BatchQueryOrderStatRespnse`\>

##### createOrder()

> **createOrder**: (`params`) => `Promise`\<`CreateOrderResponse`\>

###### Parameters

###### params

`CreateOrderParams`

###### Returns

`Promise`\<`CreateOrderResponse`\>

##### getBaseInfo()

> **getBaseInfo**: (`params`, `signal`) => `Promise`\<`GetBaseInfoResponse`\>

###### Parameters

###### params

`GetBaseInfoParams`

###### signal

`AbortSignal`

###### Returns

`Promise`\<`GetBaseInfoResponse`\>

##### getQueryCoins()

> **getQueryCoins**: () => `Promise`\<`GetQueryCoinsResponse`\>

###### Returns

`Promise`\<`GetQueryCoinsResponse`\>

##### queryAllTrade()

> **queryAllTrade**: (`params`) => `Promise`\<`GetQueryAllTradeResponse`\>

###### Parameters

###### params

`GetQueryAllTradeParams`

###### Returns

`Promise`\<`GetQueryAllTradeResponse`\>

##### uploadTransactionHash()

> **uploadTransactionHash**: (`params`) => `Promise`\<`any`\>

###### Parameters

###### params

`UploadTransactionHashParams`

###### Returns

`Promise`\<`any`\>
