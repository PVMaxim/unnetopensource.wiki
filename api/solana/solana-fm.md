[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/solana-fm

# api/solana/solana-fm

## Functions

### getTokenInfo()

> **getTokenInfo**(`args`): `Promise`\<`undefined` \| \{ `name`: `string`; `symbol`: `string`; \}\>

Defined in: [src/api/solana/solana-fm.ts:58](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/solana-fm.ts#L58)

#### Parameters

##### args

###### httpClient

[`HttpClient`](../http-client.md#httpclient)

###### mint

`string`

#### Returns

`Promise`\<`undefined` \| \{ `name`: `string`; `symbol`: `string`; \}\>

***

### getTransfers()

> **getTransfers**(`args`): `Promise`\<[`TransactionInfo`](../common.md#transactioninfo)[]\>

Defined in: [src/api/solana/solana-fm.ts:90](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/solana/solana-fm.ts#L90)

#### Parameters

##### args

###### accountAddress

`string`

###### decimals

`number`

###### getTransactionLink

(`id`) => `string`

###### httpClient

[`HttpClient`](../http-client.md#httpclient)

###### mint?

`string`

#### Returns

`Promise`\<[`TransactionInfo`](../common.md#transactioninfo)[]\>
