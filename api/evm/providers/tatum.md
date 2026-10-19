[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / api/evm/providers/tatum

# api/evm/providers/tatum

## Classes

### TatumEvmHistory

Defined in: [src/api/evm/providers/tatum.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/providers/tatum.ts#L21)

#### Implements

- [`HistoryProvider`](../../common.md#historyprovider)

#### Constructors

##### Constructor

> **new TatumEvmHistory**(`args`): [`TatumEvmHistory`](#tatumevmhistory)

Defined in: [src/api/evm/providers/tatum.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/providers/tatum.ts#L29)

###### Parameters

###### args

###### baseUrl

`string`

###### chain

`string`

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`TatumEvmHistory`](#tatumevmhistory)

#### Methods

##### \_doGetTransactions()

> **\_doGetTransactions**(`args`): `Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

Defined in: [src/api/evm/providers/tatum.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/providers/tatum.ts#L57)

###### Parameters

###### args

###### addresses

`string`

###### tokenAddress?

`string`

###### transactionTypes?

`string`

###### Returns

`Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

##### getNativeTransactions()

> **getNativeTransactions**(`owner`): `Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

Defined in: [src/api/evm/providers/tatum.ts:39](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/providers/tatum.ts#L39)

###### Parameters

###### owner

`string`

###### Returns

`Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

###### Implementation of

[`HistoryProvider`](../../common.md#historyprovider).[`getNativeTransactions`](../../common.md#getnativetransactions)

##### getTokenTransactions()

> **getTokenTransactions**(`args`): `Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

Defined in: [src/api/evm/providers/tatum.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/providers/tatum.ts#L46)

###### Parameters

###### args

###### owner

`string`

###### token

`string`

###### Returns

`Promise`\<[`TransactionInfo`](../../common.md#transactioninfo)[]\>

###### Implementation of

[`HistoryProvider`](../../common.md#historyprovider).[`getTokenTransactions`](../../common.md#gettokentransactions)
