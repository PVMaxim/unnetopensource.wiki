[**united-noncustodial-front**](../../index.md)

***

[united-noncustodial-front](../../index.md) / plugins/utils/datas

# plugins/utils/datas

## Interfaces

### ConfigurableNavigator

Defined in: [src/plugins/utils/datas.ts:34](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L34)

#### Extended by

- [`UsePermissionOptions`](usePermission.md#usepermissionoptions)
- [`UseVibrateOptions`](useVibrate.md#usevibrateoptions)

#### Properties

##### navigator?

> `optional` **navigator**: `Navigator`

Defined in: [src/plugins/utils/datas.ts:38](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L38)

***

### DebounceFilterOptions

Defined in: [src/plugins/utils/datas.ts:41](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L41)

#### Properties

##### maxWait?

> `optional` **maxWait**: `MaybeRefOrGetter`\<`number`\>

Defined in: [src/plugins/utils/datas.ts:46](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L46)

The maximum time allowed to be delayed before it's invoked.
In milliseconds.

##### rejectOnCancel?

> `optional` **rejectOnCancel**: `boolean`

Defined in: [src/plugins/utils/datas.ts:53](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L53)

Whether to reject the last call if it's been cancel.

###### Default

```ts
false
```

***

### FunctionWrapperOptions

Defined in: [src/plugins/utils/datas.ts:56](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L56)

#### Type Parameters

##### Args

`Args` *extends* `any`[] = `any`[]

##### This

`This` = `any`

#### Properties

##### args

> **args**: `Args`

Defined in: [src/plugins/utils/datas.ts:58](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L58)

##### fn

> **fn**: [`FunctionArgs`](#functionargs)\<`Args`, `This`\>

Defined in: [src/plugins/utils/datas.ts:57](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L57)

##### thisArg

> **thisArg**: `This`

Defined in: [src/plugins/utils/datas.ts:59](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L59)

***

### Pausable

Defined in: [src/plugins/utils/datas.ts:17](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L17)

#### Properties

##### isActive

> `readonly` **isActive**: `Readonly`\<`ShallowRef`\<`boolean`\>\>

Defined in: [src/plugins/utils/datas.ts:21](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L21)

A ref indicate whether a pausable instance is active

##### pause

> **pause**: [`Fn`](#fn-1)

Defined in: [src/plugins/utils/datas.ts:26](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L26)

Temporary pause the effect from executing

##### resume

> **resume**: [`Fn`](#fn-1)

Defined in: [src/plugins/utils/datas.ts:31](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L31)

Resume the effects

***

### UntilArrayInstance

Defined in: [src/plugins/utils/datas.ts:130](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L130)

#### Extends

- [`UntilBaseInstance`](#untilbaseinstance)\<`T`\>

#### Type Parameters

##### T

`T`

#### Properties

##### changed()

> **changed**: (`options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L126)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`changed`](#changed-1)

##### changedTimes()

> **changedTimes**: (`n?`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L127)

###### Parameters

###### n?

`number`

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`changedTimes`](#changedtimes-1)

##### not

> `readonly` **not**: [`UntilArrayInstance`](#untilarrayinstance)\<`T`\>

Defined in: [src/plugins/utils/datas.ts:131](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L131)

##### toContains()

> **toContains**: (`value`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:133](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L133)

###### Parameters

###### value

`MaybeRefOrGetter`\<[`ElementOf`](#elementof)\<[`ShallowUnwrapRef`](#shallowunwrapref)\<`T`\>\>\>

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

##### toMatch

> **toMatch**: \<`U`\>(`condition`, `options?`) => `Promise`\<`U`\> & (`condition`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L119)

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`toMatch`](#tomatch-1)

***

### UntilBaseInstance

Defined in: [src/plugins/utils/datas.ts:118](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L118)

#### Extended by

- [`UntilValueInstance`](#untilvalueinstance)
- [`UntilArrayInstance`](#untilarrayinstance)

#### Type Parameters

##### T

`T`

##### Not

`Not` *extends* `boolean` = `false`

#### Properties

##### changed()

> **changed**: (`options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L126)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

##### changedTimes()

> **changedTimes**: (`n?`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L127)

###### Parameters

###### n?

`number`

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

##### toMatch

> **toMatch**: \<`U`\>(`condition`, `options?`) => `Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `U`\>\> : `Promise`\<`U`\> & (`condition`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L119)

***

### UntilToMatchOptions

Defined in: [src/plugins/utils/datas.ts:87](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L87)

Promised one-time watch for changes

#### See

https://vueuse.org/until

#### Example

```
const { count } = useCounter()

await until(count).toMatch(v => v > 7)

alert('Counter is now larger than 7!')
```

#### Properties

##### deep?

> `optional` **deep**: `number` \| `boolean`

Defined in: [src/plugins/utils/datas.ts:115](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L115)

`deep` option for internal watch

###### Default

```ts
'false'
```

##### flush?

> `optional` **flush**: `"post"` \| `"pre"` \| `"sync"`

Defined in: [src/plugins/utils/datas.ts:108](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L108)

`flush` option for internal watch

###### Default

```ts
'sync'
```

##### throwOnTimeout?

> `optional` **throwOnTimeout**: `boolean`

Defined in: [src/plugins/utils/datas.ts:101](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L101)

Reject the promise when timeout

###### Default

```ts
false
```

##### timeout?

> `optional` **timeout**: `number`

Defined in: [src/plugins/utils/datas.ts:94](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L94)

Milliseconds timeout for promise to resolve/reject if the when condition does not meet.
0 for never timed out

###### Default

```ts
0
```

***

### UntilValueInstance

Defined in: [src/plugins/utils/datas.ts:65](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L65)

#### Extends

- [`UntilBaseInstance`](#untilbaseinstance)\<`T`, `Not`\>

#### Type Parameters

##### T

`T`

##### Not

`Not` *extends* `boolean` = `false`

#### Properties

##### changed()

> **changed**: (`options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:126](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L126)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`changed`](#changed-1)

##### changedTimes()

> **changedTimes**: (`n?`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:127](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L127)

###### Parameters

###### n?

`number`

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`changedTimes`](#changedtimes-1)

##### not

> `readonly` **not**: [`UntilValueInstance`](#untilvalueinstance)\<`T`, `Not` *extends* `true` ? `false` : `true`\>

Defined in: [src/plugins/utils/datas.ts:66](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L66)

##### toBe()

> **toBe**: \<`P`\>(`value`, `options?`) => `Not` *extends* `true` ? `Promise`\<`T`\> : `Promise`\<`P`\>

Defined in: [src/plugins/utils/datas.ts:68](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L68)

###### Type Parameters

###### P

`P` = `T`

###### Parameters

###### value

`MaybeRefOrGetter`\<`P`\>

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Not` *extends* `true` ? `Promise`\<`T`\> : `Promise`\<`P`\>

##### toBeNaN()

> **toBeNaN**: (`options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:72](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L72)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Promise`\<`T`\>

##### toBeNull()

> **toBeNull**: (`options?`) => `Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `null`\>\> : `Promise`\<`null`\>

Defined in: [src/plugins/utils/datas.ts:70](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L70)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `null`\>\> : `Promise`\<`null`\>

##### toBeTruthy()

> **toBeTruthy**: (`options?`) => `Not` *extends* `true` ? `Promise`\<`T` & `Falsy`\> : `Promise`\<`Exclude`\<`T`, `Falsy`\>\>

Defined in: [src/plugins/utils/datas.ts:69](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L69)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Not` *extends* `true` ? `Promise`\<`T` & `Falsy`\> : `Promise`\<`Exclude`\<`T`, `Falsy`\>\>

##### toBeUndefined()

> **toBeUndefined**: (`options?`) => `Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `undefined`\>\> : `Promise`\<`undefined`\>

Defined in: [src/plugins/utils/datas.ts:71](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L71)

###### Parameters

###### options?

[`UntilToMatchOptions`](#untiltomatchoptions)

###### Returns

`Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `undefined`\>\> : `Promise`\<`undefined`\>

##### toMatch

> **toMatch**: \<`U`\>(`condition`, `options?`) => `Not` *extends* `true` ? `Promise`\<`Exclude`\<`T`, `U`\>\> : `Promise`\<`U`\> & (`condition`, `options?`) => `Promise`\<`T`\>

Defined in: [src/plugins/utils/datas.ts:119](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L119)

###### Inherited from

[`UntilBaseInstance`](#untilbaseinstance).[`toMatch`](#tomatch-1)

## Type Aliases

### AnyFn()

> **AnyFn** = (...`args`) => `any`

Defined in: [src/plugins/utils/datas.ts:11](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L11)

#### Parameters

##### args

...`any`[]

#### Returns

`any`

***

### ArgumentsType

> **ArgumentsType**\<`T`\> = `T` *extends* (...`args`) => `any` ? `U` : `never`

Defined in: [src/plugins/utils/datas.ts:12](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L12)

#### Type Parameters

##### T

`T`

***

### Arrayable

> **Arrayable**\<`T`\> = `T`[] \| `T`

Defined in: [src/plugins/utils/datas.ts:10](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L10)

#### Type Parameters

##### T

`T`

***

### ElementOf

> **ElementOf**\<`T`\> = `T` *extends* infer E[] ? `E` : `never`

Defined in: [src/plugins/utils/datas.ts:62](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L62)

#### Type Parameters

##### T

`T`

***

### EventFilter()

> **EventFilter**\<`Args`, `This`, `Invoke`\> = (`invoke`, `options`) => `ReturnType`\<`Invoke`\> \| [`Promisify`](#promisify)\<`ReturnType`\<`Invoke`\>\>

Defined in: [src/plugins/utils/datas.ts:290](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L290)

#### Type Parameters

##### Args

`Args` *extends* `any`[] = `any`[]

##### This

`This` = `any`

##### Invoke

`Invoke` *extends* [`AnyFn`](#anyfn) = [`AnyFn`](#anyfn)

#### Parameters

##### invoke

`Invoke`

##### options

[`FunctionWrapperOptions`](#functionwrapperoptions)\<`Args`, `This`\>

#### Returns

`ReturnType`\<`Invoke`\> \| [`Promisify`](#promisify)\<`ReturnType`\<`Invoke`\>\>

***

### Fn()

> **Fn** = () => `void`

Defined in: [src/plugins/utils/datas.ts:9](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L9)

#### Returns

`void`

***

### FunctionArgs()

> **FunctionArgs**\<`Args`, `Return`\> = (...`args`) => `Return`

Defined in: [src/plugins/utils/datas.ts:14](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L14)

#### Type Parameters

##### Args

`Args` *extends* `any`[] = `any`[]

##### Return

`Return` = `void`

#### Parameters

##### args

...`Args`

#### Returns

`Return`

***

### Promisify

> **Promisify**\<`T`\> = `Promise`\<`Awaited`\<`T`\>\>

Defined in: [src/plugins/utils/datas.ts:13](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L13)

#### Type Parameters

##### T

`T`

***

### PromisifyFn()

> **PromisifyFn**\<`T`\> = (...`args`) => [`Promisify`](#promisify)\<`ReturnType`\<`T`\>\>

Defined in: [src/plugins/utils/datas.ts:15](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L15)

#### Type Parameters

##### T

`T` *extends* [`AnyFn`](#anyfn)

#### Parameters

##### args

...[`ArgumentsType`](#argumentstype)\<`T`\>

#### Returns

[`Promisify`](#promisify)\<`ReturnType`\<`T`\>\>

***

### ShallowUnwrapRef

> **ShallowUnwrapRef**\<`T`\> = `T` *extends* `Ref`\<infer P\> ? `P` : `T`

Defined in: [src/plugins/utils/datas.ts:63](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L63)

#### Type Parameters

##### T

`T`

## Variables

### defaultDocument

> `const` **defaultDocument**: `undefined` \| `Document`

Defined in: [src/plugins/utils/datas.ts:5](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L5)

***

### defaultLocation

> `const` **defaultLocation**: `undefined` \| `Location`

Defined in: [src/plugins/utils/datas.ts:7](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L7)

***

### defaultNavigator

> `const` **defaultNavigator**: `undefined` \| `Navigator`

Defined in: [src/plugins/utils/datas.ts:6](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L6)

***

### defaultWindow

> `const` **defaultWindow**: `undefined` \| `Window` & *typeof* `globalThis`

Defined in: [src/plugins/utils/datas.ts:4](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L4)

***

### isClient

> `const` **isClient**: `boolean`

Defined in: [src/plugins/utils/datas.ts:3](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L3)

## Functions

### createFilterWrapper()

> **createFilterWrapper**\<`T`\>(`filter`, `fn`): (`this`, ...`args`) => `Promise`\<`Awaited`\<`ReturnType`\<`T`\>\>\>

Defined in: [src/plugins/utils/datas.ts:301](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L301)

#### Type Parameters

##### T

`T` *extends* [`AnyFn`](#anyfn)

#### Parameters

##### filter

[`EventFilter`](#eventfilter)

##### fn

`T`

#### Returns

> (`this`, ...`args`): `Promise`\<`Awaited`\<`ReturnType`\<`T`\>\>\>

##### Parameters

###### this

`any`

###### args

...[`ArgumentsType`](#argumentstype)\<`T`\>

##### Returns

`Promise`\<`Awaited`\<`ReturnType`\<`T`\>\>\>

***

### debounceFilter()

> **debounceFilter**(`ms`, `options`): [`EventFilter`](#eventfilter)\<`any`[], `any`, [`AnyFn`](#anyfn)\>

Defined in: [src/plugins/utils/datas.ts:317](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L317)

Create an EventFilter that debounce the events

#### Parameters

##### ms

`MaybeRefOrGetter`\<`number`\>

##### options

[`DebounceFilterOptions`](#debouncefilteroptions) = `{}`

#### Returns

[`EventFilter`](#eventfilter)\<`any`[], `any`, [`AnyFn`](#anyfn)\>

***

### isObject()

> **isObject**(`val`): `val is object`

Defined in: [src/plugins/utils/datas.ts:298](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L298)

#### Parameters

##### val

`any`

#### Returns

`val is object`

***

### noop()

> **noop**(): `void`

Defined in: [src/plugins/utils/datas.ts:8](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L8)

#### Returns

`void`

***

### promiseTimeout()

> **promiseTimeout**(`ms`, `throwOnTimeout`, `reason`): `Promise`\<`void`\>

Defined in: [src/plugins/utils/datas.ts:371](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L371)

#### Parameters

##### ms

`number`

##### throwOnTimeout

`boolean` = `false`

##### reason

`string` = `'Timeout'`

#### Returns

`Promise`\<`void`\>

***

### toArray()

> **toArray**\<`T`\>(`value`): `T` *extends* readonly `any`[] ? `T`\<`T`\> : \[`T`\]

Defined in: [src/plugins/utils/datas.ts:295](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L295)

#### Type Parameters

##### T

`T`

#### Parameters

##### value

`T`

#### Returns

`T` *extends* readonly `any`[] ? `T`\<`T`\> : \[`T`\]

***

### tryOnScopeDispose()

> **tryOnScopeDispose**(`fn`): `boolean`

Defined in: [src/plugins/utils/datas.ts:384](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L384)

#### Parameters

##### fn

[`Fn`](#fn-1)

#### Returns

`boolean`

***

### until()

#### Call Signature

> **until**\<`T`\>(`r`): [`UntilArrayInstance`](#untilarrayinstance)\<`T`\>

Defined in: [src/plugins/utils/datas.ts:284](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L284)

##### Type Parameters

###### T

`T` *extends* `unknown`[]

##### Parameters

###### r

`T` | `Ref`\<`T`, `any`\> | `ComputedRef`\<`T`\> | () => `T` | `Ref`\<`T`, `T`\> | `ShallowRef`\<`T`, `T`\> | `WritableComputedRef`\<`T`, `T`\> | () => `T`

##### Returns

[`UntilArrayInstance`](#untilarrayinstance)\<`T`\>

#### Call Signature

> **until**\<`T`\>(`r`): [`UntilValueInstance`](#untilvalueinstance)\<`T`\>

Defined in: [src/plugins/utils/datas.ts:285](https://gitlab.com/united-network-bank-card/united-noncustodial-frontend/-/blob/b8963890b2e11a1a7cc9dd8a669478f31fcd99ad/src/plugins/utils/datas.ts#L285)

##### Type Parameters

###### T

`T`

##### Parameters

###### r

`T` | `Ref`\<`T`, `any`\> | `ComputedRef`\<`T`\> | () => `T` | `Ref`\<`T`, `T`\> | `ShallowRef`\<`T`, `T`\> | `WritableComputedRef`\<`T`, `T`\> | () => `T`

##### Returns

[`UntilValueInstance`](#untilvalueinstance)\<`T`\>
