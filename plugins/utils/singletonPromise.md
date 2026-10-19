[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/singletonPromise

# plugins/utils/singletonPromise

## Interfaces

### SingletonPromiseReturn()

Defined in: [src/plugins/utils/singletonPromise.ts:1](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/singletonPromise.ts#L1)

#### Type Parameters

##### T

`T`

> **SingletonPromiseReturn**(): `Promise`\<`T`\>

Defined in: [src/plugins/utils/singletonPromise.ts:2](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/singletonPromise.ts#L2)

#### Returns

`Promise`\<`T`\>

#### Properties

##### reset()

> **reset**: () => `Promise`\<`void`\>

Defined in: [src/plugins/utils/singletonPromise.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/singletonPromise.ts#L7)

Reset current staled promise.
await it to have proper shutdown.

###### Returns

`Promise`\<`void`\>

## Functions

### createSingletonPromise()

> **createSingletonPromise**\<`T`\>(`fn`): [`SingletonPromiseReturn`](#singletonpromisereturn)\<`T`\>

Defined in: [src/plugins/utils/singletonPromise.ts:22](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/singletonPromise.ts#L22)

Create singleton promise function

#### Type Parameters

##### T

`T`

#### Parameters

##### fn

() => `Promise`\<`T`\>

#### Returns

[`SingletonPromiseReturn`](#singletonpromisereturn)\<`T`\>

#### Example

```
const promise = createSingletonPromise(async () => { ... })

await promise()
await promise() // all of them will be bind to a single promise instance
await promise() // and be resolved together
```

***

### invoke()

> **invoke**\<`T`\>(`fn`): `T`

Defined in: [src/plugins/utils/singletonPromise.ts:40](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/singletonPromise.ts#L40)

#### Type Parameters

##### T

`T`

#### Parameters

##### fn

() => `T`

#### Returns

`T`
