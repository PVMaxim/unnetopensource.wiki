[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/xrpl/core

# api/xrpl/core

## Classes

### XrplCore

Defined in: [src/api/xrpl/core.ts:34](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L34)

#### Constructors

##### Constructor

> **new XrplCore**(`args`): [`XrplCore`](#xrplcore)

Defined in: [src/api/xrpl/core.ts:41](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L41)

###### Parameters

###### args

###### rpcUrl

`string`

###### txUrlFormatter

(`hash`) => `string`

###### Returns

[`XrplCore`](#xrplcore)

#### Properties

##### getTransactionLink()

> `readonly` **getTransactionLink**: (`hash`) => `string`

Defined in: [src/api/xrpl/core.ts:37](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L37)

###### Parameters

###### hash

`string`

###### Returns

`string`

##### provider

> `readonly` **provider**: [`LazyValue`](../utils.md#lazyvalue)\<`Client`\>

Defined in: [src/api/xrpl/core.ts:36](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L36)

#### Methods

##### accountExists()

> **accountExists**(`account`): `Promise`\<`boolean`\>

Defined in: [src/api/xrpl/core.ts:59](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L59)

###### Parameters

###### account

`string`

###### Returns

`Promise`\<`boolean`\>

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/xrpl/core.ts:121](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L121)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### tokenId

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

##### getTrustLines()

> **getTrustLines**(`account`): `Promise`\<`Map`\<`string`, [`TrustLineInfo`](#trustlineinfo)\>\>

Defined in: [src/api/xrpl/core.ts:79](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L79)

###### Parameters

###### account

`string`

###### Returns

`Promise`\<`Map`\<`string`, [`TrustLineInfo`](#trustlineinfo)\>\>

##### getWalletAddress()

> **getWalletAddress**(`keys`): `Promise`\<`string`\>

Defined in: [src/api/xrpl/core.ts:55](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L55)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`Promise`\<`string`\>

## Interfaces

### TrustLineInfo

Defined in: [src/api/xrpl/core.ts:14](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L14)

#### Properties

##### balance

> **balance**: `string`

Defined in: [src/api/xrpl/core.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L15)

##### limit

> **limit**: `string`

Defined in: [src/api/xrpl/core.ts:16](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/xrpl/core.ts#L16)
