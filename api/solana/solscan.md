[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/solscan

# api/solana/solscan

## Classes

### SolScan

Defined in: [src/api/solana/solscan.ts:21](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/solscan.ts#L21)

#### Constructors

##### Constructor

> **new SolScan**(`args`): [`SolScan`](#solscan)

Defined in: [src/api/solana/solscan.ts:29](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/solscan.ts#L29)

###### Parameters

###### args

###### baseUrl

`string`

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`SolScan`](#solscan)

#### Methods

##### getTransactions()

> **getTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/solana/solscan.ts:37](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/solscan.ts#L37)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### token

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>
