[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/useAsyncState

# plugins/utils/useAsyncState

## Interfaces

### UseAsyncStateOptions

Defined in: [src/plugins/utils/useAsyncState.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L17)

#### Type Parameters

##### Shallow

`Shallow` *extends* `boolean`

##### D

`D` = `any`

#### Properties

##### delay?

> `optional` **delay**: `number`

Defined in: [src/plugins/utils/useAsyncState.ts:23](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L23)

Delay for executing the promise. In milliseconds.

###### Default

```ts
0
```

##### immediate?

> `optional` **immediate**: `boolean`

Defined in: [src/plugins/utils/useAsyncState.ts:33](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L33)

Execute the promise right after the function is invoked.
Will apply the delay if any.

When set to false, you will need to execute it manually.

###### Default

```ts
true
```

##### onError()?

> `optional` **onError**: (`e`) => `void`

Defined in: [src/plugins/utils/useAsyncState.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L38)

Callback when error is caught.

###### Parameters

###### e

`unknown`

###### Returns

`void`

##### onSuccess()?

> `optional` **onSuccess**: (`data`) => `void`

Defined in: [src/plugins/utils/useAsyncState.ts:44](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L44)

Callback when success is caught.

###### Parameters

###### data

`D`

###### Returns

`void`

##### resetOnExecute?

> `optional` **resetOnExecute**: `boolean`

Defined in: [src/plugins/utils/useAsyncState.ts:55](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L55)

Sets the state to initialState before executing the promise.

This can be useful when calling the execute function more than once (for
example, to refresh data). When set to false, the current state remains
unchanged until the promise resolves.

###### Default

```ts
true
```

##### shallow?

> `optional` **shallow**: `Shallow`

Defined in: [src/plugins/utils/useAsyncState.ts:62](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L62)

Use shallowRef.

###### Default

```ts
true
```

##### throwError?

> `optional` **throwError**: `boolean`

Defined in: [src/plugins/utils/useAsyncState.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L69)

An error is thrown when executing the execute function

###### Default

```ts
false
```

***

### UseAsyncStateReturnBase

Defined in: [src/plugins/utils/useAsyncState.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L5)

#### Type Parameters

##### Data

`Data`

##### Params

`Params` *extends* `any`[]

##### Shallow

`Shallow` *extends* `boolean`

#### Properties

##### error

> **error**: `Ref`\<`unknown`\>

Defined in: [src/plugins/utils/useAsyncState.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L9)

##### execute()

> **execute**: (`delay?`, ...`args`) => `Promise`\<`Data`\>

Defined in: [src/plugins/utils/useAsyncState.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L10)

###### Parameters

###### delay?

`number`

###### args?

...`Params`

###### Returns

`Promise`\<`Data`\>

##### isLoading

> **isLoading**: `Ref`\<`boolean`\>

Defined in: [src/plugins/utils/useAsyncState.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L8)

##### isReady

> **isReady**: `Ref`\<`boolean`\>

Defined in: [src/plugins/utils/useAsyncState.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L7)

##### state

> **state**: `Shallow` *extends* `true` ? `Ref`\<`Data`, `Data`\> : `Ref`\<`UnwrapRef`\<`Data`\>, `UnwrapRef`\<`Data`\>\>

Defined in: [src/plugins/utils/useAsyncState.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L6)

## Type Aliases

### UseAsyncStateReturn

> **UseAsyncStateReturn**\<`Data`, `Params`, `Shallow`\> = [`UseAsyncStateReturnBase`](#useasyncstatereturnbase)\<`Data`, `Params`, `Shallow`\> & `PromiseLike`\<[`UseAsyncStateReturnBase`](#useasyncstatereturnbase)\<`Data`, `Params`, `Shallow`\>\>

Defined in: [src/plugins/utils/useAsyncState.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L13)

#### Type Parameters

##### Data

`Data`

##### Params

`Params` *extends* `any`[]

##### Shallow

`Shallow` *extends* `boolean`

## Functions

### useAsyncState()

> **useAsyncState**\<`Data`, `Params`, `Shallow`\>(`promise`, `initialState`, `options?`): [`UseAsyncStateReturn`](#useasyncstatereturn)\<`Data`, `Params`, `Shallow`\>

Defined in: [src/plugins/utils/useAsyncState.ts:81](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/useAsyncState.ts#L81)

Reactive async state. Will not block your setup function and will trigger changes once
the promise is ready.

#### Type Parameters

##### Data

`Data`

##### Params

`Params` *extends* `any`[] = `any`[]

##### Shallow

`Shallow` *extends* `boolean` = `true`

#### Parameters

##### promise

The promise / async function to be resolved

`Promise`\<`Data`\> | (...`args`) => `Promise`\<`Data`\>

##### initialState

`Data`

The initial state, used until the first evaluation finishes

##### options?

[`UseAsyncStateOptions`](#useasyncstateoptions)\<`Shallow`, `Data`\>

#### Returns

[`UseAsyncStateReturn`](#useasyncstatereturn)\<`Data`, `Params`, `Shallow`\>

#### See

https://vueuse.org/useAsyncState
