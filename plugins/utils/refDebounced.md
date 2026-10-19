[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/refDebounced

# plugins/utils/refDebounced

## Functions

### refDebounced()

> **refDebounced**\<`T`\>(`value`, `ms`, `options`): `Readonly`\<`Ref`\<`T`\>\>

Defined in: [src/plugins/utils/refDebounced.ts:11](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/refDebounced.ts#L11)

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
