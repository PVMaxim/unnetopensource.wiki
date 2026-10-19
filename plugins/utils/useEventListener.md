[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useEventListener

# plugins/utils/useEventListener

## Interfaces

### GeneralEventListener()

Defined in: [src/plugins/utils/useEventListener.ts:18](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L18)

#### Type Parameters

##### E

`E` = `Event`

> **GeneralEventListener**(`evt`): `void`

Defined in: [src/plugins/utils/useEventListener.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L19)

#### Parameters

##### evt

`E`

#### Returns

`void`

## Type Aliases

### DocumentEventName

> **DocumentEventName** = keyof `DocumentEventMap`

Defined in: [src/plugins/utils/useEventListener.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L16)

***

### WindowEventName

> **WindowEventName** = keyof `WindowEventMap`

Defined in: [src/plugins/utils/useEventListener.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L15)

## Functions

### useEventListener()

#### Call Signature

> **useEventListener**\<`E`\>(`event`, `listener`, `options?`): [`Fn`](datas.md#fn-1)

Defined in: [src/plugins/utils/useEventListener.ts:32](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L32)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 1: Omitted Window target

##### Type Parameters

###### E

`E` *extends* keyof `WindowEventMap`

##### Parameters

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`E`\>\>

###### listener

`MaybeRef`\<[`Arrayable`](datas.md#arrayable)\<(`this`, `ev`) => `any`\>\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

[`Fn`](datas.md#fn-1)

#### Call Signature

> **useEventListener**\<`E`\>(`target`, `event`, `listener`, `options?`): [`Fn`](datas.md#fn-1)

Defined in: [src/plugins/utils/useEventListener.ts:48](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L48)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 2: Explicitly Window target

##### Type Parameters

###### E

`E` *extends* keyof `WindowEventMap`

##### Parameters

###### target

`Window`

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`E`\>\>

###### listener

`MaybeRef`\<[`Arrayable`](datas.md#arrayable)\<(`this`, `ev`) => `any`\>\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

[`Fn`](datas.md#fn-1)

#### Call Signature

> **useEventListener**\<`E`\>(`target`, `event`, `listener`, `options?`): [`Fn`](datas.md#fn-1)

Defined in: [src/plugins/utils/useEventListener.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L65)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 3: Explicitly Document target

##### Type Parameters

###### E

`E` *extends* keyof `DocumentEventMap`

##### Parameters

###### target

`DocumentOrShadowRoot`

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`E`\>\>

###### listener

`MaybeRef`\<[`Arrayable`](datas.md#arrayable)\<(`this`, `ev`) => `any`\>\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

[`Fn`](datas.md#fn-1)

#### Call Signature

> **useEventListener**\<`E`\>(`target`, `event`, `listener`, `options?`): () => `void`

Defined in: [src/plugins/utils/useEventListener.ts:82](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L82)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 4: Explicitly HTMLElement target

##### Type Parameters

###### E

`E` *extends* keyof `HTMLElementEventMap`

##### Parameters

###### target

`MaybeRefOrGetter`\<`undefined` \| `null` \| [`Arrayable`](datas.md#arrayable)\<`HTMLElement`\>\>

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`E`\>\>

###### listener

`MaybeRef`\<(`this`, `ev`) => `any`\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

> (): `void`

###### Returns

`void`

#### Call Signature

> **useEventListener**\<`Names`, `EventType`\>(`target`, `event`, `listener`, `options?`): [`Fn`](datas.md#fn-1)

Defined in: [src/plugins/utils/useEventListener.ts:99](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L99)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 5: Custom event target with event type infer

##### Type Parameters

###### Names

`Names` *extends* `string`

###### EventType

`EventType` = `Event`

##### Parameters

###### target

`MaybeRefOrGetter`\<`undefined` \| `null` \| [`Arrayable`](datas.md#arrayable)\<`InferEventTarget`\<`Names`\>\>\>

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`Names`\>\>

###### listener

`MaybeRef`\<[`Arrayable`](datas.md#arrayable)\<[`GeneralEventListener`](#generaleventlistener)\<`EventType`\>\>\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

[`Fn`](datas.md#fn-1)

#### Call Signature

> **useEventListener**\<`EventType`\>(`target`, `event`, `listener`, `options?`): [`Fn`](datas.md#fn-1)

Defined in: [src/plugins/utils/useEventListener.ts:116](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useEventListener.ts#L116)

Register using addEventListener on mounted, and removeEventListener automatically on unmounted.

Overload 6: Custom event target fallback

##### Type Parameters

###### EventType

`EventType` = `Event`

##### Parameters

###### target

`MaybeRefOrGetter`\<`undefined` \| `null` \| [`Arrayable`](datas.md#arrayable)\<`EventTarget`\>\>

###### event

`MaybeRefOrGetter`\<[`Arrayable`](datas.md#arrayable)\<`string`\>\>

###### listener

`MaybeRef`\<[`Arrayable`](datas.md#arrayable)\<[`GeneralEventListener`](#generaleventlistener)\<`EventType`\>\>\>

###### options?

`MaybeRefOrGetter`\<`boolean` \| `AddEventListenerOptions`\>

##### Returns

[`Fn`](datas.md#fn-1)
