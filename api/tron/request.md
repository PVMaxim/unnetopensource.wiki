[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/tron/request

# api/tron/request

## Classes

### TronRequest

Defined in: [src/api/tron/request.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L14)

#### Type Parameters

##### TxContractType

`TxContractType`

#### Implements

- [`Request`](../common.md#request)

#### Constructors

##### Constructor

> **new TronRequest**\<`TxContractType`\>(`args`): [`TronRequest`](#tronrequest)\<`TxContractType`\>

Defined in: [src/api/tron/request.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L22)

###### Parameters

###### args

###### energy?

`number`

###### provider

`TronWeb`

###### publicKey

`string`

###### transaction

`Transaction`\<`TxContractType`\>

###### Returns

[`TronRequest`](#tronrequest)\<`TxContractType`\>

#### Properties

##### chunks

> `readonly` **chunks**: [`EvmRequestChunk`](../evm/request.md#evmrequestchunk)[]

Defined in: [src/api/tron/request.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L15)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/tron/request.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L41)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/tron/request.ts:54](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L54)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

## Variables

### TRON\_NATIVE\_TOKEN\_DECIMALS

> `const` **TRON\_NATIVE\_TOKEN\_DECIMALS**: `6` = `6`

Defined in: [src/api/tron/request.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L10)

## Functions

### calcTronAddress()

> **calcTronAddress**(`publicKey`): `string`

Defined in: [src/api/tron/request.ts:78](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/tron/request.ts#L78)

#### Parameters

##### publicKey

`string`

#### Returns

`string`
