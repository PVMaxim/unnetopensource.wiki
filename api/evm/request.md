[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / api/evm/request

# api/evm/request

## Classes

### EvmRequest

Defined in: [src/api/evm/request.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L25)

#### Implements

- [`Request`](../common.md#request)

#### Constructors

##### Constructor

> **new EvmRequest**(`args`): [`EvmRequest`](#evmrequest)

Defined in: [src/api/evm/request.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L32)

###### Parameters

###### args

###### gas

`bigint`

###### provider

`Provider`

###### publicKey

`string`

###### transaction

`Transaction`

###### Returns

[`EvmRequest`](#evmrequest)

#### Properties

##### chunks

> `readonly` **chunks**: [`EvmRequestChunk`](#evmrequestchunk)[]

Defined in: [src/api/evm/request.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L26)

###### Implementation of

[`Request`](../common.md#request).[`chunks`](../common.md#chunks)

#### Methods

##### estimateFee()

> **estimateFee**(): `Promise`\<`string`\>

Defined in: [src/api/evm/request.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L81)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`estimateFee`](../common.md#estimatefee)

##### send()

> **send**(): `Promise`\<`string`\>

Defined in: [src/api/evm/request.ts:86](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L86)

###### Returns

`Promise`\<`string`\>

###### Implementation of

[`Request`](../common.md#request).[`send`](../common.md#send)

##### create()

> `static` **create**(`args`): `Promise`\<[`EvmRequest`](#evmrequest)\>

Defined in: [src/api/evm/request.ts:50](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L50)

###### Parameters

###### args

###### provider

`Provider`

###### publicKey

`string`

###### tx

`TransactionRequest`

###### Returns

`Promise`\<[`EvmRequest`](#evmrequest)\>

***

### EvmRequestChunk

Defined in: [src/api/evm/request.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L10)

#### Extends

- [`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk)

#### Constructors

##### Constructor

> **new EvmRequestChunk**(`args`): [`EvmRequestChunk`](#evmrequestchunk)

Defined in: [src/api/request-chunks.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L84)

###### Parameters

###### args

###### expectedPublicKey?

`string`

###### hash

`string`

###### Returns

[`EvmRequestChunk`](#evmrequestchunk)

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`constructor`](../request-chunks.md#constructor-2)

#### Properties

##### command

> `readonly` **command**: [`CmdSignSecp256k1`](../card-io.md#cmdsignsecp256k1) \| [`CmdSignEd25519`](../card-io.md#cmdsigned25519)

Defined in: [src/api/request-chunks.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L10)

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`command`](../request-chunks.md#command-1)

##### expectedPublicKey?

> `readonly` `optional` **expectedPublicKey**: `string`

Defined in: [src/api/request-chunks.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L12)

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`expectedPublicKey`](../request-chunks.md#expectedpublickey-1)

##### hash

> `readonly` **hash**: `string`

Defined in: [src/api/request-chunks.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L11)

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`hash`](../request-chunks.md#hash-1)

#### Accessors

##### publicKey

###### Get Signature

> **get** **publicKey**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L26)

###### Returns

`undefined` \| `string`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`publicKey`](../request-chunks.md#publickey-2)

##### signature

###### Get Signature

> **get** **signature**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L30)

###### Returns

`undefined` \| `string`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`signature`](../request-chunks.md#signature-1)

#### Methods

##### buildCardRequest()

> **buildCardRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/request-chunks.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L42)

###### Parameters

###### args

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`buildCardRequest`](../request-chunks.md#buildcardrequest-4)

##### convertSignature()

> `protected` **convertSignature**(`publicKey`, `signature`): `string`

Defined in: [src/api/evm/request.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L11)

###### Parameters

###### publicKey

`string`

###### signature

`string`

###### Returns

`string`

###### Overrides

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`convertSignature`](../request-chunks.md#convertsignature-2)

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/request-chunks.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L38)

###### Returns

`number`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`getExpectedResponseSize`](../request-chunks.md#getexpectedresponsesize-4)

##### getPublicKey()

> `protected` **getPublicKey**(`keys`): `string`

Defined in: [src/api/request-chunks.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L94)

###### Parameters

###### keys

[`CardKeys`](../common.md#cardkeys)

###### Returns

`string`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`getPublicKey`](../request-chunks.md#getpublickey-2)

##### isSigned()

> **isSigned**(): `boolean`

Defined in: [src/api/request-chunks.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L34)

###### Returns

`boolean`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`isSigned`](../request-chunks.md#issigned-4)

##### processCardResponse()

> **processCardResponse**(`rawData`): `object`

Defined in: [src/api/request-chunks.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L51)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](../common.md#carderrorcode)

###### keys

> **keys**: [`CardKeys`](../common.md#cardkeys)

###### pinRemaining

> **pinRemaining**: `number`

###### Inherited from

[`Secp256k1RequestChunk`](../request-chunks.md#secp256k1requestchunk).[`processCardResponse`](../request-chunks.md#processcardresponse-4)

## Functions

### convertSignatureForEvm()

> **convertSignatureForEvm**(`args`): `string`

Defined in: [src/api/evm/request.ts:105](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L105)

#### Parameters

##### args

###### dataHash

`string`

###### publicKey

`string`

###### signature

`string`

#### Returns

`string`

***

### evmNormalizeAddress()

> **evmNormalizeAddress**(`address`): `string`

Defined in: [src/api/evm/request.ts:139](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/evm/request.ts#L139)

#### Parameters

##### address

`string`

#### Returns

`string`
