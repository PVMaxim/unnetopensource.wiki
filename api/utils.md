[**united-noncustodial-front**](../index.md)

***

[united-noncustodial-front](../index.md) / api/utils

# api/utils

## Classes

### CachedValue

Defined in: [src/api/utils.ts:124](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L124)

#### Type Parameters

##### T

`T`

#### Constructors

##### Constructor

> **new CachedValue**\<`T`\>(`getter`, `maxAge`): [`CachedValue`](#cachedvalue)\<`T`\>

Defined in: [src/api/utils.ts:132](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L132)

###### Parameters

###### getter

(`oldValue?`) => `Promise`\<`undefined` \| `T`\>

###### maxAge

`number`

###### Returns

[`CachedValue`](#cachedvalue)\<`T`\>

#### Methods

##### get()

> **get**(): `Promise`\<`NonNullable`\<`T`\>\>

Defined in: [src/api/utils.ts:148](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L148)

###### Returns

`Promise`\<`NonNullable`\<`T`\>\>

##### reset()

> **reset**(): `void`

Defined in: [src/api/utils.ts:142](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L142)

###### Returns

`void`

***

### LazyValue

Defined in: [src/api/utils.ts:90](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L90)

#### Type Parameters

##### T

`T`

#### Constructors

##### Constructor

> **new LazyValue**\<`T`\>(`getter`): [`LazyValue`](#lazyvalue)\<`T`\>

Defined in: [src/api/utils.ts:96](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L96)

###### Parameters

###### getter

() => `Promise`\<`T`\>

###### Returns

[`LazyValue`](#lazyvalue)\<`T`\>

#### Methods

##### get()

> **get**(): `Promise`\<`T`\>

Defined in: [src/api/utils.ts:100](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L100)

###### Returns

`Promise`\<`T`\>

## Functions

### fromBlockchainUnits()

> **fromBlockchainUnits**(`value`, `decimals`): `string`

Defined in: [src/api/utils.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L66)

#### Parameters

##### value

`string` | `number` | `bigint`

##### decimals

`number`

#### Returns

`string`

***

### getEd25519Key()

> **getEd25519Key**(`keys?`): `string`

Defined in: [src/api/utils.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L59)

#### Parameters

##### keys?

[`CardKeys`](common.md#cardkeys)

#### Returns

`string`

***

### getSecp256k1Key()

> **getSecp256k1Key**(`keys?`): `string`

Defined in: [src/api/utils.ts:54](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L54)

#### Parameters

##### keys?

[`CardKeys`](common.md#cardkeys)

#### Returns

`string`

***

### parseHex()

> **parseHex**(`src`, `bytesLength`): `Uint8Array`

Defined in: [src/api/utils.ts:47](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L47)

#### Parameters

##### src

`string`

##### bytesLength

`number`

#### Returns

`Uint8Array`

***

### parseNumberOrFail()

> **parseNumberOrFail**(`src`): `number`

Defined in: [src/api/utils.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L14)

#### Parameters

##### src

`string`

#### Returns

`number`

***

### toBlockchainUnits()

> **toBlockchainUnits**(`value`, `decimals`): `bigint`

Defined in: [src/api/utils.ts:76](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L76)

#### Parameters

##### value

`string` | `number`

##### decimals

`number`

#### Returns

`bigint`

***

### validateHex()

> **validateHex**(`src`, `bytesLength`): `void`

Defined in: [src/api/utils.ts:42](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L42)

#### Parameters

##### src

`string`

##### bytesLength

`number`

#### Returns

`void`

***

### validateHex256()

> **validateHex256**(`src`): `void`

Defined in: [src/api/utils.ts:30](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L30)

#### Parameters

##### src

`string`

#### Returns

`void`

***

### validateHex512()

> **validateHex512**(`src`): `void`

Defined in: [src/api/utils.ts:36](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L36)

#### Parameters

##### src

`string`

#### Returns

`void`

***

### validateLength()

> **validateLength**(`value`, `length`): `void`

Defined in: [src/api/utils.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L8)

#### Parameters

##### value

`Uint8Array`

##### length

`number`

#### Returns

`void`

***

### wait()

> **wait**(`interval`): `Promise`\<`void`\>

Defined in: [src/api/utils.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/api/utils.ts#L22)

#### Parameters

##### interval

`number`

#### Returns

`Promise`\<`void`\>
