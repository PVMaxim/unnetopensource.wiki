[**united-noncustodial-front**](../../../../index.md)

***

[united-noncustodial-front](../../../../index.md) / plugins/carousel/embla/components/DragTracker

# plugins/carousel/embla/components/DragTracker

## Type Aliases

### DragTrackerType

> **DragTrackerType** = `object`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L7)

#### Properties

##### pointerDown()

> **pointerDown**: (`evt`) => `number`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L8)

###### Parameters

###### evt

[`PointerEventType`](#pointereventtype)

###### Returns

`number`

##### pointerMove()

> **pointerMove**: (`evt`) => `number`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L9)

###### Parameters

###### evt

[`PointerEventType`](#pointereventtype)

###### Returns

`number`

##### pointerUp()

> **pointerUp**: (`evt`) => `number`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L10)

###### Parameters

###### evt

[`PointerEventType`](#pointereventtype)

###### Returns

`number`

##### readPoint()

> **readPoint**: (`evt`, `evtAxis?`) => `number`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L11)

###### Parameters

###### evt

[`PointerEventType`](#pointereventtype)

###### evtAxis?

[`AxisOptionType`](Axis.md#axisoptiontype)

###### Returns

`number`

***

### PointerEventType

> **PointerEventType** = `TouchEvent` \| `MouseEvent`

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L5)

## Functions

### DragTracker()

> **DragTracker**(`axis`, `ownerWindow`): [`DragTrackerType`](#dragtrackertype)

Defined in: [src/plugins/carousel/embla/components/DragTracker.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/carousel/embla/components/DragTracker.ts#L14)

#### Parameters

##### axis

[`AxisType`](Axis.md#axistype)

##### ownerWindow

[`WindowType`](utils.md#windowtype)

#### Returns

[`DragTrackerType`](#dragtrackertype)
