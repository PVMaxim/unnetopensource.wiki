[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/SlidesToScroll

# plugins/carousel/embla/components/SlidesToScroll

## Type Aliases

### SlidesToScrollOptionType

> **SlidesToScrollOptionType** = `"auto"` \| `number`

Defined in: [src/plugins/carousel/embla/components/SlidesToScroll.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesToScroll.ts#L11)

***

### SlidesToScrollType

> **SlidesToScrollType** = `object`

Defined in: [src/plugins/carousel/embla/components/SlidesToScroll.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesToScroll.ts#L13)

#### Properties

##### groupSlides()

> **groupSlides**: \<`Type`\>(`array`) => `Type`[][]

Defined in: [src/plugins/carousel/embla/components/SlidesToScroll.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesToScroll.ts#L14)

###### Type Parameters

###### Type

`Type`

###### Parameters

###### array

`Type`[]

###### Returns

`Type`[][]

## Functions

### SlidesToScroll()

> **SlidesToScroll**(`axis`, `viewSize`, `slidesToScroll`, `loop`, `containerRect`, `slideRects`, `startGap`, `endGap`, `pixelTolerance`): [`SlidesToScrollType`](#slidestoscrolltype)

Defined in: [src/plugins/carousel/embla/components/SlidesToScroll.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesToScroll.ts#L17)

#### Parameters

##### axis

[`AxisType`](Axis.md#axistype)

##### viewSize

`number`

##### slidesToScroll

[`SlidesToScrollOptionType`](#slidestoscrolloptiontype)

##### loop

`boolean`

##### containerRect

[`NodeRectType`](NodeRects.md#noderecttype)

##### slideRects

[`NodeRectType`](NodeRects.md#noderecttype)[]

##### startGap

`number`

##### endGap

`number`

##### pixelTolerance

`number`

#### Returns

[`SlidesToScrollType`](#slidestoscrolltype)
