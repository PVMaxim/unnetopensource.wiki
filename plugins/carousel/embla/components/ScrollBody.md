[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/ScrollBody

# plugins/carousel/embla/components/ScrollBody

## Type Aliases

### ScrollBodyType

> **ScrollBodyType** = `object`

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L4)

#### Properties

##### direction()

> **direction**: () => `number`

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L5)

###### Returns

`number`

##### duration()

> **duration**: () => `number`

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L6)

###### Returns

`number`

##### seek()

> **seek**: () => [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L8)

###### Returns

[`ScrollBodyType`](#scrollbodytype)

##### settled()

> **settled**: () => `boolean`

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L9)

###### Returns

`boolean`

##### useBaseDuration()

> **useBaseDuration**: () => [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L11)

###### Returns

[`ScrollBodyType`](#scrollbodytype)

##### useBaseFriction()

> **useBaseFriction**: () => [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L10)

###### Returns

[`ScrollBodyType`](#scrollbodytype)

##### useDuration()

> **useDuration**: (`n`) => [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L13)

###### Parameters

###### n

`number`

###### Returns

[`ScrollBodyType`](#scrollbodytype)

##### useFriction()

> **useFriction**: (`n`) => [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L12)

###### Parameters

###### n

`number`

###### Returns

[`ScrollBodyType`](#scrollbodytype)

##### velocity()

> **velocity**: () => `number`

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L7)

###### Returns

`number`

## Functions

### ScrollBody()

> **ScrollBody**(`location`, `offsetLocation`, `previousLocation`, `target`, `baseDuration`, `baseFriction`): [`ScrollBodyType`](#scrollbodytype)

Defined in: [src/plugins/carousel/embla/components/ScrollBody.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBody.ts#L16)

#### Parameters

##### location

[`Vector1DType`](Vector1d.md#vector1dtype)

##### offsetLocation

[`Vector1DType`](Vector1d.md#vector1dtype)

##### previousLocation

[`Vector1DType`](Vector1d.md#vector1dtype)

##### target

[`Vector1DType`](Vector1d.md#vector1dtype)

##### baseDuration

`number`

##### baseFriction

`number`

#### Returns

[`ScrollBodyType`](#scrollbodytype)
