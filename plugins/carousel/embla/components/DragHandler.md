[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/DragHandler

# plugins/carousel/embla/components/DragHandler

## Type Aliases

### DragHandlerOptionType

> **DragHandlerOptionType** = `boolean` \| `DragHandlerCallbackType`

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L29)

***

### DragHandlerType

> **DragHandlerType** = `object`

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L31)

#### Properties

##### destroy()

> **destroy**: () => `void`

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L33)

###### Returns

`void`

##### init()

> **init**: (`emblaApi`) => `void`

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L32)

###### Parameters

###### emblaApi

[`EmblaCarouselType`](EmblaCarousel/index.md#emblacarouseltype)

###### Returns

`void`

##### pointerDown()

> **pointerDown**: () => `boolean`

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L34)

###### Returns

`boolean`

## Functions

### DragHandler()

> **DragHandler**(`axis`, `rootNode`, `ownerDocument`, `ownerWindow`, `target`, `dragTracker`, `location`, `animation`, `scrollTo`, `scrollBody`, `scrollTarget`, `index`, `eventHandler`, `percentOfView`, `dragFree`, `dragThreshold`, `skipSnaps`, `baseFriction`, `watchDrag`): [`DragHandlerType`](#draghandlertype)

Defined in: [src/plugins/carousel/embla/components/DragHandler.ts:37](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragHandler.ts#L37)

#### Parameters

##### axis

[`AxisType`](Axis.md#axistype)

##### rootNode

`HTMLElement`

##### ownerDocument

`Document`

##### ownerWindow

[`WindowType`](utils.md#windowtype)

##### target

[`Vector1DType`](Vector1d.md#vector1dtype)

##### dragTracker

[`DragTrackerType`](DragTracker.md#dragtrackertype)

##### location

[`Vector1DType`](Vector1d.md#vector1dtype)

##### animation

[`AnimationsType`](Animations.md#animationstype)

##### scrollTo

[`ScrollToType`](ScrollTo.md#scrolltotype)

##### scrollBody

[`ScrollBodyType`](ScrollBody.md#scrollbodytype)

##### scrollTarget

[`ScrollTargetType`](ScrollTarget.md#scrolltargettype)

##### index

[`CounterType`](Counter.md#countertype)

##### eventHandler

[`EventHandlerType`](EventHandler.md#eventhandlertype)

##### percentOfView

[`PercentOfViewType`](PercentOfView.md#percentofviewtype)

##### dragFree

`boolean`

##### dragThreshold

`number`

##### skipSnaps

`boolean`

##### baseFriction

`number`

##### watchDrag

[`DragHandlerOptionType`](#draghandleroptiontype)

#### Returns

[`DragHandlerType`](#draghandlertype)
