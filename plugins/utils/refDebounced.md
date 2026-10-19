[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/refDebounced

# plugins/utils/refDebounced

## Functions

### refDebounced()

> **refDebounced**\<`T`\>(`value`, `ms`, `options`): `Readonly`\<`Ref`\<`T`\>\>

Defined in: [src/plugins/utils/refDebounced.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/refDebounced.ts#L11)

Debounce updates of a ref.

#### Type Parameters

##### T

`T`

#### Parameters

##### value

`Ref`\<`T`\>

##### ms

`MaybeRefOrGetter`\<`number`\> = `200`

##### options

[`DebounceFilterOptions`](datas.md#debouncefilteroptions) = `{}`

#### Returns

`Readonly`\<`Ref`\<`T`\>\>

A new debounced ref.

## References

### debouncedRef

Renames and re-exports [refDebounced](#refdebounced)

***

### useDebounce

Renames and re-exports [refDebounced](#refdebounced)
