[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/venom/venomscan

# api/venom/venomscan

## Classes

### VenomScan

Defined in: [src/api/venom/venomscan.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/venomscan.ts#L45)

#### Constructors

##### Constructor

> **new VenomScan**(`args`): [`VenomScan`](#venomscan)

Defined in: [src/api/venom/venomscan.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/venomscan.ts#L51)

###### Parameters

###### args

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`VenomScan`](#venomscan)

#### Methods

##### getNativeTransactions()

> **getNativeTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/venom/venomscan.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/venomscan.ts#L59)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

##### getTokenTransactions()

> **getTokenTransactions**(`args`): `Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>

Defined in: [src/api/venom/venomscan.ts:109](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/venomscan.ts#L109)

###### Parameters

###### args

###### limit

`number`

###### offset?

`number`

###### owner

`string`

###### root

`string`

###### Returns

`Promise`\<\{ `items`: [`TransactionInfo`](../common.md#transactioninfo)[]; `total`: `number`; \}\>
