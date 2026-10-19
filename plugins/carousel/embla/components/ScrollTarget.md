[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/ScrollTarget

# plugins/carousel/embla/components/ScrollTarget

## Type Aliases

### ScrollTargetType

> **ScrollTargetType** = `object`

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L10)

#### Properties

##### byDistance()

> **byDistance**: (`force`, `snap`) => [`TargetType`](#targettype)

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L12)

###### Parameters

###### force

`number`

###### snap

`boolean`

###### Returns

[`TargetType`](#targettype)

##### byIndex()

> **byIndex**: (`target`, `direction`) => [`TargetType`](#targettype)

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L11)

###### Parameters

###### target

`number`

###### direction

`number`

###### Returns

[`TargetType`](#targettype)

##### shortcut()

> **shortcut**: (`target`, `direction`) => `number`

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L13)

###### Parameters

###### target

`number`

###### direction

`number`

###### Returns

`number`

***

### TargetType

> **TargetType** = `object`

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L5)

#### Properties

##### distance

> **distance**: `number`

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L6)

##### index

> **index**: `number`

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L7)

## Functions

### ScrollTarget()

> **ScrollTarget**(`loop`, `scrollSnaps`, `contentSize`, `limit`, `targetVector`): [`ScrollTargetType`](#scrolltargettype)

Defined in: [src/plugins/carousel/embla/components/ScrollTarget.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollTarget.ts#L16)

#### Parameters

##### loop

`boolean`

##### scrollSnaps

`number`[]

##### contentSize

`number`

##### limit

[`LimitType`](Limit.md#limittype)

##### targetVector

[`Vector1DType`](Vector1d.md#vector1dtype)

#### Returns

[`ScrollTargetType`](#scrolltargettype)
