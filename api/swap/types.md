[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/swap/types

# api/swap/types

## Interfaces

### ICoreSwapService

Defined in: [src/api/swap/types.ts:127](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L127)

#### Methods

##### createPrepareTransaction()

> **createPrepareTransaction**(`params`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/swap/types.ts:132](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L132)

###### Parameters

###### params

[`GetTransactionParams`](#gettransactionparams)

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

##### createTransaction()

> **createTransaction**(`params`): `Promise`\<\{ `orderId`: `string`; `tx`: [`Request`](../common.md#request); \}\>

Defined in: [src/api/swap/types.ts:130](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L130)

###### Parameters

###### params

[`GetTransactionParams`](#gettransactionparams)

###### Returns

`Promise`\<\{ `orderId`: `string`; `tx`: [`Request`](../common.md#request); \}\>

##### getQuote()

> **getQuote**(`params`, `signal`): `Promise`\<[`QuoteResponse`](#quoteresponse)\>

Defined in: [src/api/swap/types.ts:128](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L128)

###### Parameters

###### params

[`GetQuoteParams`](#getquoteparams)

###### signal

`AbortSignal`

###### Returns

`Promise`\<[`QuoteResponse`](#quoteresponse)\>

##### getSwapHistory()

> **getSwapHistory**(`addresses`): `Promise`\<[`HistoryTransaction`](#historytransaction)[]\>

Defined in: [src/api/swap/types.ts:131](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L131)

###### Parameters

###### addresses

`string`[]

###### Returns

`Promise`\<[`HistoryTransaction`](#historytransaction)[]\>

##### getTokens()

> **getTokens**(): [`SwapToken`](#swaptoken)[]

Defined in: [src/api/swap/types.ts:129](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L129)

###### Returns

[`SwapToken`](#swaptoken)[]

***

### ISwapService

Defined in: [src/api/swap/types.ts:118](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L118)

#### Properties

##### name

> **name**: `string`

Defined in: [src/api/swap/types.ts:119](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L119)

#### Methods

##### checkDirection()

> **checkDirection**(`fromToken`, `toToken`): `boolean`

Defined in: [src/api/swap/types.ts:120](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L120)

###### Parameters

###### fromToken

[`SwapToken`](#swaptoken)

###### toToken

[`SwapToken`](#swaptoken)

###### Returns

`boolean`

##### createPrepareTransaction()

> **createPrepareTransaction**(`params`): `Promise`\<[`Request`](../common.md#request)\>

Defined in: [src/api/swap/types.ts:124](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L124)

###### Parameters

###### params

[`GetTransactionParams`](#gettransactionparams)

###### Returns

`Promise`\<[`Request`](../common.md#request)\>

##### createTransaction()

> **createTransaction**(`params`): `Promise`\<\{ `orderId`: `string`; `tx`: [`Request`](../common.md#request); \}\>

Defined in: [src/api/swap/types.ts:122](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L122)

###### Parameters

###### params

[`GetTransactionParams`](#gettransactionparams)

###### Returns

`Promise`\<\{ `orderId`: `string`; `tx`: [`Request`](../common.md#request); \}\>

##### getQuote()

> **getQuote**(`params`, `signal`): `Promise`\<[`QuoteResponse`](#quoteresponse)\>

Defined in: [src/api/swap/types.ts:121](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L121)

###### Parameters

###### params

[`GetQuoteParams`](#getquoteparams)

###### signal

`AbortSignal`

###### Returns

`Promise`\<[`QuoteResponse`](#quoteresponse)\>

##### getSwapHistory()

> **getSwapHistory**(`addresses`): `Promise`\<[`HistoryTransaction`](#historytransaction)[]\>

Defined in: [src/api/swap/types.ts:123](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L123)

###### Parameters

###### addresses

`string`[]

###### Returns

`Promise`\<[`HistoryTransaction`](#historytransaction)[]\>

***

### QuoteResponse

Defined in: [src/api/swap/types.ts:26](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L26)

#### Properties

##### txData

> **txData**: `object`

Defined in: [src/api/swap/types.ts:27](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L27)

###### amountOutMin

> **amountOutMin**: `string`

###### chainFee

> **chainFee**: `string`

###### contractAddress

> **contractAddress**: `string`

###### crossSwapPayload?

> `optional` **crossSwapPayload**: `object`

###### crossSwapPayload.method

> **method**: `string`

###### depositMax?

> `optional` **depositMax**: `string`

###### depositMin?

> `optional` **depositMin**: `string`

###### dex

> **dex**: `string`

###### estimatedTime?

> `optional` **estimatedTime**: `number`

###### fee

> **fee**: `number`

###### feeToken

> **feeToken**: `string`

###### fromTokenAmount

> **fromTokenAmount**: `string`

###### fromTokenDecimal

> **fromTokenDecimal**: `number`

###### instantRate?

> `optional` **instantRate**: `string`

###### logoUrl

> **logoUrl**: `string`

###### path

> **path**: `string`[]

###### toTokenAmount

> **toTokenAmount**: `string`

###### toTokenDecimal

> **toTokenDecimal**: `number`

## Type Aliases

### Chain

> **Chain** = *typeof* [`SWAP_CHAINS`](../constants-types.md#swap_chains)\[keyof *typeof* [`SWAP_CHAINS`](../constants-types.md#swap_chains)\]

Defined in: [src/api/swap/types.ts:143](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L143)

***

### CheckIsAmountIsApprovedParams

> **CheckIsAmountIsApprovedParams** = `object`

Defined in: [src/api/swap/types.ts:135](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L135)

#### Properties

##### amount

> **amount**: `string`

Defined in: [src/api/swap/types.ts:140](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L140)

##### keyCard

> **keyCard**: `string`

Defined in: [src/api/swap/types.ts:137](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L137)

##### provider

> **provider**: [`SwapProvider`](#swapprovider)

Defined in: [src/api/swap/types.ts:136](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L136)

##### spenderAddress

> **spenderAddress**: `string`

Defined in: [src/api/swap/types.ts:139](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L139)

##### token

> **token**: [`SwapToken`](#swaptoken)

Defined in: [src/api/swap/types.ts:138](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L138)

***

### GetQuoteParams

> **GetQuoteParams** = `object`

Defined in: [src/api/swap/types.ts:18](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L18)

#### Properties

##### accountAddress

> **accountAddress**: `string`

Defined in: [src/api/swap/types.ts:22](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L22)

##### amount

> **amount**: `string`

Defined in: [src/api/swap/types.ts:21](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L21)

##### fromToken

> **fromToken**: [`SwapToken`](#swaptoken)

Defined in: [src/api/swap/types.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L19)

##### slippage

> **slippage**: `number`

Defined in: [src/api/swap/types.ts:23](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L23)

##### toToken

> **toToken**: [`SwapToken`](#swaptoken)

Defined in: [src/api/swap/types.ts:20](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L20)

***

### GetSwapDataResponse

> **GetSwapDataResponse** = `object`

Defined in: [src/api/swap/types.ts:70](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L70)

#### Properties

##### address

> **address**: `string`

Defined in: [src/api/swap/types.ts:82](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L82)

##### amount

> **amount**: `string`

Defined in: [src/api/swap/types.ts:83](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L83)

##### data

> **data**: `string`

Defined in: [src/api/swap/types.ts:71](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L71)

##### fromAddress

> **fromAddress**: `string`

Defined in: [src/api/swap/types.ts:81](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L81)

##### functionName

> **functionName**: `string`

Defined in: [src/api/swap/types.ts:75](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L75)

##### memo

> **memo**: `string`

Defined in: [src/api/swap/types.ts:99](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L99)

##### options

> **options**: `object`

Defined in: [src/api/swap/types.ts:76](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L76)

###### callValue

> **callValue**: `number`

###### feeLimit

> **feeLimit**: `number`

##### parameter

> **parameter**: `any`

Defined in: [src/api/swap/types.ts:80](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L80)

##### payload

> **payload**: `string`

Defined in: [src/api/swap/types.ts:84](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L84)

##### signer

> **signer**: `string`

Defined in: [src/api/swap/types.ts:94](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L94)

##### solanaTx

> **solanaTx**: `object`

Defined in: [src/api/swap/types.ts:95](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L95)

###### from

> **from**: `string`

###### serializedMessage

> **serializedMessage**: `string`

##### to

> **to**: `string`

Defined in: [src/api/swap/types.ts:72](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L72)

##### toAddress

> **toAddress**: `string`

Defined in: [src/api/swap/types.ts:100](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L100)

##### tronRouterAddrees

> **tronRouterAddrees**: `string`

Defined in: [src/api/swap/types.ts:74](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L74)

##### tx

> **tx**: `object`[]

Defined in: [src/api/swap/types.ts:85](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L85)

###### data

> **data**: `number`[]

###### keys

> **keys**: `object`[]

###### programId

> **programId**: `string`

##### value

> **value**: `string`

Defined in: [src/api/swap/types.ts:73](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L73)

***

### GetTransactionParams

> **GetTransactionParams** = `object`

Defined in: [src/api/swap/types.ts:58](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L58)

#### Properties

##### amountOutMin

> **amountOutMin**: `string`

Defined in: [src/api/swap/types.ts:62](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L62)

##### crossSwapPayload?

> `optional` **crossSwapPayload**: `any`

Defined in: [src/api/swap/types.ts:67](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L67)

##### fromAmount

> **fromAmount**: `string`

Defined in: [src/api/swap/types.ts:61](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L61)

##### fromProvider

> **fromProvider**: [`SwapProvider`](#swapprovider)

Defined in: [src/api/swap/types.ts:63](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L63)

##### fromToken

> **fromToken**: [`SwapToken`](#swaptoken)

Defined in: [src/api/swap/types.ts:59](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L59)

##### publicKeyCard

> **publicKeyCard**: `string`

Defined in: [src/api/swap/types.ts:66](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L66)

##### slippage

> **slippage**: `string`

Defined in: [src/api/swap/types.ts:65](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L65)

##### toProvider

> **toProvider**: [`SwapProvider`](#swapprovider)

Defined in: [src/api/swap/types.ts:64](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L64)

##### toToken

> **toToken**: [`SwapToken`](#swaptoken)

Defined in: [src/api/swap/types.ts:60](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L60)

***

### HistoryTransaction

> **HistoryTransaction** = `object`

Defined in: [src/api/swap/types.ts:103](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L103)

#### Properties

##### createTime

> **createTime**: `string`

Defined in: [src/api/swap/types.ts:110](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L110)

##### depositHashExplore

> **depositHashExplore**: `string`

Defined in: [src/api/swap/types.ts:111](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L111)

##### fromChain

> **fromChain**: `string`

Defined in: [src/api/swap/types.ts:104](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L104)

##### fromTokenAmount

> **fromTokenAmount**: `string`

Defined in: [src/api/swap/types.ts:107](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L107)

##### fromTokenSymbol

> **fromTokenSymbol**: `string`

Defined in: [src/api/swap/types.ts:113](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L113)

##### id

> **id**: `number` \| `string`

Defined in: [src/api/swap/types.ts:106](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L106)

##### orderId

> **orderId**: `string`

Defined in: [src/api/swap/types.ts:112](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L112)

##### status

> **status**: *typeof* [`SWAP_HISTORY_STATUSES`](../constants-types.md#swap_history_statuses)\[keyof *typeof* [`SWAP_HISTORY_STATUSES`](../constants-types.md#swap_history_statuses)\]

Defined in: [src/api/swap/types.ts:109](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L109)

##### toChain

> **toChain**: `string`

Defined in: [src/api/swap/types.ts:105](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L105)

##### toTokenAmount

> **toTokenAmount**: `string`

Defined in: [src/api/swap/types.ts:108](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L108)

##### toTokenSymbol

> **toTokenSymbol**: `string`

Defined in: [src/api/swap/types.ts:114](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L114)

***

### SwapChain

> **SwapChain** = *typeof* [`SWAP_CHAINS`](../constants-types.md#swap_chains)\[keyof *typeof* [`SWAP_CHAINS`](../constants-types.md#swap_chains)\]

Defined in: [src/api/swap/types.ts:50](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L50)

***

### SwapProvider

> **SwapProvider** = `object`

Defined in: [src/api/swap/types.ts:52](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L52)

#### Properties

##### name

> **name**: `string`

Defined in: [src/api/swap/types.ts:53](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L53)

##### swapChain

> **swapChain**: [`SwapChain`](#swapchain)

Defined in: [src/api/swap/types.ts:55](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L55)

##### type

> **type**: `string`

Defined in: [src/api/swap/types.ts:54](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L54)

***

### SwapToken

> **SwapToken** = `object`

Defined in: [src/api/swap/types.ts:4](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L4)

#### Properties

##### address

> **address**: `string`

Defined in: [src/api/swap/types.ts:7](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L7)

##### chain

> **chain**: `string`

Defined in: [src/api/swap/types.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L10)

##### chainId?

> `optional` **chainId**: `string`

Defined in: [src/api/swap/types.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L14)

##### changellyTicker?

> `optional` **changellyTicker**: `string`

Defined in: [src/api/swap/types.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L15)

##### decimals

> **decimals**: `number`

Defined in: [src/api/swap/types.ts:8](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L8)

##### isCrossEnable?

> `optional` **isCrossEnable**: `number`

Defined in: [src/api/swap/types.ts:12](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L12)

##### logoURI

> **logoURI**: `string` \| `null`

Defined in: [src/api/swap/types.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L9)

##### name

> **name**: `string`

Defined in: [src/api/swap/types.ts:6](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L6)

##### symbol

> **symbol**: `string`

Defined in: [src/api/swap/types.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L5)

##### ticker?

> `optional` **ticker**: `string`

Defined in: [src/api/swap/types.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L11)

##### withdrawGas?

> `optional` **withdrawGas**: `number`

Defined in: [src/api/swap/types.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/swap/types.ts#L13)
