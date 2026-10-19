[**united-noncustodial-front**](../../../index.md)

***

[united-noncustodial-front](../../../index.md) / plugins/qrcode-reader/misc/util

# plugins/qrcode-reader/misc/util

## Functions

### assert()

> **assert**(`condition`, `failureMessage?`): `asserts condition`

Defined in: [src/plugins/qrcode-reader/misc/util.ts:43](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/util.ts#L43)

Throws an error if the `condition` in the first argument is `false`.
This function is useful to make assumptions explicit. For example,
let's say we have a variable

    const value : string | undefined = ...

but from the context we know that it can actually never be `undefined`.
We can access attributes of `value` with

    value?.length

but if the assumption is actually broken, we can a silent error.
In contrast, with

    assert(value !== undefined, 'reason why we assume value always defined')
    value.length // no type error

We make the assumption explicit and force a laud error. Also the type
check can narrow the type of `value` to `string` after the `assert` and we
can access properties without type error.

#### Parameters

##### condition

`boolean`

##### failureMessage?

`string`

#### Returns

`asserts condition`

***

### assertNever()

> **assertNever**(`_witness`): `never`

Defined in: [src/plugins/qrcode-reader/misc/util.ts:49](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/util.ts#L49)

#### Parameters

##### \_witness

`never`

#### Returns

`never`

***

### idempotent()

> **idempotent**\<`T`\>(`action`): (...`args`) => `undefined` \| `T`

Defined in: [src/plugins/qrcode-reader/misc/util.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/qrcode-reader/misc/util.ts#L5)

Takes a function `action` and returns a new function, that behaves
like action but when called a second time does nothing.

#### Type Parameters

##### T

`T`

#### Parameters

##### action

(`x`) => `T`

#### Returns

> (...`args`): `undefined` \| `T`

##### Parameters

###### args

...`any`[]

##### Returns

`undefined` \| `T`
