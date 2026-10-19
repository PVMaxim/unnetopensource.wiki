[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/venom/tx-utils

# api/venom/tx-utils

## Classes

### `abstract` TxCollectorBase

Defined in: [src/api/venom/tx-utils.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L9)

#### Constructors

##### Constructor

> **new TxCollectorBase**(`args`): [`TxCollectorBase`](#txcollectorbase)

Defined in: [src/api/venom/tx-utils.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L18)

###### Parameters

###### args

###### address

`Address`

###### decimals

`number`

###### rpc

`ProviderRpcClient`

###### txUrlFormatter

(`id`) => `string`

###### Returns

[`TxCollectorBase`](#txcollectorbase)

#### Properties

##### \_address

> `protected` `readonly` **\_address**: `Address`

Defined in: [src/api/venom/tx-utils.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L12)

##### \_decimals

> `protected` `readonly` **\_decimals**: `number`

Defined in: [src/api/venom/tx-utils.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L13)

##### \_lastTransactionId?

> `protected` `optional` **\_lastTransactionId**: `TransactionId`

Defined in: [src/api/venom/tx-utils.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L16)

##### \_rpc

> `protected` `readonly` **\_rpc**: `ProviderRpcClient`

Defined in: [src/api/venom/tx-utils.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L11)

##### \_transactions

> `protected` `readonly` **\_transactions**: `Map`\<`string`, [`TransactionInfo`](../common.md#transactioninfo)\>

Defined in: [src/api/venom/tx-utils.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L14)

##### \_txUrlFormatter()

> `protected` `readonly` **\_txUrlFormatter**: (`id`) => `string`

Defined in: [src/api/venom/tx-utils.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L15)

###### Parameters

###### id

`string`

###### Returns

`string`

#### Methods

##### \_parseTransaction()

> `abstract` `protected` **\_parseTransaction**(`tx`): `Promise`\<`undefined` \| [`TransactionInfo`](../common.md#transactioninfo)\>

Defined in: [src/api/venom/tx-utils.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L87)

###### Parameters

###### tx

`Transaction`

###### Returns

`Promise`\<`undefined` \| [`TransactionInfo`](../common.md#transactioninfo)\>

##### \_readTransactions()

> `protected` **\_readTransactions**(`args`): `Promise`\<`Transaction`[]\>

Defined in: [src/api/venom/tx-utils.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L57)

###### Parameters

###### args

###### address

`Address`

###### rpc

`ProviderRpcClient`

###### until?

`TransactionId`

###### Returns

`Promise`\<`Transaction`[]\>

##### addTransaction()

> **addTransaction**(`tx`): `Promise`\<`void`\>

Defined in: [src/api/venom/tx-utils.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L31)

###### Parameters

###### tx

`Transaction`

###### Returns

`Promise`\<`void`\>

##### getTransactions()

> **getTransactions**(): `Promise`\<[`TransactionInfo`](../common.md#transactioninfo)[]\>

Defined in: [src/api/venom/tx-utils.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L38)

###### Returns

`Promise`\<[`TransactionInfo`](../common.md#transactioninfo)[]\>

## Functions

### checkCardTransaction()

> **checkCardTransaction**(`tx`): `void`

Defined in: [src/api/venom/tx-utils.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L126)

#### Parameters

##### tx

`Transaction`

#### Returns

`void`

***

### waitForTransactionTree()

> **waitForTransactionTree**(`rpc`, `startTx`): `Promise`\<`Transaction`[]\>

Defined in: [src/api/venom/tx-utils.ts:92](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/venom/tx-utils.ts#L92)

#### Parameters

##### rpc

`ProviderRpcClient`

##### startTx

`Transaction`

#### Returns

`Promise`\<`Transaction`[]\>
