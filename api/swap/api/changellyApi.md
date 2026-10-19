[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/changellyApi

# api/swap/api/changellyApi

## Functions

### changellyApi()

> **changellyApi**(): `object`

Defined in: [src/api/swap/api/changellyApi.ts:69](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/api/changellyApi.ts#L69)

#### Returns

`object`

##### createTransaction()

> **createTransaction**: (`args`) => `Promise`\<`CreateTransactionResponse`\>

###### Parameters

###### args

###### amountFrom

`string`

###### fromAddress

`string`

###### fromTicker

`string`

###### toAddress

`string`

###### toTicker

`string`

###### Returns

`Promise`\<`CreateTransactionResponse`\>

##### getCurrencies()

> **getCurrencies**: () => `Promise`\<`ChangellyToken`[]\>

###### Returns

`Promise`\<`ChangellyToken`[]\>

##### getExchangeAmount()

> **getExchangeAmount**: (`args`, `signal`) => `Promise`\<`any`\>

###### Parameters

###### args

###### amountFrom

`string`

###### fromTicker

`string`

###### toTicker

`string`

###### signal

`AbortSignal`

###### Returns

`Promise`\<`any`\>

##### getTransactions()

> **getTransactions**: (`args`) => `Promise`\<`GetTransactionsResponse`\>

###### Parameters

###### args

###### addresses

`string`[]

###### limit

`number`

###### offset

`number`

###### Returns

`Promise`\<`GetTransactionsResponse`\>
