[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/unrefElement

# plugins/utils/unrefElement

## Type Aliases

### MaybeComputedElementRef

> **MaybeComputedElementRef**\<`T`\> = `MaybeRefOrGetter`\<`T`\>

Defined in: [src/plugins/utils/unrefElement.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L6)

#### Type Parameters

##### T

`T` *extends* [`MaybeElement`](#maybeelement) = [`MaybeElement`](#maybeelement)

***

### MaybeElement

> **MaybeElement** = `HTMLElement` \| `SVGElement` \| [`VueInstance`](#vueinstance) \| `undefined` \| `null`

Defined in: [src/plugins/utils/unrefElement.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L7)

***

### MaybeElementRef

> **MaybeElementRef**\<`T`\> = `MaybeRef`\<`T`\>

Defined in: [src/plugins/utils/unrefElement.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L5)

#### Type Parameters

##### T

`T` *extends* [`MaybeElement`](#maybeelement) = [`MaybeElement`](#maybeelement)

***

### UnRefElementReturn

> **UnRefElementReturn**\<`T`\> = `T` *extends* [`VueInstance`](#vueinstance) ? `Exclude`\<[`MaybeElement`](#maybeelement), [`VueInstance`](#vueinstance)\> : `T` \| `undefined`

Defined in: [src/plugins/utils/unrefElement.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L9)

#### Type Parameters

##### T

`T` *extends* [`MaybeElement`](#maybeelement) = [`MaybeElement`](#maybeelement)

***

### VueInstance

> **VueInstance** = `ComponentPublicInstance`

Defined in: [src/plugins/utils/unrefElement.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L4)

## Functions

### unrefElement()

> **unrefElement**\<`T`\>(`elRef`): [`UnRefElementReturn`](#unrefelementreturn)\<`T`\>

Defined in: [src/plugins/utils/unrefElement.ts:16](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/unrefElement.ts#L16)

Get the dom element of a ref of element or Vue component instance

#### Type Parameters

##### T

`T` *extends* [`MaybeElement`](#maybeelement)

#### Parameters

##### elRef

[`MaybeComputedElementRef`](#maybecomputedelementref)\<`T`\>

#### Returns

[`UnRefElementReturn`](#unrefelementreturn)\<`T`\>
