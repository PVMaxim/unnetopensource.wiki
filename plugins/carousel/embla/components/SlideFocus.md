[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/SlideFocus

# plugins/carousel/embla/components/SlideFocus

## Type Aliases

### FocusHandlerOptionType

> **FocusHandlerOptionType** = `boolean` \| `FocusHandlerCallbackType`

Defined in: [src/plugins/carousel/embla/components/SlideFocus.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlideFocus.ts#L14)

***

### SlideFocusType

> **SlideFocusType** = `object`

Defined in: [src/plugins/carousel/embla/components/SlideFocus.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlideFocus.ts#L16)

#### Properties

##### init()

> **init**: (`emblaApi`) => `void`

Defined in: [src/plugins/carousel/embla/components/SlideFocus.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlideFocus.ts#L17)

###### Parameters

###### emblaApi

[`EmblaCarouselType`](EmblaCarousel/index.md#emblacarouseltype)

###### Returns

`void`

## Functions

### SlideFocus()

> **SlideFocus**(`root`, `slides`, `slideRegistry`, `scrollTo`, `scrollBody`, `eventStore`, `eventHandler`, `watchFocus`): [`SlideFocusType`](#slidefocustype)

Defined in: [src/plugins/carousel/embla/components/SlideFocus.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlideFocus.ts#L20)

#### Parameters

##### root

`HTMLElement`

##### slides

`HTMLElement`[]

##### slideRegistry

`number`[][]

##### scrollTo

[`ScrollToType`](ScrollTo.md#scrolltotype)

##### scrollBody

[`ScrollBodyType`](ScrollBody.md#scrollbodytype)

##### eventStore

[`EventStoreType`](EventStore.md#eventstoretype)

##### eventHandler

[`EventHandlerType`](EventHandler.md#eventhandlertype)

##### watchFocus

[`FocusHandlerOptionType`](#focushandleroptiontype)

#### Returns

[`SlideFocusType`](#slidefocustype)
