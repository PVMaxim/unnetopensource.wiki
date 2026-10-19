[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/Plugins

# plugins/carousel/embla/components/Plugins

## Interfaces

### EmblaPluginsType

Defined in: [src/plugins/carousel/embla/components/Plugins.ts:19](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Plugins.ts#L19)

#### Indexable

\[`key`: `string`\]: [`CreatePluginType`](#createplugintype)\<[`LoosePluginType`](#looseplugintype), \{ \}\>

## Type Aliases

### CreatePluginType

> **CreatePluginType**\<`TypeA`, `TypeB`\> = `TypeA` & `object`

Defined in: [src/plugins/carousel/embla/components/Plugins.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Plugins.ts#L9)

#### Type Declaration

##### destroy()

> **destroy**: () => `void`

###### Returns

`void`

##### init()

> **init**: (`embla`, `OptionsHandler`) => `void`

###### Parameters

###### embla

[`EmblaCarouselType`](EmblaCarousel/index.md#emblacarouseltype)

###### OptionsHandler

[`OptionsHandlerType`](OptionsHandler.md#optionshandlertype)

###### Returns

`void`

##### name

> **name**: `string`

##### options

> **options**: `Partial`\<[`CreateOptionsType`](Options.md#createoptionstype)\<`TypeB`\>\>

#### Type Parameters

##### TypeA

`TypeA` *extends* [`LoosePluginType`](#looseplugintype)

##### TypeB

`TypeB` *extends* [`LooseOptionsType`](Options.md#looseoptionstype)

***

### EmblaPluginType

> **EmblaPluginType** = [`EmblaPluginsType`](#emblapluginstype)\[keyof [`EmblaPluginsType`](#emblapluginstype)\]

Defined in: [src/plugins/carousel/embla/components/Plugins.ts:23](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Plugins.ts#L23)

***

### LoosePluginType

> **LoosePluginType** = `object`

Defined in: [src/plugins/carousel/embla/components/Plugins.ts:5](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/Plugins.ts#L5)

#### Index Signature

\[`key`: `string`\]: `unknown`
