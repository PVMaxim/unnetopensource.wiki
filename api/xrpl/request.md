[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/xrpl/request

# api/xrpl/request

## Classes

### XrplRequest

Defined in: [src/api/xrpl/request.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L17)

#### Implements

- [`Request`](../common.md#request)

#### Properties

##### chunks

> `readonly` **chunks**: [`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk)[]

Defined in: [src/api/xrpl/request.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L18)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/xrpl/request.ts:62](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L62)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/xrpl/request.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L66)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

##### create()

> `static` **create**(`args`): `Promise`\<[`XrplRequest`](#xrplrequest)\>

Defined in: [src/api/xrpl/request.ts:45](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L45)

###### Parameters

###### args

###### provider

[`LazyValue`](../utils.md#lazyvalue)\<`Client`\>

###### publicKey

`string`

###### tx

`SubmittableTransaction`

###### Returns

`Promise`\<[`XrplRequest`](#xrplrequest)\>

## Variables

### XRPL\_NATIVE\_DECIMALS

> `const` **XRPL\_NATIVE\_DECIMALS**: `6` = `6`

Defined in: [src/api/xrpl/request.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/xrpl/request.ts#L13)
