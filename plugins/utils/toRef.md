[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/toRef

# plugins/utils/toRef

## Variables

### ~~resolveRef()~~

> `const` **resolveRef**: \{\<`T`\>(`r`): `Readonly`\<`Ref`\<`T`\>\>; \<`T`\>(`r`): `ComputedRef`\<`T`\>; \<`T`\>(`r`): `Ref`\<`T`\>; \<`T`\>(`r`): `Ref`\<`T`\>; \<`T`, `K`\>(`object`, `key`): `ToRef`\<`T`\[`K`\]\>; \<`T`, `K`\>(`object`, `key`, `defaultValue`): `ToRef`\<`Exclude`\<`T`\[`K`\], `undefined`\>\>; \} = `toRef`

Defined in: [src/plugins/utils/toRef.ts:28](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L28)

#### Call Signature

> \<`T`\>(`r`): `Readonly`\<`Ref`\<`T`\>\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

() => `T`

##### Returns

`Readonly`\<`Ref`\<`T`\>\>

#### Call Signature

> \<`T`\>(`r`): `ComputedRef`\<`T`\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`ComputedRef`\<`T`\>

##### Returns

`ComputedRef`\<`T`\>

#### Call Signature

> \<`T`\>(`r`): `Ref`\<`T`\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`MaybeRefOrGetter`\<`T`\>

##### Returns

`Ref`\<`T`\>

#### Call Signature

> \<`T`\>(`r`): `Ref`\<`T`\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`T`

##### Returns

`Ref`\<`T`\>

#### Call Signature

> \<`T`, `K`\>(`object`, `key`): `ToRef`\<`T`\[`K`\]\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T` *extends* `object`

###### K

`K` *extends* `string` \| `number` \| `symbol`

##### Parameters

###### object

`T`

###### key

`K`

##### Returns

`ToRef`\<`T`\[`K`\]\>

#### Call Signature

> \<`T`, `K`\>(`object`, `key`, `defaultValue`): `ToRef`\<`Exclude`\<`T`\[`K`\], `undefined`\>\>

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T` *extends* `object`

###### K

`K` *extends* `string` \| `number` \| `symbol`

##### Parameters

###### object

`T`

###### key

`K`

###### defaultValue

`T`\[`K`\]

##### Returns

`ToRef`\<`Exclude`\<`T`\[`K`\], `undefined`\>\>

#### Deprecated

use `toRef` instead

## Functions

### toRef()

#### Call Signature

> **toRef**\<`T`\>(`r`): `Readonly`\<`Ref`\<`T`\>\>

Defined in: [src/plugins/utils/toRef.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L10)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

() => `T`

##### Returns

`Readonly`\<`Ref`\<`T`\>\>

#### Call Signature

> **toRef**\<`T`\>(`r`): `ComputedRef`\<`T`\>

Defined in: [src/plugins/utils/toRef.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L11)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`ComputedRef`\<`T`\>

##### Returns

`ComputedRef`\<`T`\>

#### Call Signature

> **toRef**\<`T`\>(`r`): `Ref`\<`T`\>

Defined in: [src/plugins/utils/toRef.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L12)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`MaybeRefOrGetter`\<`T`\>

##### Returns

`Ref`\<`T`\>

#### Call Signature

> **toRef**\<`T`\>(`r`): `Ref`\<`T`\>

Defined in: [src/plugins/utils/toRef.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L13)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`T`

##### Returns

`Ref`\<`T`\>

#### Call Signature

> **toRef**\<`T`, `K`\>(`object`, `key`): `ToRef`\<`T`\[`K`\]\>

Defined in: [src/plugins/utils/toRef.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L14)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T` *extends* `object`

###### K

`K` *extends* `string` \| `number` \| `symbol`

##### Parameters

###### object

`T`

###### key

`K`

##### Returns

`ToRef`\<`T`\[`K`\]\>

#### Call Signature

> **toRef**\<`T`, `K`\>(`object`, `key`, `defaultValue`): `ToRef`\<`Exclude`\<`T`\[`K`\], `undefined`\>\>

Defined in: [src/plugins/utils/toRef.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/toRef.ts#L15)

Normalize value/ref/getter to `ref` or `computed`.

##### Type Parameters

###### T

`T` *extends* `object`

###### K

`K` *extends* `string` \| `number` \| `symbol`

##### Parameters

###### object

`T`

###### key

`K`

###### defaultValue

`T`\[`K`\]

##### Returns

`ToRef`\<`Exclude`\<`T`\[`K`\], `undefined`\>\>
