[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/EventHandler

# plugins/carousel/embla/components/EventHandler

## Interfaces

### EmblaEventListType

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L8)

#### Properties

##### destroy

> **destroy**: `"destroy"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L17)

##### init

> **init**: `"init"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L9)

##### pointerDown

> **pointerDown**: `"pointerDown"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L10)

##### pointerUp

> **pointerUp**: `"pointerUp"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L11)

##### reInit

> **reInit**: `"reInit"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L18)

##### resize

> **resize**: `"resize"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L19)

##### scroll

> **scroll**: `"scroll"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L14)

##### select

> **select**: `"select"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L15)

##### settle

> **settle**: `"settle"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L16)

##### slideFocus

> **slideFocus**: `"slideFocus"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L21)

##### slideFocusStart

> **slideFocusStart**: `"slideFocusStart"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:20](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L20)

##### slidesChanged

> **slidesChanged**: `"slidesChanged"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L12)

##### slidesInView

> **slidesInView**: `"slidesInView"`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L13)

## Type Aliases

### EmblaEventType

> **EmblaEventType** = [`EmblaEventListType`](#emblaeventlisttype)\[keyof [`EmblaEventListType`](#emblaeventlisttype)\]

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L6)

***

### EventHandlerType

> **EventHandlerType** = `object`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:24](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L24)

#### Properties

##### clear()

> **clear**: () => `void`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:29](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L29)

###### Returns

`void`

##### emit()

> **emit**: (`evt`) => [`EventHandlerType`](#eventhandlertype)

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L26)

###### Parameters

###### evt

[`EmblaEventType`](#emblaeventtype)

###### Returns

[`EventHandlerType`](#eventhandlertype)

##### init()

> **init**: (`emblaApi`) => `void`

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:25](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L25)

###### Parameters

###### emblaApi

[`EmblaCarouselType`](EmblaCarousel/index.md#emblacarouseltype)

###### Returns

`void`

##### off()

> **off**: (`evt`, `cb`) => [`EventHandlerType`](#eventhandlertype)

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L28)

###### Parameters

###### evt

[`EmblaEventType`](#emblaeventtype)

###### cb

`CallbackType`

###### Returns

[`EventHandlerType`](#eventhandlertype)

##### on()

> **on**: (`evt`, `cb`) => [`EventHandlerType`](#eventhandlertype)

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:27](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L27)

###### Parameters

###### evt

[`EmblaEventType`](#emblaeventtype)

###### cb

`CallbackType`

###### Returns

[`EventHandlerType`](#eventhandlertype)

## Functions

### EventHandler()

> **EventHandler**(): [`EventHandlerType`](#eventhandlertype)

Defined in: [src/plugins/carousel/embla/components/EventHandler.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/EventHandler.ts#L32)

#### Returns

[`EventHandlerType`](#eventhandlertype)
