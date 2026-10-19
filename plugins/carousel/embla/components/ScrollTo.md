[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/ScrollTo

# plugins/carousel/embla/components/ScrollTo

## Type Aliases

### ScrollToType

> **ScrollToType** = `object`

Defined in: [src/plugins/carousel/embla/components/ScrollTo.ts:8](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/ScrollTo.ts#L8)

#### Properties

##### distance()

> **distance**: (`n`, `snap`) => `void`

Defined in: [src/plugins/carousel/embla/components/ScrollTo.ts:9](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/ScrollTo.ts#L9)

###### Parameters

###### n

`number`

###### snap

`boolean`

###### Returns

`void`

##### index()

> **index**: (`n`, `direction`) => `void`

Defined in: [src/plugins/carousel/embla/components/ScrollTo.ts:10](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/ScrollTo.ts#L10)

###### Parameters

###### n

`number`

###### direction

`number`

###### Returns

`void`

## Functions

### ScrollTo()

> **ScrollTo**(`animation`, `indexCurrent`, `indexPrevious`, `scrollBody`, `scrollTarget`, `targetVector`, `eventHandler`): [`ScrollToType`](#scrolltotype)

Defined in: [src/plugins/carousel/embla/components/ScrollTo.ts:13](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/carousel/embla/components/ScrollTo.ts#L13)

#### Parameters

##### animation

[`AnimationsType`](Animations.md#animationstype)

##### indexCurrent

[`CounterType`](Counter.md#countertype)

##### indexPrevious

[`CounterType`](Counter.md#countertype)

##### scrollBody

[`ScrollBodyType`](ScrollBody.md#scrollbodytype)

##### scrollTarget

[`ScrollTargetType`](ScrollTarget.md#scrolltargettype)

##### targetVector

[`Vector1DType`](Vector1d.md#vector1dtype)

##### eventHandler

[`EventHandlerType`](EventHandler.md#eventhandlertype)

#### Returns

[`ScrollToType`](#scrolltotype)
