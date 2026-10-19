[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/SlidesInView

# plugins/carousel/embla/components/SlidesInView

## Type Aliases

### SlidesInViewOptionsType

> **SlidesInViewOptionsType** = `IntersectionObserverInit`\[`"threshold"`\]

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L8)

***

### SlidesInViewType

> **SlidesInViewType** = `object`

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L10)

#### Properties

##### destroy()

> **destroy**: () => `void`

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L12)

###### Returns

`void`

##### get()

> **get**: (`inView?`) => `number`[]

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L13)

###### Parameters

###### inView?

`boolean`

###### Returns

`number`[]

##### init()

> **init**: () => `void`

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L11)

###### Returns

`void`

## Functions

### SlidesInView()

> **SlidesInView**(`container`, `slides`, `eventHandler`, `threshold`): [`SlidesInViewType`](#slidesinviewtype)

Defined in: [src/plugins/carousel/embla/components/SlidesInView.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/SlidesInView.ts#L16)

#### Parameters

##### container

`HTMLElement`

##### slides

`HTMLElement`[]

##### eventHandler

[`EventHandlerType`](EventHandler.md#eventhandlertype)

##### threshold

`undefined` | `number` | `number`[]

#### Returns

[`SlidesInViewType`](#slidesinviewtype)
