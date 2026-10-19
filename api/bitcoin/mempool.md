[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/bitcoin/mempool

# api/bitcoin/mempool

## Classes

### MempoolClient

Defined in: [src/api/bitcoin/mempool.ts:81](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L81)

#### Constructors

##### Constructor

> **new MempoolClient**(`host`): [`MempoolClient`](#mempoolclient)

Defined in: [src/api/bitcoin/mempool.ts:87](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L87)

###### Parameters

###### host

`string`

###### Returns

[`MempoolClient`](#mempoolclient)

#### Methods

##### getLatestBlock()

> **getLatestBlock**(): `Promise`\<\{ `hash`: `string`; `height`: `number`; `timestamp`: `string`; \}\>

Defined in: [src/api/bitcoin/mempool.ts:91](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L91)

###### Returns

`Promise`\<\{ `hash`: `string`; `height`: `number`; `timestamp`: `string`; \}\>

##### getRecommendedFees()

> **getRecommendedFees**(): `Promise`\<\{ `economyFee`: `number`; `fastestFee`: `number`; `halfHourFee`: `number`; `hourFee`: `number`; `minimumFee`: `number`; \}\>

Defined in: [src/api/bitcoin/mempool.ts:134](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L134)

###### Returns

`Promise`\<\{ `economyFee`: `number`; `fastestFee`: `number`; `halfHourFee`: `number`; `hourFee`: `number`; `minimumFee`: `number`; \}\>

##### getTransaction()

> **getTransaction**(`txId`): `Promise`\<\{ `fee`: `number`; `locktime`: `number`; `size`: `number`; `status`: \{ `block_hash?`: `string`; `block_height?`: `number`; `block_time?`: `number`; `confirmed`: `boolean`; \}; `txid`: `string`; `version`: `number`; `vin`: `object`[]; `vout`: `object`[]; `weight`: `number`; \}\>

Defined in: [src/api/bitcoin/mempool.ts:113](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L113)

###### Parameters

###### txId

`string`

###### Returns

`Promise`\<\{ `fee`: `number`; `locktime`: `number`; `size`: `number`; `status`: \{ `block_hash?`: `string`; `block_height?`: `number`; `block_time?`: `number`; `confirmed`: `boolean`; \}; `txid`: `string`; `version`: `number`; `vin`: `object`[]; `vout`: `object`[]; `weight`: `number`; \}\>

##### getTransactions()

> **getTransactions**(`address`): `Promise`\<`object`[]\>

Defined in: [src/api/bitcoin/mempool.ts:106](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L106)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`object`[]\>

##### getUtxo()

> **getUtxo**(`address`): `Promise`\<`object`[]\>

Defined in: [src/api/bitcoin/mempool.ts:99](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L99)

###### Parameters

###### address

`string`

###### Returns

`Promise`\<`object`[]\>

##### sendTransaction()

> **sendTransaction**(`hexData`): `Promise`\<`void`\>

Defined in: [src/api/bitcoin/mempool.ts:120](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L120)

###### Parameters

###### hexData

`string`

###### Returns

`Promise`\<`void`\>

## Type Aliases

### Utxo

> **Utxo** = `z.infer`\<*typeof* `UtxoSchema`\>

Defined in: [src/api/bitcoin/mempool.ts:77](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/bitcoin/mempool.ts#L77)
