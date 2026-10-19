[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useDebounceFn

# plugins/utils/useDebounceFn

## Functions

### useDebounceFn()

> **useDebounceFn**\<`T`\>(`fn`, `ms`, `options`): [`PromisifyFn`](datas.md#promisifyfn)\<`T`\>

Defined in: [src/plugins/utils/useDebounceFn.ts:15](https://github.com/unitednetwork-wallet/United-Network-Wallet/blob/main/src/plugins/utils/useDebounceFn.ts#L15)

Debounce execution of a function.

#### Type Parameters

##### T

`T` *extends* [`FunctionArgs`](datas.md#functionargs)

#### Parameters

##### fn

`T`

A function to be executed after delay milliseconds debounced.

##### ms

`MaybeRefOrGetter`\<`number`\> = `200`

A zero-or-greater delay in milliseconds. For event callbacks, values around 100 or 250 (or even higher) are most useful.

##### options

[`DebounceFilterOptions`](datas.md#debouncefilteroptions) = `{}`

Options

#### Returns

[`PromisifyFn`](datas.md#promisifyfn)\<`T`\>

A new, debounce, function.

#### See

https://vueuse.org/useDebounceFn
