[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/OptionsHandler

# plugins/carousel/embla/components/OptionsHandler

## Type Aliases

### OptionsHandlerType

> **OptionsHandlerType** = `object`

Defined in: [src/plugins/carousel/embla/components/OptionsHandler.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/OptionsHandler.ts#L6)

#### Properties

##### mergeOptions()

> **mergeOptions**: \<`TypeA`, `TypeB`\>(`optionsA`, `optionsB?`) => `TypeA`

Defined in: [src/plugins/carousel/embla/components/OptionsHandler.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/OptionsHandler.ts#L7)

###### Type Parameters

###### TypeA

`TypeA` *extends* `OptionsType`

###### TypeB

`TypeB` *extends* `OptionsType`

###### Parameters

###### optionsA

`TypeA`

###### optionsB?

`TypeB`

###### Returns

`TypeA`

##### optionsAtMedia()

> **optionsAtMedia**: \<`Type`\>(`options`) => `Type`

Defined in: [src/plugins/carousel/embla/components/OptionsHandler.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/OptionsHandler.ts#L11)

###### Type Parameters

###### Type

`Type` *extends* `OptionsType`

###### Parameters

###### options

`Type`

###### Returns

`Type`

##### optionsMediaQueries()

> **optionsMediaQueries**: (`optionsList`) => `MediaQueryList`[]

Defined in: [src/plugins/carousel/embla/components/OptionsHandler.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/OptionsHandler.ts#L12)

###### Parameters

###### optionsList

`OptionsType`[]

###### Returns

`MediaQueryList`[]

## Functions

### OptionsHandler()

> **OptionsHandler**(`ownerWindow`): [`OptionsHandlerType`](#optionshandlertype)

Defined in: [src/plugins/carousel/embla/components/OptionsHandler.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/OptionsHandler.ts#L15)

#### Parameters

##### ownerWindow

[`WindowType`](utils.md#windowtype)

#### Returns

[`OptionsHandlerType`](#optionshandlertype)
