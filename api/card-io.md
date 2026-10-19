[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/card-io

# api/card-io

## Classes

### CmdBatchSignSecp256k1

Defined in: [src/api/card-io.ts:218](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L218)

#### Constructors

##### Constructor

> **new CmdBatchSignSecp256k1**(): [`CmdBatchSignSecp256k1`](#cmdbatchsignsecp256k1)

###### Returns

[`CmdBatchSignSecp256k1`](#cmdbatchsignsecp256k1)

#### Properties

##### MAX\_NUM\_HASHES

> `readonly` `static` **MAX\_NUM\_HASHES**: `number` = `3`

Defined in: [src/api/card-io.ts:223](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L223)

#### Methods

##### \_doBuildRequest()

> `protected` **\_doBuildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:238](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L238)

###### Parameters

###### args

###### hashes

`string`[]

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### buildRequest()

> **buildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:229](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L229)

###### Parameters

###### args

###### hashes

`string`[]

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> **getExpectedResponseSize**(`numHashes`): `number`

Defined in: [src/api/card-io.ts:225](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L225)

###### Parameters

###### numHashes

`number`

###### Returns

`number`

##### parseResponse()

> **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:252](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L252)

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

###### signatures

> **signatures**: `string`[]

***

### CmdGetInfo

Defined in: [src/api/card-io.ts:26](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L26)

#### Constructors

##### Constructor

> **new CmdGetInfo**(): [`CmdGetInfo`](#cmdgetinfo)

###### Returns

[`CmdGetInfo`](#cmdgetinfo)

#### Methods

##### buildRequest()

> `static` **buildRequest**(): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:35](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L35)

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> `static` **getExpectedResponseSize**(): `number`

Defined in: [src/api/card-io.ts:31](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L31)

###### Returns

`number`

##### parseResponse()

> `static` **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:39](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L39)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### isNewCard

> **isNewCard**: `boolean`

###### keys

> **keys**: [`CardKeys`](common.md#cardkeys)

###### version

> **version**: `string`

***

### CmdInit

Defined in: [src/api/card-io.ts:363](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L363)

#### Constructors

##### Constructor

> **new CmdInit**(): [`CmdInit`](#cmdinit)

###### Returns

[`CmdInit`](#cmdinit)

#### Methods

##### buildRequest()

> `static` **buildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:372](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L372)

###### Parameters

###### args

###### keys

[`CardKeys`](common.md#cardkeys)

###### pin

`string`

###### seed

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> `static` **getExpectedResponseSize**(): `number`

Defined in: [src/api/card-io.ts:368](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L368)

###### Returns

`number`

##### parseResponse()

> `static` **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:400](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L400)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### keys

> **keys**: [`CardKeys`](common.md#cardkeys)

***

### CmdSetPin

Defined in: [src/api/card-io.ts:307](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L307)

#### Constructors

##### Constructor

> **new CmdSetPin**(): [`CmdSetPin`](#cmdsetpin)

###### Returns

[`CmdSetPin`](#cmdsetpin)

#### Methods

##### buildRequest()

> `static` **buildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:316](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L316)

###### Parameters

###### args

###### keys

[`CardKeys`](common.md#cardkeys)

###### newPin

`string`

###### oldPin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> `static` **getExpectedResponseSize**(): `number`

Defined in: [src/api/card-io.ts:312](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L312)

###### Returns

`number`

##### parseResponse()

> `static` **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:344](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L344)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### pinRemaining

> **pinRemaining**: `number`

***

### CmdSignEd25519

Defined in: [src/api/card-io.ts:171](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L171)

#### Extends

- `CmdSignBase`

#### Constructors

##### Constructor

> **new CmdSignEd25519**(): [`CmdSignEd25519`](#cmdsigned25519)

###### Returns

[`CmdSignEd25519`](#cmdsigned25519)

###### Inherited from

`CmdSignBase.constructor`

#### Methods

##### \_doBuildRequest()

> `protected` **\_doBuildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:74](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L74)

###### Parameters

###### args

###### data

`Uint8Array`

###### opCode

`number`

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

###### Inherited from

`CmdSignBase._doBuildRequest`

##### \_doParseResponse()

> `protected` **\_doParseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:98](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L98)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### pinRemaining

> **pinRemaining**: `number`

###### publicKey

> **publicKey**: `object`

###### publicKey.data

> **data**: `Buffer`

###### publicKey.type

> **type**: `number`

###### signature

> **signature**: `Buffer`

###### Inherited from

`CmdSignBase._doParseResponse`

##### buildRequest()

> **buildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:173](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L173)

###### Parameters

###### args

###### dataHash

`string`

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/card-io.ts:70](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L70)

###### Returns

`number`

###### Inherited from

`CmdSignBase.getExpectedResponseSize`

##### parseResponse()

> **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:184](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L184)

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

###### signature

> **signature**: `string`

***

### CmdSignSecp256k1

Defined in: [src/api/card-io.ts:124](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L124)

#### Extends

- `CmdSignBase`

#### Constructors

##### Constructor

> **new CmdSignSecp256k1**(): [`CmdSignSecp256k1`](#cmdsignsecp256k1)

###### Returns

[`CmdSignSecp256k1`](#cmdsignsecp256k1)

###### Inherited from

`CmdSignBase.constructor`

#### Methods

##### \_doBuildRequest()

> `protected` **\_doBuildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:74](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L74)

###### Parameters

###### args

###### data

`Uint8Array`

###### opCode

`number`

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

###### Inherited from

`CmdSignBase._doBuildRequest`

##### \_doParseResponse()

> `protected` **\_doParseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:98](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L98)

###### Parameters

###### rawData

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

###### Returns

`object`

###### errorCode

> **errorCode**: [`CardErrorCode`](common.md#carderrorcode)

###### pinRemaining

> **pinRemaining**: `number`

###### publicKey

> **publicKey**: `object`

###### publicKey.data

> **data**: `Buffer`

###### publicKey.type

> **type**: `number`

###### signature

> **signature**: `Buffer`

###### Inherited from

`CmdSignBase._doParseResponse`

##### buildRequest()

> **buildRequest**(`args`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [src/api/card-io.ts:126](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L126)

###### Parameters

###### args

###### dataHash

`string`

###### pin

`string`

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

##### getExpectedResponseSize()

> **getExpectedResponseSize**(): `number`

Defined in: [src/api/card-io.ts:70](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L70)

###### Returns

`number`

###### Inherited from

`CmdSignBase.getExpectedResponseSize`

##### parseResponse()

> **parseResponse**(`rawData`): `object`

Defined in: [src/api/card-io.ts:137](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L137)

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

###### signature

> **signature**: `string`

## Functions

### parsePublicKeyHexList()

> **parsePublicKeyHexList**(`src`): `undefined` \| [`CardKeys`](common.md#cardkeys)

Defined in: [src/api/card-io.ts:604](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/api/card-io.ts#L604)

#### Parameters

##### src

`string`

#### Returns

`undefined` \| [`CardKeys`](common.md#cardkeys)
