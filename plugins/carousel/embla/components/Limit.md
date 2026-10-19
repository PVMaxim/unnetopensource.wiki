[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/Limit

# plugins/carousel/embla/components/Limit

## Type Aliases

### LimitType

> **LimitType** = `object`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L3)

#### Properties

##### constrain()

> **constrain**: (`n`) => `number`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L7)

###### Parameters

###### n

`number`

###### Returns

`number`

##### length

> **length**: `number`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L6)

##### max

> **max**: `number`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L5)

##### min

> **min**: `number`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L4)

##### reachedAny()

> **reachedAny**: (`n`) => `boolean`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L8)

###### Parameters

###### n

`number`

###### Returns

`boolean`

##### reachedMax()

> **reachedMax**: (`n`) => `boolean`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L9)

###### Parameters

###### n

`number`

###### Returns

`boolean`

##### reachedMin()

> **reachedMin**: (`n`) => `boolean`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L10)

###### Parameters

###### n

`number`

###### Returns

`boolean`

##### removeOffset()

> **removeOffset**: (`n`) => `number`

Defined in: [src/plugins/carousel/embla/components/Limit.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L11)

###### Parameters

###### n

`number`

###### Returns

`number`

## Functions

### Limit()

> **Limit**(`min`, `max`): [`LimitType`](#limittype)

Defined in: [src/plugins/carousel/embla/components/Limit.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Limit.ts#L14)

#### Parameters

##### min

`number` = `0`

##### max

`number` = `0`

#### Returns

[`LimitType`](#limittype)
