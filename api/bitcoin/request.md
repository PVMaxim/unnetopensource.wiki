[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/bitcoin/request

# api/bitcoin/request

## Classes

### BtcRequest

Defined in: [src/api/bitcoin/request.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L13)

#### Implements

- [`Request`](../common.md#request)

#### Constructors

##### Constructor

> **new BtcRequest**(`args`): [`BtcRequest`](#btcrequest)

Defined in: [src/api/bitcoin/request.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L21)

###### Parameters

###### args

###### client

[`MempoolClient`](mempool.md#mempoolclient)

###### psbt

`Psbt`

###### publicKey

`string`

###### Returns

[`BtcRequest`](#btcrequest)

#### Properties

##### chunks

> `readonly` **chunks**: [`BatchSecp256k1RequestChunk`](../request-chunks.md#batchsecp256k1requestchunk)[]

Defined in: [src/api/bitcoin/request.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L15)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/bitcoin/request.ts:52](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L52)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/bitcoin/request.ts:56](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L56)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

***

### DummyBtcSigner

Defined in: [src/api/bitcoin/request.ts:97](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L97)

#### Implements

- `Signer`

#### Constructors

##### Constructor

> **new DummyBtcSigner**(`publicKey`): [`DummyBtcSigner`](#dummybtcsigner)

Defined in: [src/api/bitcoin/request.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L102)

###### Parameters

###### publicKey

`string`

###### Returns

[`DummyBtcSigner`](#dummybtcsigner)

#### Properties

##### hashes

> `readonly` **hashes**: `string`[]

Defined in: [src/api/bitcoin/request.ts:100](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L100)

##### publicKey

> `readonly` **publicKey**: `Buffer`

Defined in: [src/api/bitcoin/request.ts:99](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L99)

###### Implementation of

`bitcoin.Signer.publicKey`

#### Methods

##### sign()

> **sign**(`hash`, `_lowR?`): `Buffer`

Defined in: [src/api/bitcoin/request.ts:107](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/bitcoin/request.ts#L107)

###### Parameters

###### hash

`Buffer`

###### \_lowR?

`boolean`

###### Returns

`Buffer`

###### Implementation of

`bitcoin.Signer.sign`
