[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/ResizeHandler

# plugins/carousel/embla/components/ResizeHandler

## Type Aliases

### ResizeHandlerOptionType

> **ResizeHandlerOptionType** = `boolean` \| `ResizeHandlerCallbackType`

Defined in: [src/plugins/carousel/embla/components/ResizeHandler.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ResizeHandler.ts#L12)

***

### ResizeHandlerType

> **ResizeHandlerType** = `object`

Defined in: [src/plugins/carousel/embla/components/ResizeHandler.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ResizeHandler.ts#L14)

#### Properties

##### destroy()

> **destroy**: () => `void`

Defined in: [src/plugins/carousel/embla/components/ResizeHandler.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ResizeHandler.ts#L16)

###### Returns

`void`

##### init()

> **init**: (`emblaApi`) => `void`

Defined in: [src/plugins/carousel/embla/components/ResizeHandler.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ResizeHandler.ts#L15)

###### Parameters

###### emblaApi

[`EmblaCarouselType`](EmblaCarousel/index.md#emblacarouseltype)

###### Returns

`void`

## Functions

### ResizeHandler()

> **ResizeHandler**(`container`, `eventHandler`, `ownerWindow`, `slides`, `axis`, `watchResize`, `nodeRects`): [`ResizeHandlerType`](#resizehandlertype)

Defined in: [src/plugins/carousel/embla/components/ResizeHandler.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/ResizeHandler.ts#L19)

#### Parameters

##### container

`HTMLElement`

##### eventHandler

[`EventHandlerType`](EventHandler.md#eventhandlertype)

##### ownerWindow

[`WindowType`](utils.md#windowtype)

##### slides

`HTMLElement`[]

##### axis

[`AxisType`](Axis.md#axistype)

##### watchResize

[`ResizeHandlerOptionType`](#resizehandleroptiontype)

##### nodeRects

[`NodeRectsType`](NodeRects.md#noderectstype)

#### Returns

[`ResizeHandlerType`](#resizehandlertype)
