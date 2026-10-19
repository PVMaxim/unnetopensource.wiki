[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/solana/solana-fm

# api/solana/solana-fm

## Functions

### getTokenInfo()

> **getTokenInfo**(`args`): `Promise`\<`undefined` \| \{ `name`: `string`; `symbol`: `string`; \}\>

Defined in: [src/api/solana/solana-fm.ts:58](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/solana-fm.ts#L58)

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

Defined in: [src/api/solana/solana-fm.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/solana/solana-fm.ts#L90)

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
