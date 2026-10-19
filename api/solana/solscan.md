[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/solscan

# api/solana/solscan

## Classes

### SolScan

Defined in: [src/api/solana/solscan.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/solscan.ts#L21)

#### Constructors

##### Constructor

> **new SolScan**(`args`): [`SolScan`](#solscan)

Defined in: [src/api/solana/solscan.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/solscan.ts#L29)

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

Defined in: [src/api/solana/solscan.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/solscan.ts#L37)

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
