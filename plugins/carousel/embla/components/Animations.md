[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/Animations

# plugins/carousel/embla/components/Animations

## Type Aliases

### AnimationsRenderType()

> **AnimationsRenderType** = (`engine`, `alpha`) => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L6)

#### Parameters

##### engine

[`EngineType`](Engine.md#enginetype)

##### alpha

`number`

#### Returns

`void`

***

### AnimationsType

> **AnimationsType** = `object`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L8)

#### Properties

##### destroy()

> **destroy**: () => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L10)

###### Returns

`void`

##### init()

> **init**: () => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L9)

###### Returns

`void`

##### render()

> **render**: (`alpha`) => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L14)

###### Parameters

###### alpha

`number`

###### Returns

`void`

##### start()

> **start**: () => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L11)

###### Returns

`void`

##### stop()

> **stop**: () => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L12)

###### Returns

`void`

##### update()

> **update**: () => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L13)

###### Returns

`void`

***

### AnimationsUpdateType()

> **AnimationsUpdateType** = (`engine`) => `void`

Defined in: [src/plugins/carousel/embla/components/Animations.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L5)

#### Parameters

##### engine

[`EngineType`](Engine.md#enginetype)

#### Returns

`void`

## Functions

### Animations()

> **Animations**(`ownerDocument`, `ownerWindow`, `update`, `render`): [`AnimationsType`](#animationstype)

Defined in: [src/plugins/carousel/embla/components/Animations.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/Animations.ts#L17)

#### Parameters

##### ownerDocument

`Document`

##### ownerWindow

[`WindowType`](utils.md#windowtype)

##### update

() => `void`

##### render

(`alpha`) => `void`

#### Returns

[`AnimationsType`](#animationstype)
