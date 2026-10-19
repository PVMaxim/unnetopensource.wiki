[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/swap/api/web3WorldApi

# api/swap/api/web3WorldApi

## Type Aliases

### CrossPairInputData

> **CrossPairInputData** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L3)

#### Properties

##### amount

> **amount**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L4)

##### deep

> **deep**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L5)

##### direction

> **direction**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L6)

##### fromCurrencyAddress

> **fromCurrencyAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L7)

##### minTvl

> **minTvl**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L8)

##### slippage

> **slippage**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L9)

##### toCurrencyAddress

> **toCurrencyAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L10)

##### whiteListCurrencies

> **whiteListCurrencies**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L11)

***

### CrossPairRouteStep

> **CrossPairRouteStep** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:40](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L40)

#### Properties

##### actionType

> **actionType**: `"Swap"` \| `"Withdraw"`

Defined in: [src/api/swap/api/web3WorldApi.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L48)

##### currencyAddresses

> **currencyAddresses**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:50](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L50)

##### expectedReceiveAmount

> **expectedReceiveAmount**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L45)

##### fee

> **fee**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L46)

##### minimumReceiveAmount

> **minimumReceiveAmount**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L44)

##### poolAddress

> **poolAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L49)

##### poolType

> **poolType**: `"default"` \| `"stable"`

Defined in: [src/api/swap/api/web3WorldApi.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L51)

##### priceImpact

> **priceImpact**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:47](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L47)

##### receiveCurrencyAddress

> **receiveCurrencyAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L42)

##### spentAmount

> **spentAmount**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L43)

##### spentCurrencyAddress

> **spentCurrencyAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L41)

***

### CrossPairsRouteApiResponse

> **CrossPairsRouteApiResponse** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L34)

#### Properties

##### globalFee

> **globalFee**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L37)

##### globalPriceImpact

> **globalPriceImpact**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L36)

##### steps

> **steps**: [`CrossPairRouteStep`](#crosspairroutestep)[]

Defined in: [src/api/swap/api/web3WorldApi.ts:35](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L35)

***

### GetSwapPayloadParams

> **GetSwapPayloadParams** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L14)

#### Properties

##### crossPairInput

> **crossPairInput**: [`CrossPairInputData`](#crosspairinputdata)

Defined in: [src/api/swap/api/web3WorldApi.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L15)

##### id

> **id**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L16)

##### nativeBalance

> **nativeBalance**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L17)

##### nativeInfo?

> `optional` **nativeInfo**: `"spendonlynative"` \| `"receivenative"`

Defined in: [src/api/swap/api/web3WorldApi.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L20)

##### recipient

> **recipient**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L18)

##### tokenBalance

> **tokenBalance**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L19)

***

### GetSwapPayloadResponse

> **GetSwapPayloadResponse** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L23)

#### Properties

##### abi

> **abi**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L28)

##### abiFunction

> **abiFunction**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L29)

##### error

> **error**: `null` \| `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L24)

##### gas

> **gas**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L30)

##### id

> **id**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L31)

##### payload

> **payload**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L27)

##### route

> **route**: [`CrossPairsRouteApiResponse`](#crosspairsrouteapiresponse)

Defined in: [src/api/swap/api/web3WorldApi.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L25)

##### walletOfDestination

> **walletOfDestination**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L26)

***

### Transaction

> **Transaction** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:63](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L63)

#### Properties

##### beneficiaryAddresses

> **beneficiaryAddresses**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L83)

##### beneficiaryFees

> **beneficiaryFees**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L82)

##### beneficiaryFeeUsdt

> **beneficiaryFeeUsdt**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L81)

##### currencies

> **currencies**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:70](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L70)

##### currencyAddresses

> **currencyAddresses**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:67](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L67)

##### eventType

> **eventType**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L76)

##### feeCurrencies

> **feeCurrencies**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:77](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L77)

##### feeCurrencyAddresses

> **feeCurrencyAddresses**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:78](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L78)

##### fees

> **fees**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:80](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L80)

##### feeUsdt

> **feeUsdt**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:79](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L79)

##### lp

> **lp**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L71)

##### lpAddress

> **lpAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L68)

##### lpVolume

> **lpVolume**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:74](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L74)

##### messageHash

> **messageHash**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:64](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L64)

##### poolAddress

> **poolAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L66)

##### senderAddress

> **senderAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L84)

##### timestampBlock

> **timestampBlock**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:75](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L75)

##### transactionHash

> **transactionHash**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L65)

##### tv

> **tv**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:72](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L72)

##### userAddress

> **userAddress**: `string`

Defined in: [src/api/swap/api/web3WorldApi.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L69)

##### volumes

> **volumes**: `string`[]

Defined in: [src/api/swap/api/web3WorldApi.ts:73](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L73)

***

### TransactionsResponse

> **TransactionsResponse** = `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L87)

#### Properties

##### count

> **count**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:89](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L89)

##### offset

> **offset**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L90)

##### totalCount

> **totalCount**: `number`

Defined in: [src/api/swap/api/web3WorldApi.ts:91](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L91)

##### transactions

> **transactions**: [`Transaction`](#transaction)[]

Defined in: [src/api/swap/api/web3WorldApi.ts:88](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L88)

## Functions

### web3WorlApi()

> **web3WorlApi**(): `object`

Defined in: [src/api/swap/api/web3WorldApi.ts:96](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/swap/api/web3WorldApi.ts#L96)

#### Returns

`object`

##### getSwapPayload()

> **getSwapPayload**: (`params`, `signal`) => `Promise`\<[`GetSwapPayloadResponse`](#getswappayloadresponse)\>

###### Parameters

###### params

[`GetSwapPayloadParams`](#getswappayloadparams)

###### signal

`AbortSignal`

###### Returns

`Promise`\<[`GetSwapPayloadResponse`](#getswappayloadresponse)\>

##### getTransactionsHistory()

> **getTransactionsHistory**: (`params`) => `Promise`\<[`TransactionsResponse`](#transactionsresponse)\>

###### Parameters

###### params

`GetHistoryParams`

###### Returns

`Promise`\<[`TransactionsResponse`](#transactionsresponse)\>
