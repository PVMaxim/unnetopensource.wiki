[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/ScrollBounds

# plugins/carousel/embla/components/ScrollBounds

## Type Aliases

### ScrollBoundsType

> **ScrollBoundsType** = `object`

Defined in: [src/plugins/carousel/embla/components/ScrollBounds.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBounds.ts#L7)

#### Properties

##### constrain()

> **constrain**: (`pointerDown`) => `void`

Defined in: [src/plugins/carousel/embla/components/ScrollBounds.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBounds.ts#L9)

###### Parameters

###### pointerDown

`boolean`

###### Returns

`void`

##### shouldConstrain()

> **shouldConstrain**: () => `boolean`

Defined in: [src/plugins/carousel/embla/components/ScrollBounds.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBounds.ts#L8)

###### Returns

`boolean`

##### toggleActive()

> **toggleActive**: (`active`) => `void`

Defined in: [src/plugins/carousel/embla/components/ScrollBounds.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBounds.ts#L10)

###### Parameters

###### active

`boolean`

###### Returns

`void`

## Functions

### ScrollBounds()

> **ScrollBounds**(`limit`, `location`, `target`, `scrollBody`, `percentOfView`): [`ScrollBoundsType`](#scrollboundstype)

Defined in: [src/plugins/carousel/embla/components/ScrollBounds.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ScrollBounds.ts#L13)

#### Parameters

##### limit

[`LimitType`](Limit.md#limittype)

##### location

[`Vector1DType`](Vector1d.md#vector1dtype)

##### target

[`Vector1DType`](Vector1d.md#vector1dtype)

##### scrollBody

[`ScrollBodyType`](ScrollBody.md#scrollbodytype)

##### percentOfView

[`PercentOfViewType`](PercentOfView.md#percentofviewtype)

#### Returns

[`ScrollBoundsType`](#scrollboundstype)
