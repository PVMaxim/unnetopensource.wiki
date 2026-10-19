[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useIntervalFn

# plugins/utils/useIntervalFn

## Interfaces

### UseIntervalFnOptions

Defined in: [src/plugins/utils/useIntervalFn.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useIntervalFn.ts#L6)

#### Properties

##### immediate?

> `optional` **immediate**: `boolean`

Defined in: [src/plugins/utils/useIntervalFn.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useIntervalFn.ts#L12)

Start the timer immediately

###### Default

```ts
true
```

##### immediateCallback?

> `optional` **immediateCallback**: `boolean`

Defined in: [src/plugins/utils/useIntervalFn.ts:19](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useIntervalFn.ts#L19)

Execute the callback immediately after calling `resume`

###### Default

```ts
false
```

## Type Aliases

### UseIntervalFnReturn

> **UseIntervalFnReturn** = [`Pausable`](datas.md#pausable)

Defined in: [src/plugins/utils/useIntervalFn.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useIntervalFn.ts#L22)

## Functions

### useIntervalFn()

> **useIntervalFn**(`cb`, `interval`, `options`): [`Pausable`](datas.md#pausable)

Defined in: [src/plugins/utils/useIntervalFn.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useIntervalFn.ts#L31)

Wrapper for `setInterval` with controls

#### Parameters

##### cb

[`Fn`](datas.md#fn-1)

##### interval

`MaybeRefOrGetter`\<`number`\> = `1000`

##### options

[`UseIntervalFnOptions`](#useintervalfnoptions) = `{}`

#### Returns

[`Pausable`](datas.md#pausable)
