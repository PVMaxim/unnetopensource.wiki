[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/request-chunks

# api/request-chunks

## Classes

### BatchSecp256k1RequestChunk

Defined in: [src/api/request-chunks.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L119)

#### Implements

- [`RequestChunk`](common.md#requestchunk)

#### Constructors

##### Constructor

> **new BatchSecp256k1RequestChunk**(`args`): [`BatchSecp256k1RequestChunk`](#batchsecp256k1requestchunk)

Defined in: [src/api/request-chunks.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L127)

###### Parameters

###### args

###### expectedPublicKey?

`string`

###### hashes

`string`[]

###### Returns

[`BatchSecp256k1RequestChunk`](#batchsecp256k1requestchunk)

#### Properties

##### hashes

> `readonly` **hashes**: `string`[]

Defined in: [src/api/request-chunks.ts:121](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L121)

#### Accessors

##### publicKey

###### Get Signature

> **get** **publicKey**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:140](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L140)

###### Returns

`undefined` \| `string`

##### signatures

###### Get Signature

> **get** **signatures**(): `undefined` \| `string`[]

Defined in: [src/api/request-chunks.ts:144](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L144)

###### Returns

`undefined` \| `string`[]

#### Methods

##### buildCardRequest()

> **buildCardRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/request-chunks.ts:156](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L156)

###### Parameters

###### args

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

###### Implementation of

[`RequestChunk`](common.md#requestchunk).[`buildCardRequest`](common.md#buildcardrequest)

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/request-chunks.ts:152](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L152)

###### Returns

`number`

###### Implementation of

[`RequestChunk`](common.md#requestchunk).[`getExpectedResponseSize`](common.md#getexpectedresponsesize)

##### isSigned()

> **isSigned**(): `boolean`

Defined in: [src/api/request-chunks.ts:148](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L148)

###### Returns

`boolean`

###### Implementation of

[`RequestChunk`](common.md#requestchunk).[`isSigned`](common.md#issigned)

##### processCardResponse()

> **processCardResponse**(`rawData`): `object`

Defined in: [src/api/request-chunks.ts:165](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L165)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### keys

> **keys**: [`CardKeys`](common.md#cardkeys)

###### pinRemaining

> **pinRemaining**: `number`

###### Implementation of

[`RequestChunk`](common.md#requestchunk).[`processCardResponse`](common.md#processcardresponse)

##### getMaxChunkSize()

> `static` **getMaxChunkSize**(): `number`

Defined in: [src/api/request-chunks.ts:136](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L136)

###### Returns

`number`

***

### Ed25519RequestChunk

Defined in: [src/api/request-chunks.ts:101](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L101)

#### Extends

- `BasicRequestChunkBase`

#### Constructors

##### Constructor

> **new Ed25519RequestChunk**(`args`): [`Ed25519RequestChunk`](#ed25519requestchunk)

Defined in: [src/api/request-chunks.ts:102](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L102)

###### Parameters

###### args

###### expectedPublicKey?

`string`

###### hash

`string`

###### Returns

[`Ed25519RequestChunk`](#ed25519requestchunk)

###### Overrides

`BasicRequestChunkBase.constructor`

#### Properties

##### command

> `readonly` **command**: [`CmdSignSecp256k1`](card-io.md#cmdsignsecp256k1) \| [`CmdSignEd25519`](card-io.md#cmdsigned25519)

Defined in: [src/api/request-chunks.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L10)

###### Inherited from

`BasicRequestChunkBase.command`

##### expectedPublicKey?

> `readonly` `optional` **expectedPublicKey**: `string`

Defined in: [src/api/request-chunks.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L12)

###### Inherited from

`BasicRequestChunkBase.expectedPublicKey`

##### hash

> `readonly` **hash**: `string`

Defined in: [src/api/request-chunks.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L11)

###### Inherited from

`BasicRequestChunkBase.hash`

#### Accessors

##### publicKey

###### Get Signature

> **get** **publicKey**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L26)

###### Returns

`undefined` \| `string`

###### Inherited from

`BasicRequestChunkBase.publicKey`

##### signature

###### Get Signature

> **get** **signature**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L30)

###### Returns

`undefined` \| `string`

###### Inherited from

`BasicRequestChunkBase.signature`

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

`BasicRequestChunkBase.buildCardRequest`

##### convertSignature()

> `protected` **convertSignature**(`_publicKey`, `signature`): `string`

Defined in: [src/api/request-chunks.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L76)

###### Parameters

###### \_publicKey

`string`

###### signature

`string`

###### Returns

`string`

###### Inherited from

`BasicRequestChunkBase.convertSignature`

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/request-chunks.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L38)

###### Returns

`number`

###### Inherited from

`BasicRequestChunkBase.getExpectedResponseSize`

##### getPublicKey()

> `protected` **getPublicKey**(`keys`): `string`

Defined in: [src/api/request-chunks.ts:112](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L112)

###### Parameters

###### keys

[`CardKeys`](common.md#cardkeys)

###### Returns

`string`

###### Overrides

`BasicRequestChunkBase.getPublicKey`

##### isSigned()

> **isSigned**(): `boolean`

Defined in: [src/api/request-chunks.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L34)

###### Returns

`boolean`

###### Inherited from

`BasicRequestChunkBase.isSigned`

##### processCardResponse()

> **processCardResponse**(`rawData`): `object`

Defined in: [src/api/request-chunks.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L51)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### keys

> **keys**: [`CardKeys`](common.md#cardkeys)

###### pinRemaining

> **pinRemaining**: `number`

###### Inherited from

`BasicRequestChunkBase.processCardResponse`

***

### Secp256k1RequestChunk

Defined in: [src/api/request-chunks.ts:83](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L83)

#### Extends

- `BasicRequestChunkBase`

#### Extended by

- [`EvmRequestChunk`](evm/request.md#evmrequestchunk)

#### Constructors

##### Constructor

> **new Secp256k1RequestChunk**(`args`): [`Secp256k1RequestChunk`](#secp256k1requestchunk)

Defined in: [src/api/request-chunks.ts:84](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L84)

###### Parameters

###### args

###### expectedPublicKey?

`string`

###### hash

`string`

###### Returns

[`Secp256k1RequestChunk`](#secp256k1requestchunk)

###### Overrides

`BasicRequestChunkBase.constructor`

#### Properties

##### command

> `readonly` **command**: [`CmdSignSecp256k1`](card-io.md#cmdsignsecp256k1) \| [`CmdSignEd25519`](card-io.md#cmdsigned25519)

Defined in: [src/api/request-chunks.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L10)

###### Inherited from

[`Secp256k1RequestChunk`](#secp256k1requestchunk).[`command`](#command-1)

##### expectedPublicKey?

> `readonly` `optional` **expectedPublicKey**: `string`

Defined in: [src/api/request-chunks.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L12)

###### Inherited from

`BasicRequestChunkBase.expectedPublicKey`

##### hash

> `readonly` **hash**: `string`

Defined in: [src/api/request-chunks.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L11)

###### Inherited from

`BasicRequestChunkBase.hash`

#### Accessors

##### publicKey

###### Get Signature

> **get** **publicKey**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L26)

###### Returns

`undefined` \| `string`

###### Inherited from

`BasicRequestChunkBase.publicKey`

##### signature

###### Get Signature

> **get** **signature**(): `undefined` \| `string`

Defined in: [src/api/request-chunks.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L30)

###### Returns

`undefined` \| `string`

###### Inherited from

`BasicRequestChunkBase.signature`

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

`BasicRequestChunkBase.buildCardRequest`

##### convertSignature()

> `protected` **convertSignature**(`_publicKey`, `signature`): `string`

Defined in: [src/api/request-chunks.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L76)

###### Parameters

###### \_publicKey

`string`

###### signature

`string`

###### Returns

`string`

###### Inherited from

`BasicRequestChunkBase.convertSignature`

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/request-chunks.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L38)

###### Returns

`number`

###### Inherited from

`BasicRequestChunkBase.getExpectedResponseSize`

##### getPublicKey()

> `protected` **getPublicKey**(`keys`): `string`

Defined in: [src/api/request-chunks.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L94)

###### Parameters

###### keys

[`CardKeys`](common.md#cardkeys)

###### Returns

`string`

###### Overrides

`BasicRequestChunkBase.getPublicKey`

##### isSigned()

> **isSigned**(): `boolean`

Defined in: [src/api/request-chunks.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L34)

###### Returns

`boolean`

###### Inherited from

`BasicRequestChunkBase.isSigned`

##### processCardResponse()

> **processCardResponse**(`rawData`): `object`

Defined in: [src/api/request-chunks.ts:51](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/request-chunks.ts#L51)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### keys

> **keys**: [`CardKeys`](common.md#cardkeys)

###### pinRemaining

> **pinRemaining**: `number`

###### Inherited from

`BasicRequestChunkBase.processCardResponse`
