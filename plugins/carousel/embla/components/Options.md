[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/Options

# plugins/carousel/embla/components/Options

## Type Aliases

### CreateOptionsType

> **CreateOptionsType**\<`Type`\> = `Type` & `object`

Defined in: [src/plugins/carousel/embla/components/Options.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Options.ts#L15)

#### Type Declaration

##### active

> **active**: `boolean`

##### breakpoints

> **breakpoints**: `object`

###### Index Signature

\[`key`: `string`\]: `Omit`\<`Partial`\<[`CreateOptionsType`](#createoptionstype)\<`Type`\>\>, `"breakpoints"`\>

#### Type Parameters

##### Type

`Type` *extends* [`LooseOptionsType`](#looseoptionstype)

***

### EmblaOptionsType

> **EmblaOptionsType** = `Partial`\<[`OptionsType`](#optionstype)\>

Defined in: [src/plugins/carousel/embla/components/Options.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Options.ts#L66)

***

### LooseOptionsType

> **LooseOptionsType** = `object`

Defined in: [src/plugins/carousel/embla/components/Options.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Options.ts#L11)

#### Index Signature

\[`key`: `string`\]: `unknown`

***

### OptionsType

> **OptionsType** = [`CreateOptionsType`](#createoptionstype)\<\{ `align`: [`AlignmentOptionType`](Alignment.md#alignmentoptiontype); `axis`: [`AxisOptionType`](Axis.md#axisoptiontype); `container`: `string` \| `HTMLElement` \| `null`; `containScroll`: [`ScrollContainOptionType`](ScrollContain.md#scrollcontainoptiontype); `direction`: [`AxisDirectionOptionType`](Axis.md#axisdirectionoptiontype); `dragFree`: `boolean`; `dragThreshold`: `number`; `duration`: `number`; `inViewThreshold`: [`SlidesInViewOptionsType`](SlidesInView.md#slidesinviewoptionstype); `loop`: `boolean`; `skipSnaps`: `boolean`; `slides`: `string` \| `HTMLElement`[] \| `NodeListOf`\<`HTMLElement`\> \| `null`; `slidesToScroll`: [`SlidesToScrollOptionType`](SlidesToScroll.md#slidestoscrolloptiontype); `startIndex`: `number`; `watchDrag`: [`DragHandlerOptionType`](DragHandler.md#draghandleroptiontype); `watchFocus`: [`FocusHandlerOptionType`](SlideFocus.md#focushandleroptiontype); `watchResize`: [`ResizeHandlerOptionType`](ResizeHandler.md#resizehandleroptiontype); `watchSlides`: [`SlidesHandlerOptionType`](SlidesHandler.md#slideshandleroptiontype); \}\>

Defined in: [src/plugins/carousel/embla/components/Options.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Options.ts#L22)

## Variables

### defaultOptions

> `const` **defaultOptions**: [`OptionsType`](#optionstype)

Defined in: [src/plugins/carousel/embla/components/Options.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Options.ts#L43)
